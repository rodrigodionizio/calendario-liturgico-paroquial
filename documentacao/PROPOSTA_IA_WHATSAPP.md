# Proposta Técnica — Ingestão Inteligente via WhatsApp

**Sacristia Digital v4.x** · Estudo de viabilidade e arquitetura
Data: 20/09/2026 · Autor: Rodrigo Dionízio (com Claude Code)

---

## 1. Veredito

**É viável, e é mais barato do que parece.** A razão principal não é a IA — é que
**o banco de dados já foi modelado para esse fluxo e nunca foi ligado**.

Levantamento no Supabase (projeto `gmfmebnodmtozpzhlgvk`, 163 eventos ativos):

| Coluna existente | Tipo | Uso hoje |
| --- | --- | --- |
| `eventos_base.status` | text, default `'aprovado'` | Contada no KPI do dashboard, **nunca escrita como `'pendente'`** |
| `eventos_base.criado_por` | uuid | **Sem uso no frontend** |
| `eventos_base.equipe_dona_id` | int | **Sem uso no frontend** |
| `eventos_base.motivo_rejeicao` | text | **Sem uso no frontend** |
| `admins_allowlist.equipe_id` | int | **Sem uso no frontend** |
| `audit_log` + `fn_audit_evento_change()` | trigger | Ativo, 60 registros |

O dashboard já tem `kpi-pendentes` e `badge-pendentes` renderizados
(`dashboard.js:1055-1065`) e a API já conta `status = 'pendente'`
(`api.js:367-370`). Hoje ambos mostram zero porque nada nunca entra como pendente.

Ou seja: **a fila de moderação está meio construída.** A IA não precisa de um modelo
de dados novo — precisa preencher o que já existe.

---

## 2. O que realmente é o problema

Não é "entender linguagem natural aberta". O espaço de saída é **fechado e pequeno**:

- 34 equipes (9 Canto, 8 Leitura, 9 MEP, 7 Ambos, 1 MESCE)
- 16 comunidades ativas
- 5 cores litúrgicas
- 3 tipos de compromisso (`liturgia`, `reuniao`, `atendimento`)
- 2 tipos de celebração (`missa`, `celebracao_palavra`)

Isso são ~70 entidades. Cabem inteiras no prompt. O trabalho do modelo é
**classificação e normalização contra um catálogo conhecido**, não geração livre —
que é exatamente o regime em que LLM erra pouco.

Exemplo real do que o agente digita e o que precisa virar:

> "Rodrigo, domingo que vem na São Geraldo a missa das 9h fica com a equipe
> Santa Terezinha na leitura e o Coral Santa Cecília no canto, celebrante Pe. Marcos"

```json
{
  "evento": {
    "data": "2026-09-27",
    "titulo": "Missa Dominical",
    "tipo_compromisso": "liturgia",
    "tipo_celebracao": "missa",
    "comunidade_id": "<uuid São Geraldo Magela>",
    "status": "pendente"
  },
  "escalas": [{
    "hora_celebracao": "09:00",
    "equipe_leitura_id": 12,
    "equipe_canto_id": 4,
    "celebrante_nome": "Pe. Marcos"
  }],
  "confianca": 0.94,
  "campos_ambiguos": []
}
```

---

## 3. Arquitetura proposta

```
 Agente de pastoral (WhatsApp)
        │
        ▼
 Meta Cloud API  ──webhook──▶  Edge Function  whatsapp-webhook
                                 │ 1. valida assinatura HMAC
                                 │ 2. identifica remetente (whitelist)
                                 │ 3. grava bruto e responde 200 rápido
                                 ▼
                          mensagens_recebidas
                                 │
                                 ▼
                          Edge Function  interpretar-mensagem
                                 │ Claude + structured output
                                 │ catálogo no prompt (cacheado)
                                 ▼
                            submissoes_ia
                                 │
                    ┌────────────┴────────────┐
             confiança alta            ambíguo / baixa
                    │                         │
                    ▼                         ▼
        eventos_base (status =      pergunta de volta no
            'pendente')             WhatsApp (1 rodada)
                    │
                    ▼
        Dashboard ▸ aba "Pendentes"
          aprovar / editar / rejeitar
                    │
                    ▼
        status = 'aprovado'  →  calendário público
                    │
                    └──▶ confirmação no WhatsApp
```

### Princípio inegociável

**A IA nunca escreve no calendário público.** Ela escreve `status = 'pendente'`.
O passo humano de aprovação é o que torna o sistema seguro — e ele já está
modelado no schema. Nenhuma mensagem de WhatsApp, por mais bem escrita que seja,
publica algo sozinha.

### Onde o código roda

Tudo em **Supabase Edge Functions (Deno/TypeScript)** — mesma tecnologia da
`super-processor` que já está em produção. Sem servidor Node, sem framework novo,
sem alterar o deploy do GitHub Pages. O frontend continua vanilla JS.

---

## 4. Canal de WhatsApp — a decisão que importa

| Opção | Custo | Risco | Prazo |
| --- | --- | --- | --- |
| **A. Meta WhatsApp Cloud API** (oficial) | Conversas de serviço (iniciadas pelo usuário) são **gratuitas e ilimitadas** | Nenhum de banimento | Depende da verificação Meta Business — **semanas**, exige CNPJ da paróquia e número dedicado |
| **B. BSP pago** (Twilio, 360dialog) | ~US$0,005–0,05/msg + mensalidade | Baixo | Dias |
| **C. Não-oficial** (Evolution API, Z-API) | VPS ~R$30/mês | **Alto — número pode ser banido**, é WhatsApp Web reempacotado | Horas |
| **D. Telegram Bot** | Zero | Nenhum | **Minutos** |

**Recomendação:** construir o pipeline **agnóstico de canal** (coluna `canal` em
`mensagens_recebidas`), **pilotar no Telegram** para validar a IA em uma semana
sem depender da burocracia da Meta, e ir a produção na **Opção A**.

A Opção C não deve ser usada no número oficial da paróquia. O ganho de prazo não
compensa perder o número.

---

## 5. Camada de IA

### Modelo

Padrão: **`claude-opus-5`** com `thinking: {type: "adaptive"}` e
`output_config: {effort: "low"}` — a tarefa é classificação, não raciocínio pesado.

### Custo real estimado

Prompt do catálogo ~2.000 tokens · mensagem ~100 · saída ~800 (com thinking).

| Modelo | Custo/mensagem | 300 msgs/mês |
| --- | --- | --- |
| `claude-opus-5` (US$5/US$25 por MTok) | ~US$ 0,025 | **~US$ 7,50 (~R$ 41)** |
| `claude-sonnet-5` (US$2/US$10) | ~US$ 0,012 | ~US$ 3,60 (~R$ 20) |
| `claude-haiku-4-5` (US$1/US$5) | ~US$ 0,006 | ~US$ 1,80 (~R$ 10) |

Opus 5 é o padrão recomendado. Descer para Sonnet 5 é uma decisão de custo
legítima e deve ser medida com o próprio histórico de `submissoes_ia` antes de
ser adotada — não no escuro.

> Nota sobre cache: o prefixo de ~2.000 tokens está perto do mínimo cacheável.
> Vale medir `usage.cache_read_input_tokens`; se não cachear, o custo acima já
> é o cenário sem cache, então não há surpresa.

### Técnica: structured output, não texto livre

Usar `client.messages.parse()` com `output_config.format` e schema Zod espelhando
`eventos_base` + `escalas`, com os **enums restritos aos IDs reais do banco**.
O modelo não pode inventar um `equipe_id` que não existe — o schema não permite.

Campos de meta que o schema precisa carregar:

```ts
const Interpretacao = z.object({
  evento: EventoSchema,
  escalas: z.array(EscalaSchema),
  confianca: z.number().min(0).max(1),
  campos_ambiguos: z.array(z.string()),
  pergunta_esclarecimento: z.string().nullable(),
});
```

### Estrutura do prompt (importa para o cache)

- **Prefixo estável (cacheável):** regras + catálogo completo de equipes,
  comunidades, cores e tipos, com IDs.
- **Depois do breakpoint:** `"Hoje é sábado, 20/09/2026."` + o texto da mensagem.

A data **nunca** entra no prefixo — ela muda a cada dia e invalidaria o cache
inteiro todos os dias.

### O que a IA NÃO deve decidir

`tempo_liturgico` e `cor_id` **não são função do texto da mensagem — são função da
data**. Deixar o modelo adivinhar isso é fonte garantida de erro litúrgico.
Derivar no servidor a partir do pipeline `liturgia_palavra`/Paulus que já existe,
ou usar o padrão e deixar a secretaria ajustar na tela de aprovação.

---

## 6. Identidade e autorização dos agentes

Requisito do enunciado: *"agentes previamente identificados no sistema"*. Isso vira
uma whitelist por telefone — e é o **controle de segurança mais importante de todos**.

```sql
create table agentes_pastorais (
  id              uuid primary key default gen_random_uuid(),
  telefone        text not null unique,          -- E.164: +5533999999999
  nome            text not null,
  equipe_id       int  references equipes(id),
  comunidade_id   uuid references comunidades(id),
  escopo_tipos    text[] default '{reuniao,atendimento}',
  ativo           boolean default true,
  created_at      timestamptz default now()
);
```

Regras:

1. **Número desconhecido → recusa educada, log, e a mensagem nunca chega ao modelo.**
   Economiza custo e fecha a porta para prompt injection de estranhos.
2. **Escopo por agente.** O coordenador da Pastoral Jovem cria `reuniao` da sua
   pastoral — não remaneja a equipe de leitura da missa de domingo. Validado
   **no código, depois do modelo**, nunca pelo modelo.
3. `criado_por_agente_id` e `equipe_dona_id` vêm **do lookup por telefone**, jamais
   da saída do modelo.

### Prompt injection

O texto do WhatsApp é entrada não confiável. O desenho já neutraliza isso:

- O modelo **não tem nenhuma ferramenta de escrita**. Ele devolve JSON; quem
  escreve no banco é a Edge Function.
- Pós-validação obrigatória: todo ID retornado tem que existir no catálogo; data
  dentro de uma janela sã (hoje .. +18 meses); `status` é **forçado a `'pendente'`
  no servidor**, nunca lido da resposta do modelo.
- Pior caso de um ataque bem-sucedido: um evento pendente que um humano rejeita.

---

## 7. Tabelas novas

```sql
-- Auditoria bruta de tudo que entra
create table mensagens_recebidas (
  id            uuid primary key default gen_random_uuid(),
  canal         text not null,                 -- 'whatsapp' | 'telegram'
  telefone      text not null,
  agente_id     uuid references agentes_pastorais(id),
  texto         text,
  payload       jsonb,
  recebida_em   timestamptz default now(),
  processada_em timestamptz,
  status        text default 'recebida',       -- recebida|processada|ignorada|erro
  erro          text
);

-- Saída da IA, para medir acurácia e ajustar o prompt
create table submissoes_ia (
  id               uuid primary key default gen_random_uuid(),
  mensagem_id      uuid references mensagens_recebidas(id),
  modelo           text not null,
  interpretacao    jsonb not null,
  confianca        numeric,
  campos_ambiguos  text[],
  evento_id        uuid references eventos_base(id),
  decisao          text,                       -- auto|esclarecimento|descartada
  tokens_input     int,
  tokens_output    int,
  custo_usd        numeric,
  created_at       timestamptz default now()
);
```

E em `eventos_base`:

```sql
alter table eventos_base
  add column origem text default 'dashboard',   -- dashboard|whatsapp|telegram
  add column criado_por_agente_id uuid references agentes_pastorais(id);
```

`submissoes_ia` separada não é burocracia: é o **loop de avaliação**. Comparando
o que a IA propôs com o que o humano aprovou/editou/rejeitou, dá para medir
acurácia por campo e ajustar o prompt com dados, não com palpite.

---

## 8. ⚠️ Pré-requisito bloqueante (Fase 0)

**As funções de leitura não filtram por `status` nem por `deleted_at`.**

Hoje isso não quebra nada porque as 163 linhas estão todas com
`status = 'aprovado'`. **No minuto em que existir a primeira linha pendente, ela
aparece no calendário público** — inclusive no mural de avisos.

Precisa ser corrigido **antes** do pipeline entrar no ar, em `docs/assets/js/api.js`:

| Função | Linha | Correção |
| --- | --- | --- |
| `buscarEventos` | ~242 | `.eq("status","aprovado").is("deleted_at", null)` |
| `buscarEventosRange` | ~290 | idem |
| `buscarAvisos` | ~324 | idem |
| `buscarTodosAvisos` | ~346 | idem |
| `buscarEventosDia` | ~753 | idem |

O mesmo vale para `modal-controller.js:615` e `dashboard.js:347`.

### Outras questões de segurança encontradas no levantamento

1. **3 tabelas de backup com RLS desativado e expostas ao papel `anon`:**
   `_backup_eventos_base_20250126`, `_backup_escalas_20250126`,
   `_backup_equipes_20250126`. Qualquer pessoa com a chave anon (que está
   hardcoded em `api.js:19`, como é normal para chave anon) lê e **escreve**
   nelas. Decidir: habilitar RLS com policy de leitura nula, ou dropar os backups.
2. **`liturgia_palavra` aceita INSERT e UPDATE do papel `anon`** (policies
   "Permitir inserção/atualização de leituras litúrgicas"). Qualquer um pode
   sobrescrever a liturgia do dia. Deveria ser `service_role` apenas — a
   `super-processor` já usa service role.
3. **Policies duplicadas** em `eventos_base` (2 policies ALL de admin, 5 SELECT
   públicas), `equipes` (6 SELECT) e `escalas` (4 SELECT). Não é falha de
   segurança, mas é ruído que dificulta auditoria.
4. **`is_admin()` é tudo-ou-nada** — não distingue `perfil_nivel` 1/2/3 nem
   equipe. A tela de aprovação deveria ser restrita a nível ≤ 2, o que hoje o
   RLS não consegue expressar.

---

## 9. Frontend

- **Nova aba "📥 Pendentes"** no dashboard: lista de `status = 'pendente'`
  mostrando **o texto original do WhatsApp ao lado dos campos interpretados**,
  todos editáveis antes de aprovar. Um clique aprova.
- `kpi-pendentes` e `badge-pendentes` **já existem e já estão ligados** — passam
  a funcionar sozinhos.
- Ao aprovar: invalidar o cache do mês (o padrão `clearCache` /
  `sacristia:forceRefresh` de `api.js` já resolve) e disparar a confirmação de
  volta no WhatsApp.
- O projeto já tem precedente de webhook de saída (`wordpress-sync.js`), então
  webhook de entrada é idiomático aqui. Observação: aquele arquivo está apontando
  para `localhost` com secret placeholder — na prática é código morto hoje.

---

## 10. Fases

| Fase | Entrega | Esforço | Dependências |
| --- | --- | --- | --- |
| **0** | Filtros `status`/`deleted_at`; RLS dos backups; limpeza de policies | ~1 dia | — |
| **1** | Tabelas novas + tela de aprovação, alimentada **manualmente** | ~3 dias | Fase 0 |
| **2** | Edge Function `interpretar-mensagem` + prompt + catálogo. Testável por `curl`, **sem WhatsApp nenhum** | ~3 dias | Fase 1 |
| **3** | Webhook + canal. Piloto com 2–3 agentes | ~2 dias | Verificação Meta |
| **4** | Métricas de acurácia a partir de `submissoes_ia`; ajuste de prompt | contínuo | Fase 3 |

**~9–11 dias de desenvolvimento.** O caminho crítico não é o código — é a
verificação Meta Business.

O valor da ordem: a Fase 1 entrega uma fila de aprovação útil **mesmo que a IA
nunca seja construída**, e a Fase 2 é testável inteira sem WhatsApp.

---

## 11. Riscos e limitações honestas

| Risco | Gravidade | Mitigação |
| --- | --- | --- |
| **Agentes vão mandar áudio.** Em contexto paroquial, a maioria manda. Claude não transcreve áudio. | **Alta** | Fase 1: responder "por enquanto só texto, por favor". Transcrição (Whisper) é escopo separado e custo separado. |
| Escalas completas (4 equipes × 3 horários) em uma mensagem de texto é onde a IA mais erra | Média | **Começar pelos 23 eventos fáceis** (`reuniao` + `atendimento` + avisos de mural), não pelos 140 de `liturgia`. Liberar escalas só depois que a acurácia estiver medida. |
| Verificação Meta Business exige CNPJ e pode levar semanas | Média | Pilotar no Telegram em paralelo |
| Número dedicado — não pode ser o WhatsApp pessoal do pároco | Média | Chip novo, decisão da paróquia |
| Custo recorrente em dólar, exige cartão internacional ou crédito pré-pago | Baixa | ~R$20–40/mês; definir teto de gastos na conta Anthropic |
| Agente escreve algo ambíguo e a IA "chuta" | Baixa | `confianca` + `campos_ambiguos` no schema; abaixo do limiar, pergunta de volta em vez de gravar |

---

## 12. Recomendação final

Fazer, **nesta ordem**, e não pular a Fase 0.

O maior ganho arquitetural aqui não é a IA em si — é que o sistema ganha um
**canal de entrada com moderação**, que é uma lacuna real hoje: toda informação
precisa passar por alguém logado no dashboard digitando. A IA é o que torna esse
canal utilizável por quem não vai aprender a usar um dashboard.

E a fila de aprovação, sozinha, já vale a Fase 1 — com ou sem inteligência
artificial ligada nela.
