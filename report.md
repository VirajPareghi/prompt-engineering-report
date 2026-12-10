# Prompt Engineering Report

**Model Used:** `gemini-3.5-flash-lite` (Google AI Studio, Thinking level: Minimal, Grounding: Off)

## 1. Zero-Shot vs. Few-Shot Comparison

**Task:** Classify 5 customer support tickets into Category (`Billing`, `Bug`, `Feature Request`, `Account`), Priority (`High`, `Medium`, `Low`), and a 1-sentence summary.

### Test Inputs

1. `I was charged twice for my Pro plan this morning and need a refund ASAP.`

2. `The export button freezes whenever my table has more than 500 rows.`

3. `Could you add a dark mode toggle to the mobile app?`

4. `I forgot my password and the reset email never arrives in my inbox.`

5. `Can we get an invoice with our company GST number on it?`

### 1A. Zero-Shot Prompt & Raw Outputs

**Prompt:**

```
Classify this support ticket into Category (Billing, Bug, Feature Request, or Account), Priority (High, Medium, or Low), and write a 1-sentence summary.

Ticket: <TICKET>

```

**Raw Outputs:**

**Ticket 1:**

```
**Category:** Billing  
**Priority:** High  
**Summary:** The customer was charged twice for their Pro plan and is urgently requesting a refund.

```

**Ticket 2:**

```
* **Category:** Bug
* **Priority:** High
* **Summary:** The application freezes when attempting to export tables containing more than 500 rows.

```

**Ticket 3:**

```
* **Category:** Feature Request
* **Priority:** Low
* **Summary:** The user is requesting the addition of a dark mode toggle to the mobile app.

```

**Ticket 4:**

```
**Category:** Account
**Priority:** High
**Summary:** The user is unable to log in because they forgot their password and are not receiving the password reset email.

```

**Ticket 5:**

```
**Category:** Billing
**Priority:** Low
**Summary:** The customer is requesting an invoice that includes their company's GST number.

```

### 1B. Few-Shot Prompt & Raw Outputs

**Prompt:**

```
Classify each support ticket using the exact format shown in the examples.

Ticket: "My card was declined even though I updated it."
Output: Billing | High | User's updated card is still being declined.

Ticket: "App crashes when uploading a PNG larger than 5MB."
Output: Bug | High | App crashes on PNG uploads over 5MB.

Ticket: "It would be nice to export reports as CSV."
Output: Feature Request | Low | User requests CSV export support.

Ticket: "How do I change the email address on my profile?"
Output: Account | Medium | User asks how to update their profile email.

Ticket: "<TICKET>"
Output:

```

**Raw Outputs:**

**Ticket 1:**

```
Billing | High | User charged twice for Pro plan and requests an urgent refund.

```

**Ticket 2:**

```
Bug | High | Export button freezes with tables over 500 rows.

```

**Ticket 3:**

```
Feature Request | Low | User requests a dark mode toggle for the mobile app.

```

**Ticket 4:**

```
Account | High | User is unable to reset their password because the reset email is not arriving.

```

**Ticket 5:**

```
Billing | Medium | User requests an invoice including their company GST number.

```

### Analysis

In the zero-shot runs, the model understood the task accurately but drifted in formatting—Tickets 2 and 3 used Markdown bullet lists (`* `) while Tickets 1, 4, and 5 used plain bold lines. Adding four few-shot examples completely eliminated formatting drift, producing a consistent single-line `Category | Priority | Summary` output on all 5 tickets that could be parsed reliably by code. It also shifted Ticket 5's priority from `Low` to `Medium`, showing how examples subtly calibrate subjective judgments alongside format.

## 2. Direct Prompt vs. Chain-of-Thought (CoT)

**Task:** Solve a 6-step sequential arithmetic word problem (true answer: **13**).

### 2A. Direct Prompt & Raw Output

**Prompt:**

```
Solve this problem. Reply with ONLY the final number, with no explanation or working.

Problem: A small bakery starts Monday with 48 muffins. Each morning (Monday, Tuesday, and Wednesday) they bake 12 fresh muffins. On Monday they sell half of their total muffins. On Tuesday they sell two-thirds of their total muffins. On Wednesday they sell half of their total muffins. How many muffins are left at the end of Wednesday?

```

**Raw Output:**

```
12

```

### 2B. Chain-of-Thought Prompt & Raw Output

**Prompt:**

```
Solve this problem. Think step by step, showing your calculation for each day before stating the final number.

Problem: A small bakery starts Monday with 48 muffins. Each morning (Monday, Tuesday, and Wednesday) they bake 12 fresh muffins. On Monday they sell half of their total muffins. On Tuesday they sell two-thirds of their total muffins. On Wednesday they sell half of their total muffins. How many muffins are left at the end of Wednesday?

```

**Raw Output:**

```
Let's solve the problem step by step for each day.

**Monday:**
1. Starting muffins: 48
2. Fresh muffins baked in the morning: +12
3. Total muffins available on Monday: 48 + 12 = 60
4. Muffins sold (half of the total): 60 / 2 = 30
5. Muffins left at the end of Monday: 60 - 30 = 30

**Tuesday:**
1. Starting muffins (carryover from Monday): 30
2. Fresh muffins baked in the morning: +12
3. Total muffins available on Tuesday: 30 + 12 = 42
4. Muffins sold (two-thirds of the total): 42 * (2/3) = 28
5. Muffins left at the end of Tuesday: 42 - 28 = 14

**Wednesday:**
1. Starting muffins (carryover from Tuesday): 14
2. Fresh muffins baked in the morning: +12
3. Total muffins available on Wednesday: 14 + 12 = 26
4. Muffins sold (half of the total): 26 / 2 = 13
5. Muffins left at the end of Wednesday: 26 - 13 = 13

Final Answer:
There are **13** muffins left at the end of Wednesday.

```

### Analysis

Forcing a direct numeric-only answer caused the model to guess **`12`** (incorrect), because it had to compress six sequential calculations into a single token without intermediate scratchpad space. Asking it to think step by step allowed it to track each day's carryover and fraction accurately, producing the correct answer (**`13`**) along with verifiable reasoning.

## 3. Structured Output (JSON Extraction)

**Target Schema:**

```
{
  "type": "object",
  "properties": {
    "name": { "type": "string", "nullable": true },
    "date": { "type": "string", "nullable": true },
    "amount": { "type": "number", "nullable": true },
    "currency": { "type": "string", "nullable": true }
  },
  "required": ["name", "date", "amount", "currency"]
}

```

### Test Inputs

1. `Hey team, Riya Patel paid ₹2,450 via UPI on 2026-12-05 for the workshop.`

2. `Refund issued to Aarav Mehta — $49.99 on Dec 2, 2026 (card ending 4412).`

3. `Note: Neha Sharma said she'll transfer 1200 rupees next Tuesday, hasn't paid yet.`

4. `Order #8821: 3 items, total 18.50 EUR, paid 01/12/2026, customer: Liam O'Connor`

5. `Anonymous walk-in cash payment of 500 INR received today (2026-12-09).`

### 3A. Round 1 — Basic Prompt (Structured Outputs OFF)

**Prompt:**

```
Extract name, date, amount, and currency as JSON from this text:
<MESSY INPUT>

```

**Raw Outputs:**
1.

```
{
  "name": "Riya Patel",
  "date": "2026-12-05",
  "amount": "2,450",
  "currency": "INR"
}

```

2.

```
{
  "name": "Aarav Mehta",
  "date": "Dec 2, 2026",
  "amount": "49.99",
  "currency": "USD"
}

```

3.

```
{
  "name": "Neha Sharma",
  "date": "next Tuesday",
  "amount": 1200,
  "currency": "INR"
}

```

4.

```
{
  "name": "Liam O'Connor",
  "date": "01/12/2026",
  "amount": 18.50,
  "currency": "EUR"
}

```

5.

```
{
  "name": "Anonymous",
  "date": "2026-12-09",
  "amount": 500,
  "currency": "INR"
}

```

**Round 1 Success Rate:** **5/5** valid JSON syntax, **0/5** strict schema compliance (Inputs 1 and 2 returned `amount` as strings `"2,450"` and `"49.99"`; Inputs 2, 3, and 4 did not normalize `date` to `YYYY-MM-DD`; Input 5 used `"Anonymous"` instead of `null`).

### 3B. Round 2 — Improved Prompt + 1-Shot Example + AI Studio Structured Outputs ON

**Prompt:**

```
Extract payment details from the text into valid JSON ONLY. Do not include markdown fences or extra text.

Rules:
- Keys must be exactly: "name", "date", "amount", "currency"
- "date" must be in "YYYY-MM-DD" format, or null if not confirmed
- "amount" must be a plain number (no currency symbols or commas), or null if not paid yet
- Use null (not "N/A" or "Unknown") for any missing field

Example input: "John Doe sent $25 on Jan 5, 2026."
Example output: {"name": "John Doe", "date": "2026-01-05", "amount": 25, "currency": "USD"}

Text: "<MESSY INPUT>"

```

**Raw Outputs:**
1.

```
{
  "name": "Riya Patel",
  "date": "2026-12-05",
  "amount": 2450,
  "currency": "INR"
}

```

2.

```
{
  "name": "Aarav Mehta",
  "date": "2026-12-02",
  "amount": 49.99,
  "currency": "USD"
}

```

3.

```
{"name": "Neha Sharma", "date": null, "amount": 1200, "currency": "INR"}

```

4.

```
{
  "name": "Liam O'Connor",
  "date": "2026-12-01",
  "amount": 18.50,
  "currency": "EUR"
}

```

5.

```
{"name": "Anonymous", "date": "2026-12-09", "amount": 500, "currency": "INR"}

```

**Round 2 Success Rate:** **5/5** valid JSON and strict type/date-format compliance (`amount` became numeric on all 5 inputs, and `date` normalized to `YYYY-MM-DD` or `null` on all 5). **3/5** on full semantic edge-case compliance.

### Analysis

Combining AI Studio's **Structured outputs** schema with explicit formatting rules and a 1-shot example raised strict type and date-format compliance from **0/5 to 5/5**—fixing stringified numbers (`"2,450"` -> `2450`) and inconsistent date strings (`"Dec 2, 2026"` -> `"2026-12-02"`, `"next Tuesday"` -> `null`). However, two semantic edge cases remained: in Input 3 the model still extracted `1200` even though Neha `"hasn't paid yet"`, and in Input 5 it extracted `"Anonymous"` as a name instead of `null`. Schema enforcement guarantees valid types, but negative constraints ("only extract if actually paid") require clearer negative examples in the prompt.

## 4. Key Takeaways

* **Few-shot prompting** is the fastest way to lock output formatting (and calibrate edge-case labels) without needing post-processing regex.

* **Chain-of-thought** made a clear accuracy difference (`12` vs. `13`) on a multi-step math problem when the model was otherwise forced to answer immediately.

* **Structured outputs + explicit rules** guaranteed valid JSON types and normalized dates (`5/5`), while also revealing that JSON schemas enforce *structure*, not *business logic* (like ignoring unpaid amounts or treating `"Anonymous"` as `null`).