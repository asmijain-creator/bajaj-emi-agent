# One-page note: Bajaj Finance EMI reminder agent

## Latency (from Bolna Call History)
| Measure | Result |
| - | - |
| Turns measured | 39, over 4 voice calls on 23 December |
| Median reply delay per turn | 699 ms |
| Worst reply delay per turn | 1,205 ms, on call 71ffb006-3cda-4943-bcdd-f912d8d5beea, on the turn where the agent ran its end-call tool |

Delay is measured from the final transcript of the borrower's words to the agent's first audio. It leaves out the time taken to detect that the borrower has stopped speaking.

Loan API response time, measured directly on 23 December: 0.17 to 0.34 seconds across 16 successful or handled requests. The API is therefore a small part of any delay.

## Cost per call
| Item | Value | Source |
| - | - | - |
| Bolna rate | $0.06 per minute (Standard: speech to text, LLM, voice, platform and Indian telephony) | Bolna docs, "What a Bolna voice AI call costs". Check the rate in the dashboard |
| Exchange rate | 92.3 rupees per dollar | Mid-market rate, 17 December 2026 |
| Call length | 2.5 minutes | Estimate. Replace with the real average |
| **AI cost per call** | **13.8 rupees** | 0.06 x 92.3 x 2.5 |
| Human cost | 25 to 30 rupees per productive minute | Edesy, a voice AI vendor, so treat as directional |
| **Human cost per call** | **About 69 rupees** | 27.5 x 2.5 |

## Business case (illustration: 1,00,000 connected calls a month, estimate)
- All human: 68.8 lakh rupees.
- AI: 13.8 lakh, plus 12.4 lakh for people to take the 15% of calls that need a person (estimate, 3 minutes each). Total 26.2 lakh.
- **Saving: about 42.5 lakh a month, or 62%.**
- Downside case: if a human costs only 12 rupees a minute, the saving falls to about 10.8 lakh. If a human costs less than about 5.5 rupees a minute, the AI does not pay on cost alone.
- Set-up cost of 15 lakh (estimate) pays back in under one month in the base case and about six weeks in the downside case.

## Buyer
Head of customer support. Risk and compliance must approve.
