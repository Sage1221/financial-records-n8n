# 💰 KageFinance — Personal Finance Tracker (n8n Workflow)

> **KageFinance** is an AI-powered finance assistant built with **n8n**, **Google Gemini**, and **Google Sheets**.  
> It automatically records, updates, and deletes financial transactions through **Telegram**.

---

## ✨ Features

- 🧠 **AI Assistant Integration**  
  Understands natural language messages like `buy coffee 20000` and converts them into structured financial records.

- 📊 **Google Sheets Sync**  
  Automatically saves transactions with the following columns:
  - **ID** (e.g., TX-0001)
  - **Date & Time** (in **WITA / UTC+8**)
  - **Transaction Type** (Income / Expense)
  - **Description**
  - **Amount**
  - **Category**

- 🧹 **Delete by ID**  
  Commands like `delete TX-0003` completely remove the corresponding row from Google Sheets.

- 🖼️ **Image & PDF Support**  
  Automatically extracts transaction data from receipts, photos, or PDFs using **Gemini Vision** and file parsing.

- 💬 **Telegram-Safe Formatting**  
  Uses a custom MarkdownV2 formatter to ensure clean, safe Telegram messages without character escape issues.

---

## 🧩 Requirements

| Component | Description |
|------------|-------------|
| 🧱 **n8n** | Automation platform to host the workflow |
| 🤖 **Telegram Bot** | User interaction interface |
| 🧠 **Google Gemini API (PaLM)** | For text and image AI processing |
| 📊 **Google Sheets API** | For data storage and transaction management |
| ⏰ **WITA Time Zone (UTC+8)** | Used automatically for timestamps |

---

## ⚙️ Installation

1. Open your **n8n Editor UI**  
2. Click **Import → From File**
3. Select the file: `Catatan Keuangan.json`
4. Configure and connect credentials:
   - **Telegram Bot API**
   - **Google Sheets OAuth2**
   - **Google Gemini (PaLM)**
5. Activate the workflow  
6. Send a Telegram message such as:
