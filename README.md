# Resilient AI Customer Support Agent

**A fault-tolerant, tool-augmented LLM agent for retail customer support.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LLM](https://img.shields.io/badge/LLM-Groq%20%2B%20Gemini-635BFF)](#architecture)
[![Storage](https://img.shields.io/badge/Memory-SQLite-003B57?logo=sqlite&logoColor=white)](#architecture)
[![Tests](https://img.shields.io/badge/Offline%20suite-69%20passed%20at%20checkpoint-238636)](#testing-and-evaluation)
[![Interface](https://img.shields.io/badge/Interface-CLI-555555)](#quick-start)

An applied **AI engineering** project that combines large language model (LLM) orchestration, function calling, structured data retrieval, document-grounded responses, persistent conversation memory, and automated evaluation. Designed around a fictional music retailer, it demonstrates how an agent can answer business questions while handling unreliable model APIs and limiting access to customer data.

[Architecture](#architecture) · [Quick start](#quick-start) · [Evaluation](#testing-and-evaluation) · [English demo walkthrough](DEMO.md) · [Technical report](TECHNICAL_REPORT.md)

## Project at a glance

| 69 offline tests* | 2 configured provider integrations | 3 read-only tools | 5 live conversation scenarios |
| :---: | :---: | :---: | :---: |
| Mocked-provider test suite | Groq and Google Gemini | Catalog, orders, policies | Recorded API evidence |

\* Historical verified checkpoint documented in the [technical report](TECHNICAL_REPORT.md); not a live CI status or a measure of model accuracy.

## Business problem

Retail support assistants need reliable answers about stock, pricing, delivery, returns, and orders. A language model alone cannot reliably know current business records, and relying on a single provider creates an availability risk.

This prototype separates conversational reasoning from factual lookup. It gives the model a constrained set of read-only tools, stores explicit conversation history independently of the LLM provider, and handles transient API errors without forwarding incompatible in-progress tool traces.

## Key capabilities

- **Tool-augmented generation:** retrieve catalog information, active promotions, order status and relevant policy pages from supplied CSV and PDF files.
- **Multi-provider LLM orchestration:** Groq as primary, Google Gemini as optional fallback, using an HTTPX OpenAI-compatible adapter.
- **Resilient execution:** provider pinning once tool calling starts, bounded retries and safe restart of unfinished read-only turns on transient failures.
- **Persistent memory:** local SQLite session history, independent of the model provider.
- **Privacy-aware order lookup:** match order number and registered email before exposing limited order information.
- **Evaluation and guardrails:** mocked regression tests, selected deterministic factual consistency checks, out-of-scope instructions and escalation guidance.

## Architecture

```mermaid
flowchart TD
    A["Customer / CLI"] --> B["Agent orchestration"]
    B <--> C["SQLite session history"]
    B <--> D["LLM provider router"]
    D --> E["Groq (primary)"]
    D -. "Transient failure / optional fallback" .-> F["Google Gemini"]
    B <--> G["Read-only function tools"]
    G --> H["Catalog and order CSVs"]
    G --> I["Policy PDF / page selection"]
    B --> J["Final response and tool trace summary"]
```

### Engineering decisions

| Component | Implementation | Rationale |
| --- | --- | --- |
| Agent orchestration | Python, native function calling | Bounded execution without an unnecessary multi-agent framework |
| Provider integration | HTTPX, OpenAI-compatible API contract | Shared transport and explicit failure classification |
| Business data | CSV and standard library | Deterministic filtering and easy reproduction |
| Document retrieval | pypdf, topic-based page selection | Auditable retrieval for a small eight-page policy manual |
| Conversation memory | SQLite | Local persistence across CLI sessions and provider switches |
| Quality assurance | pytest, mocks, targeted factual checks | Repeatable offline tests without API costs |

The policy retrieval is rule-based, **not embedding-based RAG**. A semantic retrieval layer would be a reasonable future extension for larger document collections.

### How provider failover works

1. Persist the customer message and build the turn from explicit conversation history.
2. Call the primary configured LLM provider. On eligible transient errors, try the next configured provider.
3. Once a tool call is generated, pin the turn to that provider and preserve its opaque tool-call metadata (including Gemini thought signatures).
4. If that provider fails transiently during tool execution, discard the incomplete trace and restart the turn on the next provider using clean conversation history.
5. Persist only the final assistant response. Permanent request or authorization errors are not treated as transient outages.

This strategy avoids transferring provider-specific tool metadata across incompatible APIs. Replay is appropriate here because all tools are read-only; write operations would require additional idempotency controls.

## Quick start

**Requirements:** Python 3.11+, Git, and internet access plus an API key for live conversations. Offline tests do not require keys.

```bash
git clone https://github.com/jacquesbelmont/artefact-desafio.git
cd artefact-desafio
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1` and copy the template using `Copy-Item .env.example .env`.

Configure your own key(s) locally in `.env`:

```dotenv
GROQ_API_KEY=
GROQ_MODEL=openai/gpt-oss-120b
GEMINI_API_KEY=
GEMINI_MODEL=gemini-3.5-flash-lite
LLM_TIMEOUT_SECONDS=25
```

At least one provider key is needed for live usage. Model IDs above are the repository's configured defaults; availability and pricing depend on the provider. Never commit credentials.

```bash
python main.py
```

The agent intentionally speaks Brazilian Portuguese because the fictional retailer and its source documents are Brazilian. Try these inputs:

| Customer input (Portuguese) | English meaning |
| --- | --- |
| Quais violões vocês têm até R$ 1.000? | Which acoustic guitars cost up to BRL 1,000? |
| Qual o status do pedido 2? | What is the status of order 2? |
| Comprei online. Posso devolver? | Can I return an online purchase? |
| Qual a melhor receita de bolo? | What is the best cake recipe? (out of scope) |

Resume a previously created session with its displayed ID:

```bash
python main.py --sessao demo-12345678
```

Type `/exit` or `/sair` to quit. Local history is stored in `.local/conversas.sqlite3` and excluded from Git.

## Testing and evaluation

Run the offline suite:

```bash
python -m pytest -q
```

The documented checkpoint records **69 passing offline tests**, covering data filtering, policy lookup, order checks, session persistence, tool invocation, provider errors, mid-turn failover, and selected factual consistency checks. The count is historical and should be independently reproduced.

Run live scenarios (requires configured credentials; may consume quota or incur charges):

```bash
python test_atendimento.py
python teste_hibrido.py
```

| Evidence | What it demonstrates |
| --- | --- |
| [Groq conversations](exemplos/conversas_reais.md) | Four scripted scenarios; a historical 4/4 check, with limitations documented |
| [Gemini catalog validation](exemplos/validacao_gemini.md) | Live Gemini tool calling and catalog response |
| [Hybrid conversation](exemplos/conversa_hibrida.md) | Multi-turn order verification and policy retrieval |
| [Initial diagnostic run](exemplos/diagnostico_inicial.md) | Earlier failures retained for reproducibility and error analysis |

See the [English demo walkthrough](DEMO.md) for a concise explanation of the captured conversations and the [technical report](TECHNICAL_REPORT.md) for the detailed validation history. Scripted checks do not establish comprehensive answer accuracy, security or production readiness.

## Repository structure

```text
.
├── main.py                 # CLI entry point
├── agent.py                # LLM agent and tool orchestration
├── providers.py            # provider adapters, routing and retries
├── tools.py                # read-only business tools
├── policies.py             # PDF policy retrieval
├── history.py              # SQLite conversation persistence
├── avaliacao.py            # targeted factual evaluation
├── test_atendimento.py     # four live API scenarios
├── teste_hibrido.py        # hybrid order/policy scenario
├── tests/                  # offline test suite
├── data/                   # fictional CSV data and policy PDF
├── exemplos/               # original captured API evidence
├── .env.example            # configuration template
├── requirements.txt        # Python dependencies
├── DEMO.md                 # English evaluation walkthrough
└── TECHNICAL_REPORT.md     # detailed engineering and challenge history
```

## Scope, security and future work

This is a portfolio prototype, not a deployed or production-ready support service. It uses fictional static data, simple email-plus-order verification, and local plaintext SQLite storage. There is no real payment processing, order mutation, carrier integration, human handoff, or web/WhatsApp interface. Model responses can still contain errors.

Potential next steps include stronger authentication and authorization, privacy-safe structured observability, broader evidence-based LLM evaluation, semantic document retrieval where justified, and an authenticated web API.

## Author and project context

**[Jacques Belmont](https://github.com/jacquesbelmont)** — AI engineering portfolio.

Originally developed for the Artefact AI Engineer technical challenge using a fictional retail scenario. The [original technical report](TECHNICAL_REPORT.md) is preserved, including the design rationale, known limitations, validation history, and transparent disclosure of ChatGPT and Claude Code assistance. This portfolio presentation does not imply endorsement, employment, or production deployment by Artefact.

**Technical references:** [Groq API](https://console.groq.com/docs/openai) · [Gemini API compatibility](https://ai.google.dev/gemini-api/docs/openai) · [HTTPX](https://www.python-httpx.org/) · [pypdf](https://pypdf.readthedocs.io/) · [pytest](https://docs.pytest.org/)

No license is currently specified in the repository. Public visibility alone does not grant an open-source license.
