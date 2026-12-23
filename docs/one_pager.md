# One-page note: Bajaj Finance EMI reminder agent

Asmi Jain, Section A, MRS #4, 23 December 2026. Mock data. Not affiliated with Bajaj Finance.

## Latency (from Bolna Call History)
| Measure | Result |
| - | - |
| Median reply delay per turn | **699 ms** |
| Worst reply delay per turn | **1,205 ms**, on the turn where the agent ran its end-call tool (call 71ffb006) |
| Turns measured | 39, over the first 4 of 8 voice calls |
| Loan API response | 0.17 to 0.34 seconds, over 16 requests |

Delay runs from the final transcript of the borrower's words to the agent's first audio. It leaves out the time taken to detect that the borrower has stopped speaking.

## Cost per call
| Item | Value | Source |
| - | - | - |
| Bolna rate | $0.06 per minute | Bolna docs, standard plan with Indian telephony |
| Exchange rate | 92.3 rupees per dollar | Mid-market, 17 December 2026 |
| Call length | 2.5 minutes | Estimate for real borrowers. Our 8 test calls averaged 1 min 37 s and $0.10 |
| **AI cost per call** | **13.8 rupees** | 0.06 x 92.3 x 2.5 |
| **Human cost per call** | **About 69 rupees** | 27.5 rupees a minute x 2.5 (Edesy, a voice AI vendor, so directional) |

## Business case (illustration: 1,00,000 connected calls a month)
- All human: 68.8 lakh rupees a month.
- With AI: 26.2 lakh. That is 13.8 lakh for AI, plus 12.4 lakh for people to take the 15% of calls that need a person (estimate, 3 minutes each).
- **Saving: about 42.5 lakh a month, or 62%.** Set-up of 15 lakh (estimate) pays back in under one month.
- Downside: if a human costs only 12 rupees a minute, the saving is about 10.8 lakh and payback is about six weeks. Below about 5.5 rupees a minute, AI does not pay on cost alone.

**Buyer:** head of customer support. Risk and compliance must approve.
