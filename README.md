# Automated Invoice Generator using n8n

An automated invoice generation workflow built with **n8n, JavaScript, Gotenberg, Gmail, and Google Sheets**.

This workflow collects invoice details through a form, calculates GST and the final amount, generates a PDF invoice, emails it to the customer, and records the invoice details in Google Sheets.

## Features

- Collect customer and product details through an n8n form.
- Automatically calculate subtotal, GST, and grand total.
- Generate professional PDF invoices using Gotenberg.
- Send invoices to customers through Gmail.
- Store invoice records in Google Sheets.
- Generate a unique invoice number automatically.

## Workflow Architecture

```text
Customer submits invoice form
            |
            v
     Calculate GST
            |
            v
 Generate Invoice HTML
            |
            v
 Convert HTML to PDF
       (Gotenberg)
            |
            v
       Merge Data
            |
       +----+----+
       |         |
       v         v
 Send PDF     Save Invoice
 via Gmail    to Google Sheets
```

## Tech Stack

- **Automation:** n8n
- **Logic:** JavaScript
- **PDF Generation:** Gotenberg
- **Email:** Gmail
- **Data Storage:** Google Sheets
- **Deployment:** Docker

## How It Works

1. The customer submits the invoice form with their details.
2. JavaScript calculates the subtotal, GST amount, and grand total.
3. The workflow generates an HTML invoice.
4. Gotenberg converts the HTML invoice into a PDF.
5. The PDF is emailed to the customer through Gmail.
6. Invoice information is stored in Google Sheets.

## Invoice Calculation Example

| Description | Amount |
|---|---:|
| Quantity | 2 |
| Unit Price | ₹500 |
| Subtotal | ₹1,000 |
| GST (18%) | ₹180 |
| **Grand Total** | **₹1,180** |

## Setup Requirements

Before importing the workflow, make sure you have:

- A running n8n instance.
- Docker installed.
- A running Gotenberg instance.
- A Gmail account connected to n8n.
- A Google Sheets account connected to n8n.

### Gotenberg Setup

Run Gotenberg using Docker:

```bash
docker run -d --name gotenberg -p 3000:3000 gotenberg/gotenberg:8
```

The workflow uses this endpoint:

```text
http://host.docker.internal:3000/forms/chromium/convert/html
```

### Import the Workflow

1. Download `project-02-invoice-generator-sanitized.json` from this repository.
2. Open your n8n instance.
3. Import the workflow JSON.
4. Configure your own Gmail and Google Sheets credentials.
5. Replace the Google Sheets document ID with your own.
6. Ensure the Gotenberg service is running and accessible.
7. Test the workflow before activating it.

## Security Notes

- No personal credentials or OAuth tokens are included.
- Configure your own credentials inside n8n.
- Use your own Google Sheets document ID.
- Do not upload private credentials or customer information to GitHub.

## Project Status

**Completed** — End-to-end workflow tested successfully, including PDF generation, Gmail delivery, and Google Sheets record storage.

## Author

Built as part of my n8n automation learning and portfolio projects.
