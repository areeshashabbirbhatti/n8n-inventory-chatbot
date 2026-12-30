# Mobile Accessories Inventory Chatbot (n8n + Groq + Google Sheets)

An AI-powered chatbot built with **n8n** that lets a user check and update a mobile accessories inventory using plain English. The agent reads from and writes to a Google Sheet in real time.

## Overview

The user types a message such as *"What is the current quantity of Phone Case?"* or *"Update Phone Case quantity to 495"*. The AI Agent understands the request, selects the correct Google Sheets tool, performs the operation, and replies in the chat.

## Features

- Natural-language inventory queries (price, quantity, stock status)
- Update item price and quantity through chat
- Conversation context retained using Simple Memory
- Live data synced with Google Sheets
- Runs locally on a self-hosted n8n instance

## Tech Stack

| Component | Tool |
|---|---|
| Workflow automation | n8n (self-hosted, localhost:5678) |
| LLM | Groq Chat Model |
| Memory | n8n Simple Memory |
| Data store | Google Sheets |
| Trigger | n8n Chat (When chat message received) |

## Workflow Architecture

`When chat message received` -> `AI Agent` (with Groq Chat Model, Simple Memory, and two tools):

1. **Get row(s) in sheet** - reads inventory data
2. **Update row in sheet** - updates price / quantity

## Project Structure

```
n8n-inventory-chatbot/
|-- workflow.json
|-- README.md
|-- .env.example
|-- .gitignore
|-- sample-data/
|   `-- inventory-sample.csv
`-- screenshots/
    |-- update-demo.png
    `-- read-demo.png
```

## Setup

1. Install and start n8n locally (`npx n8n` or Docker).
2. Open n8n and import `workflow.json` (Workflows -> Import from file).
3. Create a **Groq** credential and paste your API key (see `.env.example`).
4. Create a **Google Sheets** credential (OAuth2) and connect your account.
5. Upload `sample-data/inventory-sample.csv` to Google Sheets (File -> Import) to create your own copy of the sheet.
6. In both Google Sheets nodes, select your sheet and replace `YOUR_SHEET_ID` with your own document.
7. Click **Open chat** and start asking questions.

## Sheet Structure

| Column | Description |
|---|---|
| Accessory Name | Item name (used as the lookup key) |
| Category | Product category |
| Price ($) | Unit price |
| Quantity | Units in stock |
| Supplier | Supplier name |
| Reorder Level | Minimum stock before restock |
| Last Restocked | Date of last restock |
| Total Orders | Orders received |
| Total Revenue ($) | Revenue generated |
| Stock Value ($) | Price x Quantity (formula) |
| Days Since Last Restock | Calculated (formula) |
| Restock Alert | OK / restock flag (formula) |

## Example Prompts

- "Show me the quantity of Phone Case."
- "Update Phone Case price to 40 and quantity to 495."
- "Which items are Audio products?"

## Test Cases

| ID | Scenario | Input | Expected Result | Status |
|---|---|---|---|---|
| TC-01 | Read quantity of an existing item | "What is the quantity of Phone Case?" | Agent returns current quantity from the sheet | Pass |
| TC-02 | Update quantity | "Update Phone Case quantity to 495" | Sheet row updated, agent confirms | Pass |
| TC-03 | Update price | "Set Phone Case price to 40" | Price column updated | Pass |
| TC-04 | Formula recalculation | Update quantity, then check Stock Value | Stock Value = Price x new Quantity | To verify |
| TC-05 | Restock alert | Set quantity below Reorder Level | Restock Alert changes from OK | To verify |
| TC-06 | Non-existent item | "Quantity of Laptop Bag?" | Agent says item not found, no row is changed | To verify |
| TC-07 | Invalid value | "Set Phone Case quantity to abc" | Agent rejects or asks for a valid number | To verify |
| TC-08 | Context memory | Ask about Phone Case, then "update its price to 45" | Agent understands "its" from memory | To verify |

## Screenshots

**Update flow (chatbot updates a row)**

![Update demo](screenshots/update-demo.png)

**Read flow (chatbot fetches rows)**

![Read demo](screenshots/read-demo.png)

## Security Notes

- No API keys or credentials are stored in this repository.
- Use your own Groq and Google credentials inside n8n.
- Do not share edit access to your inventory sheet publicly.

## Author

**Areesha Shabbir** - Software Engineering student, Minhaj University Lahore. Aspiring Software Quality Assurance engineer.
