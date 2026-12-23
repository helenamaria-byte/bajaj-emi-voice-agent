# Bajaj Finance EMI reminder voice agent: one-page note
Helena Maria James, Section Beta, MSB_PGP27_057. Student prototype on mock data.
Agent ID: eef7038b-2a69-4c37-84d0-db20638134bd

## What it does
Outbound EMI reminder call in English and Hindi. Verifies loan ID and date of birth, states the EMI, then records a promise to pay, creates a payment link, or offers a person.

## Architecture
```mermaid
flowchart LR
  B[Borrower] <--> STT[Speech to text: Deepgram nova-3 / Bolna Syl]
  STT --> LLM[GPT-4.1 mini, temp 0.2]
  LLM --> TTS[ElevenLabs Turbo v2.5, Anika] --> B
  LLM --> V[verify_loan] & P[record_promise_to_pay] & L[send_payment_link] & T[transfer call]
  LLM --> X[post-call outcome extraction]
```

## Latency
One web call, 19 turns, model first token plus voice first byte: median 0.57 s, worst 0.92 s. Excludes the wait for silence, so the heard delay is longer.

## Cost per call (estimates)
AI 2-minute call Rs 10, plus 20% handover Rs 3 = Rs 13. Human call Rs 16. Saving Rs 3.
Assumes $0.06/min, Rs 85/$, Rs 30,000 a month over 1,920 calls.

## Business case (estimates)
10,000 calls a day, 25 days: about Rs 7.5 lakh saved a month; set-up about Rs 5 lakh; payback about 1 month.
At 3-minute calls the AI cost is about Rs 18 and the saving disappears.

## Testing and limits
154 of 215 scripted lines run in chat; 16 flagged on one read, before the final prompt rewrite. Fixes only spot-checked in chat. Transfer returned error 400 on a web call and is unvalidated. Tool calls were not checked in logs.
