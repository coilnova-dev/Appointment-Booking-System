# 📅 Appointment Booking System

An automated appointment booking system built with **n8n**, **Tally**, **Google Calendar**, and **Gmail**.

The workflow automatically checks calendar availability before confirming appointments, preventing double bookings.

---

## 🚀 Features

- Receive appointment requests from a Tally form
- Process data with JavaScript
- Check Google Calendar availability
- Automatically create appointments if the slot is free
- Send confirmation emails
- Prevent double bookings
- Notify customers when the requested time is unavailable

---

## 🛠 Tech Stack

- n8n
- JavaScript
- Tally
- Google Calendar API
- Gmail API

---

## 🔄 Workflow

```text
Tally Form
      │
      ▼
Webhook
      │
      ▼
JavaScript
      │
      ▼
Check Calendar Availability
      │
      ▼
IF
├── Available
│     ├── Create Google Calendar Event
│     └── Send Confirmation Email
│
└── Not Available
      └── Send Unavailable Email
```

---

## 📸 Screenshots

### Workflow

![Workflow](screenshots/n8n-workflow.png)

### Tally Form

![Tally](screenshots/tally-form.png)

### Confirmation Email

![Confirmation](screenshots/customer-email.png)

### Unavailable Email

![Unavailable](screenshots/business-notification.png)

---

## 📂 Workflow File

The complete n8n workflow is available in:

```
workflow/appointment-booking-workflow.json
```

---

## ✅ Status

Completed