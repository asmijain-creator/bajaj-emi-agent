# Bajaj Finance EMI reminder voice agent

An outbound Bolna voice agent. It verifies a borrower, says what is due, then records a payment date, creates a payment link, or hands over to a person. English and Hindi.

Built by Asmi Jain (Section A) for Mesa School, MRS #4, 23 December 2026. Case study with a mock API and mock data. Not affiliated with Bajaj Finance.

**Try it:** https://asmijain-creator.github.io/bajaj-emi-agent/ (web call, no login)

## Components map

```mermaid
flowchart LR
  B[Borrower: phone or web call] <--> BO[Bolna call engine]
  BO --> STT[Speech to text<br/>English: Deepgram nova-3<br/>Hindi: Bolna Syl]
  STT --> LLM[LLM: gpt-4.1-mini<br/>system prompt + rules]
  LLM --> TTS[Text to speech<br/>English: ElevenLabs flash v2.5<br/>Hindi: ElevenLabs Turbo v2.5]
  TTS --> BO
  LLM -->|verify_loan GET| API[(Mesa loan API)]
  LLM -->|record_promise_to_pay POST| API
  LLM -->|send_payment_link POST| API
  LLM -->|Hands over and ends the call| H[Human team]
```

## Call flow

```mermaid
flowchart TD
  A[Greet: is this the account holder?] -->|No| N[Share nothing. Ask call-back time. End]
  A -->|Yes| V[Loan ID + date of birth] --> T{verify_loan}
  T -->|verified false, first time| V
  T -->|false twice or 404 twice| H[Offer a person]
  T -->|paid| P[Thank. Ask for nothing. End]
  T -->|due or overdue| S[Say amount and date. Link now or a date?]
  S -->|Later| R[Read back date and amount] -->|Clear yes| REC[record_promise_to_pay] --> E[Confirm and end]
  R -->|Change| R
  S -->|Now| C[Confirm amount] -->|Clear yes| L[send_payment_link] --> E
  S -->|Dispute, hardship, asks for a person, cannot pay by 4 Jan| H
```

## What is in this repo

| Path | What it is |
| - | - |
| `prompt/system_prompt.md` | One system prompt for English and Hindi |
| `tools/` | The three custom-function JSON files. The class key is replaced with `<CLASS_KEY>` |
| `eval/eval_set.csv` | 75 test cases: the 17 in the case and 58 added |
| `eval/test_log.csv` | Chat and voice results for each case: first run, what went wrong, fix, retest |
| `docs/index.html` | Web call page. It holds a public widget key, which can only start web calls. It is not the Bolna API key |
| `docs/one_pager.md` | Latency, cost per call and business case |
| `docs/BOLNA_SETUP.md` | Setup steps |

## Design choices

- **The agent checks amounts itself.** In testing, the API accepted a promise of 20,000 rupees on a 12,450 EMI. The prompt stops this, and test 18 covers it.
- **It never says the link was sent by SMS or WhatsApp.** The API creates a link but returns nothing about delivery.
- **It says "account holder", not "borrower", in the greeting,** so a family member does not learn there is a loan.
- **A weak yes is not a yes.** "I will try" does not trigger a tool.
- **"Today" is fixed as 23 December 2026,** because the sandbox API uses that date. In production this must be a live date.

## Known limits

- Two cases are not run yet: 24 (interruption) and 64 (silence). Both need a voice call. Most other cases were tested in Bolna's chat, not by voice.
- The verification and yes-before-action rules live in the prompt and tool descriptions, not in the API. In production, the server should enforce them too.
- Human handover is spoken only: the agent says a person will take over and ends the call. No live transfer and no ticket is created yet. The pilot must connect this to a real team.
