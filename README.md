# 🧾 Production B2B Invoice Processing Automation (Make.com + Gemini AI)

An end-to-end, production-grade invoice processing pipeline built with *Make.com, **Google Gemini AI, **Google Drive, **Google Sheets, and **Telegram*. 

The workflow automatically monitors incoming PDF/image invoices, extracts structured accounting fields using AI, validates VAT and total arithmetic, checks for duplicates, routes files into organized audit folders, and sends real-time Telegram alerts.

---

## 🏗️ Scenario Architecture

![Make.com Workflow Architecture](Screenshot%202026-11-27%20131714.png)

---

## ⚙️ How It Works (Step-by-Step Pipeline)

1. *Trigger (Google Drive - Watch Files):* Detects newly uploaded PDF or image invoices in the Incoming_Invoices folder.
2. *File Retrieval (Google Drive - Download a File):* Downloads the raw binary document for AI analysis.
3. *Structured AI Extraction (Google Gemini AI):* Parses the invoice and outputs a strictly formatted JSON schema (YYYY-MM-DD date and numeric GBP values):
   json
   {
     "date": "2026-11-27",
     "vendor_name": "Thames Valley Office Supplies Ltd",
     "invoice_number": "INV-2026-001",
     "net_amount_gbp": 200.00,
     "vat_gbp": 40.00,
     "total_gbp": 240.00
   }
   
4. *JSON Parsing & Deduplication (Google Sheets - Search Rows):* Queries the Invoices master tab to check if Vendor_Name + Invoice_Number already exists.
5. *3-Way Conditional Routing (Make Router):*
   * *Route 1 — Duplicate Detected:* Moves the file to Failed_Invoices and triggers a Telegram duplicate warning.
   * *Route 2 — Validation Failed:* If required fields are missing or abs((Net + VAT) - Total) > £0.02, logs the record in the Needs_Review tab with a Review_Reason and direct File_Link, moves the file to Failed_Invoices, and alerts via Telegram.
   * *Route 3 — Valid & Unique:* Logs the verified transaction into the Invoices tab (including direct Google Drive File_Link), moves the PDF to Processed_Invoices, and sends a Telegram confirmation.
6. *Multi-Module Error Handling:* Dedicated error-handler routes across Google Drive, Gemini AI, and Google Sheets send instant Telegram failure alerts if any API call fails.

---

## 📊 Google Sheets Data Schema

* *Invoices Tab:* Date | Vendor_Name | Invoice_Number | Net_Amount_GBP | VAT_GBP | Total_GBP | File_Link
* *Needs_Review Tab:* Date | Vendor_Name | Invoice_Number | Net_Amount_GBP | VAT_GBP | Total_GBP | File_Link | Review_Reason.
