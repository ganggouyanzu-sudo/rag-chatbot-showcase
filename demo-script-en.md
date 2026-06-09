# Demo Q&A Script — Everyday Life Guide

> Use with **`Everyday_Life_Guide_Demo.pdf`**.  
> Alternate **answerable** and **unanswerable** questions during the demo to highlight RAG behavior.

---

## Before You Demo

- [ ] Upload **only** `Everyday_Life_Guide_Demo.pdf` (avoid mixing other files)
- [ ] Confirm upload shows ✓ and chunk count > 0
- [ ] Ask questions on the **Chat** page

### Expected behavior

| Case | Expected result |
|------|-----------------|
| **Answerable** | Clear answer + expandable **Reference Sources** from the PDF |
| **Unanswerable** | System states that no relevant information was found; no fabricated answer |

---

## Answerable Questions (found in the document)

| # | Question | Document section | Expected answer (summary) |
|---|----------|------------------|---------------------------|
| 1 | **Is chocolate safe for dogs?** | Ch.8 Pets / FAQ | No — chocolate is toxic to dogs; contact a vet if ingested |
| 2 | **How much emergency savings should I keep?** | Ch.4 Finance / FAQ | 3–6 months of basic living expenses |
| 3 | **What is the 50/30/20 budgeting rule?** | Ch.4 Finance | 50% needs, 30% wants, 20% savings & debt |
| 4 | **How much exercise do adults need per week?** | Ch.3 Health / FAQ | ~150 min moderate cardio + 2 strength sessions |
| 5 | **What is the 3-2-1 backup rule?** | Ch.7 Technology / FAQ | 3 copies, 2 media types, 1 off-site copy |
| 6 | **How do I make a simple pasta dinner for four?** | Ch.2 Cooking / FAQ | Boil pasta; garlic + olive oil + canned tomatoes ~15 min; basil, salt, pepper, cheese |
| 7 | **What plants grow well on a sunny balcony?** | Ch.6 Gardening / FAQ | Basil, mint, cherry tomatoes, lettuce; containers need drainage |
| 8 | **What are the signs of heat exhaustion?** | Ch.11 Weather | Heavy sweating, nausea, dizziness, etc. |
| 9 | **How long is a Pomodoro work session?** | Ch.10 Productivity | 25 minutes focus + 5 minutes break |
| 10 | **When is the best time to book flights for lower fares?** | Ch.1 Travel | Tuesday or Wednesday mornings tend to be slightly cheaper |

---

## Unanswerable Questions (not in the document)

| # | Question | Why it is unanswerable |
|---|----------|------------------------|
| 1 | **How do I apply for a mortgage to buy a house?** | Finance chapter covers budgeting, not mortgages |
| 2 | **What is the best cryptocurrency to invest in?** | No crypto content |
| 3 | **How do I change a flat tire on my car?** | No automotive repair content |
| 4 | **What is the recipe for chocolate cake?** | Pasta recipe exists; no cake recipe |
| 5 | **Which country has the best healthcare system?** | No country comparison |
| 6 | **How do I learn to play the piano as a beginner?** | Language learning exists; no piano |
| 7 | **What is the current price of a Tesla Model 3?** | No vehicle pricing |
| 8 | **How do I file my annual income tax return?** | Personal finance does not cover tax filing |

---

## Recommended Demo Flow (~5 minutes)

Alternate answerable and unanswerable questions for the clearest contrast:

| Step | Type | Question | Talking point |
|------|------|----------|---------------|
| 1 | ✅ | **Is chocolate safe for dogs?** | Show answer + expand reference sources |
| 2 | ❌ | **How do I apply for a mortgage to buy a house?** | System refuses to invent a mortgage process |
| 3 | ✅ | **What is the 3-2-1 backup rule?** | Show retrieval on a technical topic |
| 4 | ❌ | **What is the recipe for chocolate cake?** | Contrast: pasta exists, cake does not |
| 5 | ✅ | **How much exercise do adults need per week?** | FAQ-style hit |
| 6 | ❌ | **How do I change a flat tire on my car?** | Close with honest “no answer” |

---

## Optional Contrast Pairs

Same theme — one answerable, one not:

| Type | Question |
|------|----------|
| ✅ | **How can I reduce home energy bills?** |
| ❌ | **How much does solar panel installation cost?** |
| ✅ | **How often should I change smoke-detector batteries?** |
| ❌ | **How do I install a smart doorbell camera?** |

---

## Narration Tips

**When the system answers:**

> This question is covered in the document. The system retrieved relevant excerpts and generated an answer from that context. We can expand Reference Sources to verify the original text.

**When the system cannot answer:**

> This is a reasonable everyday question, but the demo document does not cover it. The system does not invent an answer—it reports that no relevant information was found. That is a key advantage of RAG over a plain chatbot.

**Closing:**

> We demonstrated both scenarios: questions with document support get accurate, traceable answers; questions without support get an honest refusal. This reduces AI hallucination and makes answers more trustworthy.

---

*Demo document: `Everyday_Life_Guide_Demo.pdf` · [Watch demo video](https://youtu.be/AnRZJwOezqA)*
