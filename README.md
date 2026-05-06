# 💳 PayVault — Smart UPI Payment App

> A full-featured UPI-style payment application built in React, showcasing advanced subscription management, autopay automation, and real-time spending analytics. Inspired by PhonePe and Google Pay.

🔗 **Live Demo → [prototype-payvault.netlify.app](https://prototype-payvault.netlify.app)**

---

## 🎯 Why I Built This

Most UPI apps handle payments well — but they do a poor job of helping users **manage recurring subscriptions**. Users forget what they're paying for, miss cancellation windows, and lose track of spending patterns.

PayVault solves this by putting **subscription intelligence at the center** of a payment app — giving users full visibility, control, and analytics over their recurring spend.

This project was built to demonstrate my understanding of **product thinking, UX design patterns, and frontend development**.

---

## ✨ Features

### 💰 Home Dashboard
- Real-time wallet balance display
- UPI ID with quick copy
- Autopay renewal alerts for the week ahead
- Quick action buttons — Send, Request, Scan QR, Recharge, Utility
- Recent transaction history with debit/credit indicators

### 🔁 Subscription Management *(Core Feature)*
- **All subscriptions** in one place with service logo, plan details, and pricing
- **Usage tracking** per subscription — hours watched, storage used, projects active
- **Category filters** — Entertainment, Music, Cloud, Work
- **Autopay status** clearly shown per card — green for ON, orange for Manual
- **Cancel subscription** directly from the card with a confirmation popup
- Cancelled subscriptions move to a dedicated **Cancelled Subscriptions** section
- **Upcoming payments** sorted by days remaining with colour-coded urgency
  - 🔴 Red = due in 1–3 days
  - 🟠 Orange = due in 4–7 days
  - 🔵 Blue = due in 8–14 days

### 📈 Spending Analytics
- **12-month trend chart** with bar graph + smooth line overlay
- Interactive data points with current month highlighted
- **Category breakdown** with percentage bars showing spend split across Entertainment, Music, Cloud and Work
- **Clickable KPI cards** — Monthly spend, Active count, Due Soon — each scrolls to the relevant section

### 👛 Wallet & Autopay
- Wallet balance with Add Money and Withdraw options
- **3 linked bank accounts** with primary account indicator
- **Autopay mandate management** — all subscriptions listed with live ON/OFF status
- Toggling autopay OFF triggers a cancellation confirmation — subscription moves to Cancelled on the Subscriptions page
- **Changes sync instantly** between Wallet and Subscriptions pages

### 👤 Profile
- Edit profile — name, phone, email, UPI ID, date of birth
- Change UPI PIN securely
- View and remove linked devices
- Bank accounts with full IFSC details
- Full transaction history
- Report fraud with category selection and description
- Rate the app, Help & Support with real FAQs
- App Lock and Fraud Alerts toggles

### 💸 Payments
- **Send money** with a numeric keypad — UPI-style
- **Request money** from any UPI ID
- **QR code scanner** UI
- Payment success animation

---

## 🧠 Product Thinking Behind This

| Problem | Solution |
|---|---|
| Users forget active subscriptions | All subs shown in one screen with usage data |
| Hard to know what's due when | Upcoming payments sorted by days, colour coded |
| Autopay feels like a black box | Clear ON/OFF status, mandate management in Wallet |
| No visibility into spending patterns | 12-month trend chart with category breakdown |
| Cancelling is buried in settings | Cancel button directly on every subscription card |

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| React 18 | UI framework |
| React Hooks (useState, useRef) | State management |
| Inline styles | Styling — no CSS framework used |
| SVG (hand-coded) | Trend charts and graphs |
| Create React App | Project setup |
| Netlify | Deployment |

> ⚡ No external UI libraries. No charting libraries. Everything built from scratch.

---

## 🚀 Run Locally

```bash
git clone https://github.com/YOURUSERNAME/payvault.git
cd payvault
npm install
npm start
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 👨‍💼 About

Built by **Shamitha** as a portfolio project to demonstrate product management thinking and vibe coding skills.

📧 pentoshamitha@gmail.com
🔗 [Live App](https://prototype-payvault.netlify.app)
