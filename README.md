
# Dawaa دواء — AI Pharmacy Automation

### A pharmacy counter that answers at 3 a.m.

Dawaa is an AI-powered pharmacy automation project designed to simplify medicine ordering and inventory management.

Customers can send a medicine name, describe what they need, or submit a prescription photo. The system interprets the request, matches medicines against a pharmacy catalog, checks availability, and manages reservations.

When a request involves a controlled medicine, an uncertain match, or an unavailable item, it is routed to a pharmacist for review.

**صيدلية لا تنام.**

## 🌐 Live Demo

- [Visit the Website](https://ahmed-emad-moh.github.io/dawaa-pharmacy/)
- [Explore the Live Counter](https://ahmed-emad-moh.github.io/dawaa-pharmacy/#counter)
- [View the Back Office](https://ahmed-emad-moh.github.io/dawaa-pharmacy/#back-office)
- [Explore the Workflow](https://ahmed-emad-moh.github.io/dawaa-pharmacy/#workflows)

## ✨ Features

### AI-Powered Medicine Recognition
- Understands medicine requests in Arabic and English.
- Extracts medicine names and quantities from text or prescription images.
- Uses fuzzy matching to find the closest medicine in the catalog.

### Inventory Management
- Checks medicine availability and stock levels.
- Creates temporary stock reservations.
- Automatically releases expired reservations.
- Tracks low-stock items and inventory errors.

### Pharmacist Review
- Routes uncertain medicine matches and controlled items to a pharmacist.
- Supports approval and rejection through the back office or Telegram.
- Keeps human oversight as part of the ordering process.

### Automated Notifications
- Sends pharmacist notifications through Telegram.
- Reports low-stock items.
- Logs workflow errors for easier troubleshooting.

### Interactive Dashboard
- Live customer counter connected to the n8n workflow.
- Step-by-step execution log.
- Back-office views for catalog, reservations, and errors.
- Masked customer phone numbers in the dashboard.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow automation and business logic |
| Google Gemini | Natural language understanding and prescription interpretation |
| Google Sheets | Medicine catalog, inventory, and reservation data |
| WhatsApp | Customer communication |
| Telegram | Pharmacist notifications and review |
| HTML, CSS, JavaScript | Website and interactive dashboard |

## ⚙️ How It Works

1. **Receive:** A customer sends a medicine request through the ordering interface.
2. **Interpret:** Gemini extracts the requested medicines and quantities.
3. **Match:** The workflow matches the request against the pharmacy catalog.
4. **Validate:** Stock availability and business rules are checked.
5. **Reserve:** Available items are temporarily held for the customer.
6. **Review:** Uncertain or controlled items are sent to a pharmacist for approval.
7. **Notify:** The customer and pharmacist receive the appropriate updates.

## 📦 Reservation and Inventory Logic

- Stock reservations are held for two hours.
- Expired reservations are returned to stock every 15 minutes.
- Low-stock items are reported at 22:00.
- Customer phone numbers are masked in the back office.

## 🚀 Getting Started

### Explore the Website

Open the [live website](https://ahmed-emad-moh.github.io/dawaa-pharmacy/) and explore the interactive counter, dashboard, and workflow visualizations.

### Explore the Source Code

Clone the repository:

```bash
git clone https://github.com/Ahmed-Emad-Moh/dawaa-pharmacy.git
cd dawaa-pharmacy
```

The website is built as a static HTML page and can be opened directly in a browser.

To run the automation, you will need a configured n8n instance and the appropriate credentials and integrations for Gemini, Google Sheets, WhatsApp, and Telegram.

## 🎯 Project Goal

Dawaa explores how AI and workflow automation can improve everyday pharmacy operations.

The goal is to reduce repetitive manual work, simplify medicine requests, improve inventory visibility, and help pharmacists focus on decisions that require human judgment.

The system is designed to assist pharmacists, not replace them. Medicine dispensing and prescription decisions remain subject to professional review.

## 👨‍💻 Author

**Ahmed Emad**

IT student interested in AI, machine learning, and workflow automation.

- [GitHub](https://github.com/Ahmed-Emad-Moh)
- [Live Project](https://ahmed-emad-moh.github.io/dawaa-pharmacy/)
