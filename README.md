<div align="center">

# 🚗 VORQO

### Garage Management System

**Run your garage the smart way. Bills, stock, customers, profit and reports in one fast, offline-first app.**

![Version](https://img.shields.io/badge/version-5.0.0-2F80FF?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-PWA%20(Android%20%7C%20iOS%20%7C%20Web)-0A1120?style=for-the-badge)
![Offline](https://img.shields.io/badge/works-offline-22C55E?style=for-the-badge)
![Theme](https://img.shields.io/badge/theme-dark%20%2B%20light-7C3AED?style=for-the-badge)
![Made for](https://img.shields.io/badge/made%20for-Indian%20garages-F59E0B?style=for-the-badge)

</div>

---

## 📖 About

**VORQO** replaces the paper notebook of a small car garage, workshop or service center with a clean, modern, mobile-first app. Create bills in three steps, link every bill to your spare-parts stock, see the **exact profit of each bill**, track dues, manage staff and expenses, and get clear reports, all from your phone, **even without internet**.

Built for the way Indian garages actually work: **₹ currency**, lakh/crore formatting (`₹1,48,250`), WhatsApp sharing, GST option, manual due control and vehicle numbers like `MH12AB1234`.

---

## ✨ What Makes VORQO Unique

| | Feature | Why it matters |
|---|---|---|
| 💰 | **Profit shown on every bill** | You know your real earning the moment you create a bill, not at month end. |
| 🔗 | **Inventory linked to billing** | Add a part to a bill and stock reduces automatically, with a **Before → After** stock table on every bill. |
| ✍️ | **Manual Due Control** | Real garages give discounts, round-offs and "I'll pay later". You decide the due amount yourself. |
| 🧩 | **Custom parts on the fly** | Part not in stock? Add it to the bill in seconds without touching inventory. |
| 👆 | **Tap-to-see graphs** | Tap any point on a graph to see that day's exact amount. |
| 📷 | **Number-plate scan** | Take a photo, and the vehicle number is filled automatically (Gemini AI). |
| 📴 | **True offline-first** | All data lives on your device. No internet, no problem. |
| 🔐 | **Private by design** | PIN lock, encrypted backups, no trackers, no selling of data. |
| 🏢 | **Multi-garage support** | Run more than one workshop from a single app. |
| 🌗 | **Dark and Light themes** | Easy on the eyes in the workshop, readable in sunlight. |

---

## 🧰 Features

### 🏠 Dashboard
- 📈 Profit, 💵 Revenue, 🧾 Expenses and 🚘 Total Vehicles at a glance, with growth `↑ +18%`
- 🍩 Job Status donut: In Progress, Waiting Parts, Ready, Delivered
- ⚡ Quick Actions: New Job, Add Vehicle, Inventory, Customers (customizable)
- 📅 Today's Activity: bills created, expenses added, parts used, today's profit
- ➕ Floating **Create / Add** menu: New Job, Add Expense, Add Stock, Record Payment

### 🧾 Billing and Invoices
- 🪜 **3-step flow:** Vehicle and Customer → Services and Parts → Review and Bill
- 🛠️ Services with descriptions and prices
- 📦 Parts from inventory (auto price, live stock) or **custom parts**
- 🏷️ Discount, received amount, payment mode (Cash / UPI / Card / Bank)
- ⏳ Manual due amount, with status **Paid ✅ / Partial 🔵 / Pending 🟡 / Draft 📝**
- 💹 Automatic **profit calculation** per bill
- 📉 Inventory Impact table (stock before and after)
- 🖨️ Print / PDF invoice with logo, GST, bill number and signature line (profit never printed on the customer copy)
- 📲 Share on WhatsApp or any app
- ✏️ Edit, duplicate, record extra payment, delete (with undo)

### 📦 Inventory Management
- ➕ Add, edit and delete parts with photo, category, purchase and selling price
- 🔼🔽 Stock In / Stock Out with supplier and remarks
- 🗂️ Category-wise parts (Engine, Filters, Brakes, Oil and more)
- 🕘 Complete Stock History and Usage History (which bills used the part)
- 🚨 **Low Stock alerts** with notification badge
- 🔗 Fully linked with billing and reports

### 🔧 Jobs / Work Orders
- Create jobs, assign staff, track status, and **convert a job to a bill** in one tap

### 👥 Customers and Vehicles
- Customer profiles with phone, call and WhatsApp buttons
- Vehicle list with kms and full **service history timeline**
- Total business and pending dues per customer

### 💸 Expenses, Staff and Suppliers
- 🧾 Expenses by category: Parts, Electricity, Salary, Rent, Other
- 🧑‍🔧 Staff list, daily attendance and salary payment
- 🚚 Suppliers and purchase history

### 📊 Reports and Analytics
- 🔎 **Overview** with profit, revenue, expenses and vehicles serviced
- 💳 **Sales Report** for bills, services and parts
- 🧮 **Expense Report** with category donut
- 📦 **Inventory Report** for stock value, usage, low stock and most-used parts
- 🛠️ **Service Report** for top services and earnings
- 📈 **Profit Analysis** for trends and breakdown
- 🚗 **Vehicle Report** for visits and history
- 🗓️ Today / This Week / This Month / Custom range
- 📤 Export to PDF and Excel

### ⚙️ Settings and System
- 🏪 Garage profile: name, address, contact, logo
- 🧾 Bill settings: prefix, GST on/off, footer note, terms
- 🎨 App preferences: theme, currency, date format, language
- 💾 **Data Management:** Create Backup, Restore, Export, Import
- ℹ️ System Information and About VORQO (v5.0.0)

---

## 🔒 Security and Privacy

- 🔑 **No hard-coded API keys.** Secrets stay in environment variables or a server-side proxy.
- 🔐 PIN lock with salted hash, attempt limits and auto-lock
- 🛡️ Encrypted backups (AES-GCM) and strict import validation
- 🧼 XSS and Excel-formula-injection protection, strict Content Security Policy
- 🕵️ Audit log of edits and deletes, plus a 30-day recycle bin
- 🚫 No ads, no trackers, no data selling. Data stays on your device.

---

## 🎨 Design

- 🌌 Deep navy dark theme with electric-blue accents, plus a clean light theme
- 🟢 Single green accent for profit graphs, with smooth curves and tap-to-inspect tooltips
- 🫧 Rounded glass-style cards, floating bottom navigation, bottom sheets
- 🔤 Inter font, ₹ lakh formatting, mobile-first layout

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| ⚛️ UI | React + TypeScript |
| 🎨 Styling | Tailwind CSS |
| 💾 Storage | IndexedDB (offline-first) |
| 📊 Charts | Recharts |
| 🧾 PDF / Excel | jsPDF + SheetJS |
| 🤖 Plate scan | Gemini API (via secure proxy) |
| 📱 App mode | Installable PWA |

---

## 🚀 Getting Started

```bash
# 1. Clone or download the project (export from Google AI Studio)
git clone <your-repo-url>
cd vorqo

# 2. Install dependencies
npm install

# 3. Add your environment variables
cp .env.example .env
# then set your own key in .env (never commit this file)

# 4. Run locally
npm run dev

# 5. Build for production
npm run build
```

📱 **Install on phone:** open the app link in Chrome (Android) or Safari (iPhone), then tap **Add to Home Screen**.

---

## 🧭 Project Structure

```
vorqo/
├── src/
│   ├── screens/        # Home, Bills, Inventory, Reports, Settings...
│   ├── components/     # Cards, charts, sheets, nav
│   ├── db/             # IndexedDB stores and seed data
│   ├── lib/            # calculations, pdf, backup, plate scan
│   └── theme/          # dark / light tokens
├── public/             # manifest, icons
└── .env.example        # placeholder variables only
```

---

## 💡 Why VORQO?

- ✅ **Simple.** A garage owner can learn it in minutes.
- ✅ **Accurate.** One calculation file powers bills, dashboard and reports, so numbers always match.
- ✅ **Practical.** Manual dues, custom parts and WhatsApp sharing fit daily garage life.
- ✅ **Safe.** Offline, encrypted backups and no data leaks.
- ✅ **Complete.** Billing, stock, staff, expenses and reports in one app, with no extra subscriptions.

---

## 🗺️ Roadmap

- [ ] 🔔 WhatsApp due-payment reminders
- [ ] 🗣️ Hindi and Marathi language packs
- [ ] ☁️ Optional encrypted cloud backup
- [ ] 🧑‍🤝‍🧑 Multi-user roles (owner, mechanic, accountant)
- [ ] 🧮 GST-ready invoice formats
- [ ] 📅 Service reminders for customers

---

## 🤝 Contributing

Ideas and bug reports are welcome. Open an issue, or fork the repo and send a pull request.

## 📄 License

Add your license here (for example MIT), or mark the project **All Rights Reserved** if it is private.

---

<div align="center">

**Made with ❤️ for garage owners**

🔧 *Stop guessing. Start growing.* 🔧

</div>
