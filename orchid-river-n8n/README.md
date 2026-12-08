# Orchid River – B2B Lead Automation (n8n)

n8n workflows that find, research and score B2B wholesale buyers for **Orchid River Perfumes and Cosmetics Trading LLC** (Business Bay, Dubai).

> **No credentials are included in this repository.** All API keys, OAuth connections, credential IDs, data table IDs, instance URLs and private email addresses have been removed. You must connect your own credentials after importing (see Setup).

---

## Workflows

### 1. `orchid-river-b2b-lead-research.json` – Lead Research
A form where you either paste company names or describe the companies to find (with a target country). For each company it:

1. **Finds companies** (search mode) – an AI agent runs one Tavily web search and returns a list of real companies.
2. **Researches each company** – an AI agent runs two Tavily searches:
   - the company itself (website, country, business type, products, email, phone, Instagram)
   - its decision maker (founder / CEO / owner / MD / purchasing manager → `contact_name`, `contact_title`)
3. **Scores the lead** – Hot / Warm / Cold for Orchid River (worldwide, location does not lower the score).
4. **Saves it** to the `Orchid River B2B Leads` data table.

**Flow**

```
Form → Build Company List → Search Mode?
         ├─ search → Find Companies (AI) → Split Found Companies ─┐
         └─ names  ───────────────────────────────────────────────┤
                                                                  ▼
                 Loop Over Companies → Pick Groq Key ($runIndex % 3)
                         ├─ Research & Score (Key 1) ─┐
                         ├─ Research & Score (Key 2) ─┼→ Parse Result → Save to Data Table → Pause 15s → (loop)
                         └─ Research & Score (Key 3) ─┘
```

**Reliability features**
- **3-key Groq rotation** – companies are spread round-robin across three Groq API keys (from three separate Groq accounts) to stay under free-tier rate limits.
- **Retries** – each research agent retries up to 5 times, 5 s apart.
- **15 s pause** between companies.
- **No false Cold leads** – if research fails, the row is saved with `status = Retry` and an empty score instead of being marked Cold.
- The AI is instructed never to invent names, emails or phone numbers.

### 2. `orchid-river-b2b-wholesale-inquiry.json` – Wholesale Inquiry Form
A public form for buyers. It cleans the input, scores the lead (Hot / Warm / Cold based on business type and monthly order value), saves it to the same data table, sends the buyer an auto-reply, and alerts the sales team by email.

---

## Scoring rules (Lead Research)

| Score | Meaning |
|---|---|
| **Hot** | Perfume / fragrance / cosmetics / beauty **distributor, wholesaler, importer or retail chain**, any country |
| **Warm** | Related business that could stock perfumes or cosmetics (single shop, salon/spa, online beauty store, pharmacy chain, department store, duty-free, gift shop, hotel group) |
| **Cold** | Unrelated business, competitor brand selling only its own products, or company not found |

---

## Setup

### 1. Requirements
- n8n (Cloud or self-hosted) with the **Data Table**, **AI Agent**, **Groq Chat Model** and **Tavily (MCP registry)** nodes available.

### 2. Create the data table
Create a data table named **`Orchid River B2B Leads`** with these columns (see `docs/data-table-schema.md`):

`company_name, contact_name, contact_title, email, phone, country, business_type, products_interest, monthly_volume, message, lead_score, status, submitted_at (date), website, instagram, reason, source`

### 3. Import the workflows
In n8n: **Workflows → Import from file** → choose each JSON file from `workflows/`.

### 4. Connect your own credentials
| Node(s) | Credential type | Notes |
|---|---|---|
| Groq Model (Key 1) | Groq API | Key from Groq account #1 |
| Groq Model (Key 2) | Groq API | Key from Groq account #2 (different login) |
| Groq Model (Key 3), Groq Model (Find) | Groq API | Key from Groq account #3 (different login) |
| find_web_search, web_search_key1/2/3 | Tavily (OAuth2) | One Tavily account is enough |
| Auto-reply to Buyer, Alert Sales Team | Gmail OAuth2 | Sender mailbox |

> Groq rate limits apply per **account**, not per key – the three keys must come from three different Groq logins for rotation to help.

### 5. Replace placeholders
- **Save Lead to Data Table** (both workflows) → select your `Orchid River B2B Leads` table.
- **Alert Sales Team** → replace `SALES_TEAM_EMAIL@example.com` with the real sales inbox.
- **Lead Research Form** → *Form Response* text: replace the `YOUR-INSTANCE / YOUR_PROJECT_ID / YOUR_DATA_TABLE_ID` link with your data table URL.

### 6. Publish
Activate both workflows. Form URLs:
- `https://<your-instance>/form/orchid-river-lead-research`
- `https://<your-instance>/form/orchid-river-wholesale`

---

## Usage tips (Lead Research)
- Run **one country per search** for better coverage (e.g. *"perfume and cosmetics distributors wholesalers importers"* + *Singapore*).
- Wait for a run to finish before starting the next (~30–40 s per company).
- Rows with `status = Retry` can be re-run by pasting the company name into the *Company names* box.

## Cost (free tiers)
- **Groq** – free tier (3 accounts).
- **Tavily** – 1,000 free credits/month; ~2 credits per researched company + 1 per search run.

## Known limitations
- Decision-maker names are found only when they appear in public web results (roughly 1 in 4–5 companies).
- Search results can repeat a company across runs – de-duplicate periodically.
- Model: `openai/gpt-oss-120b` on Groq; occasional transient Groq errors are caught and marked `Retry`.
