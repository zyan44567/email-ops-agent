# 📬 AI Email Triage & Response Automation

An n8n workflow that automatically classifies incoming Gmail messages and triggers tailored AI-powered actions — drafting replies, labeling emails, forwarding summaries, and sending real-time Telegram alerts. Zero manual sorting required.

---

## 🧠 What It Does

Every email that hits your inbox gets:
1. **Classified** by an AI text classifier (GPT-4.1-mini) into one of 4 categories
2. **Labeled** in Gmail automatically
3. **Acted on** — a different automated response pipeline runs per category

---

## 🔀 Workflow Branches

### 🔴 High Priority
> Urgent emails from key stakeholders, clients, or decision-makers

- Labels the email in Gmail
- GPT drafts a professional reply as an executive assistant
- Saves draft to Gmail (ready for human review before sending)
- Sends a **Telegram alert** with the sender and draft subject

### 🟢 Customer Support
> Routine support questions, product issues, account inquiries

- Labels the email
- GPT generates a full reply signed off as *"Kelly"*
- Escalates to `customersupport@abccorp.com` if it can't handle the query
- **Auto-replies** directly to the sender
- Sends a **Telegram confirmation**

### 🟡 Promotions
> Marketing emails, newsletters, promotional offers

- Labels the email
- GPT evaluates the email and outputs a **Summary + Recommendation** (is it worth acting on?)
- Sends a **Telegram digest** with the summary and verdict

### 🔵 Finance / Billing
> Invoices, payment confirmations, billing statements

- Labels the email
- GPT produces a clean structured summary (Subject, Message, From)
- **Forwards the summary** to a designated finance email
- Sends a **Telegram confirmation** that the finance team was notified

---

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| [n8n](https://n8n.io) | Workflow orchestration |
| GPT-4.1-mini (OpenAI) | Email classification + AI response generation |
| Gmail (OAuth2) | Trigger, labeling, drafts, replies, forwarding |
| Telegram Bot | Real-time notifications for all branches |
| JavaScript (Code nodes) | JSON parsing of structured AI outputs |

---

## 🗂️ Workflow Structure

```
Gmail Trigger
    └── Text Classifier (GPT-4.1-mini)
            ├── High Priority ──► Label ──► AI Draft ──► Save Gmail Draft ──► Telegram Alert
            ├── Customer Support ──► Label ──► AI Reply ──► Auto-Reply ──► Telegram Confirmation
            ├── Promotions ──► Label ──► AI Summary + Recommendation ──► Telegram Digest
            └── Finance/Billing ──► Label ──► AI Summary ──► Forward Email ──► Telegram Confirmation
```

---

---

## 💡 Notes

- The **High Priority** branch saves a draft for human review rather than auto-sending — intentional, since high-stakes emails should have a human in the loop
- The **Finance/Billing** JS parsing uses regex; if GPT output formatting varies, fields may return empty — consider prompting for strict JSON output for more reliability
- The workflow uses `$('Gmail Trigger').item.json.snippet` in some nodes — for longer emails, switch to `.text` for full body content

---

## 🚀 Built With

This workflow was built as part of **[Nyrox](https://github.com/yourusername)** — an AI automation consultancy helping small and medium businesses run smarter with AI agents and workflow automation.

---

## 📄 License

MIT
