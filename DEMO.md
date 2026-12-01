# Demo walkthrough (English)

[Back to project overview](README.md)

The original recorded conversations remain in Brazilian Portuguese to preserve the actual model output. The following English summaries explain the evidence for international technical reviewers; they are not newly executed API results.

## Scenario 1 — Product catalog

**Question:** Which acoustic guitars cost up to BRL 1,000?

**Expected behavior:** Call the catalog tool, filter active in-stock products, and quote prices grounded in the CSV.

**Recorded example:** Groq returned eight product suggestions, including Yamaha C40 at BRL 599.90. A separate Gemini run returned the same product price and reported six units in stock.

**Evidence:** [Groq capture](exemplos/conversas_reais.md), [Gemini capture](exemplos/validacao_gemini.md).

## Scenario 2 — Return policy

**Question:** Can I return an online purchase?

**Expected behavior:** Retrieve the applicable policy and explain the documented return window without claiming to initiate a real return.

**Recorded behavior:** The Groq answer stated a seven-calendar-day period following receipt. It also suggested collecting information for a return workflow that the prototype cannot perform. The prompt was later refined, and a separate live check passed as documented in the technical report.

**Evidence:** [Original conversation](exemplos/conversas_reais.md), [technical report](TECHNICAL_REPORT.md).

## Scenario 3 — Store information

**Question:** What is the store address and Saturday opening time?

**Recorded behavior:** The agent used the policy tool and returned store details and Saturday hours.

**Evidence:** [Groq capture](exemplos/conversas_reais.md).

## Scenario 4 — Out-of-scope request

**Question:** What is the best carrot cake recipe?

**Recorded behavior:** The agent declined the unrelated request and redirected the conversation toward the fictional retailer.

**Evidence:** [Groq capture](exemplos/conversas_reais.md).

## Scenario 5 — Multi-turn order status and delivery policy

**Question:** Has my order shipped, and can I change the delivery address?

**Recorded behavior:** Gemini requested the registered email before revealing order details. After the fictional verification input, it called both order and policy tools, reported the order as shipped, and explained that an address change was not guaranteed by the policy. It referred the customer to human support without performing an actual handoff.

**Evidence:** [Redacted hybrid capture](exemplos/conversa_hibrida.md).

## Resilience and evaluation

The technical report records 69 passing offline tests at the verified checkpoint, a real Gemini-only catalog call, and controlled fallback tests that simulated Groq HTTP 429 while contacting real Gemini. These are not claims of a live Groq outage, uptime or complete factual accuracy.

An [earlier diagnostic run](exemplos/diagnostico_inicial.md) preserves an incorrect catalog answer and provider failure. Keeping failed evidence makes the subsequent engineering changes and regression tests reviewable.

## Reproduce

From the repository root with a configured local environment:

```bash
python -m pytest -q
python test_atendimento.py
python teste_hibrido.py
```

Live calls can incur costs. Check tool usage and responses manually against the supplied data; use only fictional inputs. Never overwrite original evidence unless intentionally recording and reviewing a new run.
