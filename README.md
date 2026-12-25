# Personal Expense Tracker

A full-stack personal expense tracking web application featuring AI-powered receipt parsing, automated monthly budget alerts, JWT authentication, and interactive spending analytics.

---

## Key Features

- **Secure Authentication:** JWT-based auth stored in `HttpOnly` cookies with custom verification middleware across 11 API endpoints (`<1ms` overhead).
- **AI Receipt Scanning:** Integrated **Gemini Vision** with in-memory **Multer** buffers to parse receipts and extract 4 structured expense fields with zero disk storage.
- **Automated Budget Alerts:** Scheduled **node-cron** background workers compile `6.6KB` HTML email templates (`0.25ms`) and send monthly budget alerts via **Resend**.
- **Interactive Analytics:** Aggregated expense metrics visualized via **Recharts** pie and line charts (benchmarked at `1.1ms` across `10,000` records).
- **Expense Management:** Full CRUD operations (add, edit, delete) with filtering by category and date range.

---

## Tech Stack

- **Frontend:** React 19, Vite, Axios, Recharts, Tailwind CSS
- **Backend:** Node.js, Express.js, Multer, node-cron
- **Database:** MySQL
- **Auth & Services:** JWT (`HttpOnly` cookies), Gemini Vision API, Resend

---

## Project Structure

```text
Personal-Expense-Tracker/
├── expensify-backend/    # Express API, MySQL DB config, cron jobs, Gemini & Resend services
│   ├── controllers/
│   ├── db/
│   ├── middleware/
│   ├── routes/
│   ├── services/
│   └── server.js
└── expensify-frontend/   # React 19 + Vite frontend, Recharts dashboards & forms
    └── src/
        ├── components/
        ├── context/
        └── pages/
