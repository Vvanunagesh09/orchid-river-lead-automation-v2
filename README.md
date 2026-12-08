# Orchid River – B2B Lead Automation (n8n) · Version 2

n8n workflows that find, research and score B2B wholesale buyers for **Orchid River Perfumes and Cosmetics Trading LLC** (Business Bay, Dubai, UAE).

> **No credentials are included in this repository.** All API keys, OAuth connections, credential IDs, data table IDs, instance URLs and private email addresses have been removed. Connect your own credentials after importing (see Setup).

---

## What's new in Version 2
- Leads from **any country** (not only Dubai/GCC), with a new "Target country / region" form field
- **Decision-maker search** – finds contact name + job title (new `contact_title` column)
- **Global Hot / Warm / Cold scoring**
- **3 Groq API keys in rotation** for faster, more reliable runs
- **Auto-retry** (5 tries) + 15-second pause between companies
- Failed research saved as status **"Retry"** instead of being wrongly marked Cold

---

## Workflows

### 1. `orchid-river-b2b-lead-research.json` – Lead Research
A form where you paste company names **or** describe the companies to find (with a target country). For each company it:

1. **Finds companies** (search mode) – an AI agent runs a Tavily web search and returns a list of real companies.
2. **Researches each company** – an AI agent runs two Tavily searches:
   - the company itself → website, country, business type, products, email, phone, Instagram
   - its decision maker → founder / CEO / owner / MD / purchasing manager (`contact_name`, `contact_title`)
3. **Scores the lead** – Hot / Warm / Cold for Orchid River.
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

### 2. `orchid-river-b2b-wholesale-inquiry.json` – Wholesale Inquiry Form
A public form for buyers. It cleans the input, scores the lead (based on business type and monthly order value), saves it to the same data table, sends the buyer an auto-reply email and alerts the sales team.

---

## Scoring rules

| Score | Meaning |
|---|---|
| **Hot** | Perfume / fragrance / cosmetics / beauty **distributor, wholesaler, importer or retail chain**, in any country |
| **Warm** | Related business that could stock perfumes or cosmetics (single shop, salon/spa, online beauty store, pharmacy chain, department store, duty-free, gift shop, hotel group) |
| **Cold** | Unrelated business, a competitor brand selling only its own products, or company not found |

---

## Setup

### 1. Requirements
n8n (Cloud or self-hosted) with the **Data Table**, **AI Agent**, **Groq Chat Model** and **Tavily** nodes.

### 2. Create the data table
Create a data table named **`Orchid River B2B Leads`** with these columns:

`company_name, contact_name, contact_title, email, phone, country, business_type, products_interest, monthly_volume, message, lead_score, status, submitted_at (date), website, instagram, reason, source`

(Full details in `docs/data-table-schema.md`.)

### 3. Import the workflows
In n8n: **Workflows → Import from file** → select each JSON file from the `workflows/` folder.

### 4. Connect your own credentials

| Node(s) | Credential | Notes |
|---|---|---|
| Groq Model (Key 1) | Groq API | Key from Groq account #1 |
| Groq Model (Key 2) | Groq API | Key from Groq account #2 (different login) |
| Groq Model (Key 3), Groq Model (Find) | Groq API | Key from Groq account #3 (different login) |
| find_web_search, web_search_key1/2/3 | Tavily | One Tavily account is enough |
| Auto-reply to Buyer, Alert Sales Team | Gmail OAuth2 | Sender mailbox |

> Groq rate limits apply per **account**, not per key – the 3 keys must come from 3 different Groq logins.

### 5. Replace placeholders
- **Save Lead to Data Table** (both workflows) → select your `Orchid River B2B Leads` table.
- **Alert Sales Team** → replace `SALES_TEAM_EMAIL@example.com` with the real sales email.
- **Lead Research Form** → in the form response text, replace the `YOUR-INSTANCE / YOUR_PROJECT_ID / YOUR_DATA_TABLE_ID` link with your data table link.

### 6. Publish
Activate both workflows. Form links:
- `https://<your-instance>/form/orchid-river-lead-research`
- `https://<your-instance>/form/orchid-river-wholesale`

---

## How to use (Lead Research)
1. Open the Lead Research form.
2. Leave **Company names** empty, then fill in:
   - **Search:** `perfume and cosmetics distributors wholesalers importers`
   - **Target country:** e.g. `Singapore`
   - **How many:** `10`
3. Click **Start research** and wait ~5–6 minutes.
4. Check the results in the **Orchid River B2B Leads** table.

**Tips**
- Run **one country per search** for better results.
- Wait for one run to finish before starting the next.
- Rows with status **Retry** can be re-run by pasting the company name into the *Company names* box.

---

## Cost (free tiers)
- **Groq** – free tier (3 accounts)
- **Tavily** – 1,000 free credits/month (~2 credits per company)

## Known limitations
- Contact names are found only when they are public online (about 1 in 4–5 companies).
- The same company can appear in different searches – remove duplicates from time to time.
- Occasional Groq errors are caught and saved as **Retry**.

---

**Version:** 2.0 · **Built with:** n8n, Groq (`openai/gpt-oss-120b`), Tavily

