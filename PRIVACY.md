# VORQO Privacy Policy

**App:** VORQO – Garage Management System
**Package:** `com.aistudio.vorqo.kxmpzq`
**Version:** 6.0.0
**Effective date:** December 2026
**Contact:** saadsyed1309@gmail.com

VORQO is an offline-first Android app for garages, workshops and service centers. Your business data stays on your phone. This policy explains what the app stores, what it sends out (very little), and the choices you have.

---

## 1. Short summary

- 📵 Your bills, customers, vehicles, stock, staff, expenses and profit are stored **only on your device**.
- 🚫 **No ads, no analytics trackers, no selling of data.**
- ☁️ Automatic Android cloud backup is **turned off**.
- 📷 A vehicle plate photo leaves your phone **only when you tap Scan**, to read the plate number.
- 🔐 You can protect the app with a **PIN lock** and protect backups with a **password**.

---

## 2. Data stored on your device

VORQO stores the following **locally** on your phone, in an on-device database and app preferences:

- Garage profile (name, address, contact, logo, GST details)
- Customers and vehicles (names, phone numbers, vehicle numbers, kms)
- Service jobs, check-in photos, bills, invoices and payments
- Inventory, parts catalog, stock history and suppliers
- Expenses, staff, attendance and salaries
- Service due reminders and audit logs
- App settings (theme, language, PIN settings)

We (the developer) **do not receive, upload, sell or share** this data. It is not sent to any VORQO server.

---

## 3. Permissions the app uses

| Permission | Why it is needed |
|---|---|
| 📷 **Camera** | To scan a vehicle number plate and to take vehicle check-in photos. Used only when you choose to. |
| 🌐 **Internet** | Only for plate scanning, the optional online parts lookup and sharing features (see sections 4 and 5). |
| 🔔 **Notifications** | To show service due reminders and low-stock alerts. You can turn them off in Android settings. |
| 📳 **Vibration** | For small touch feedback. |

Where possible, VORQO uses Android's Photo Picker, which does not need broad storage permission.

---

## 4. Plate scanner (the only data the app sends out)

When you tap **Scan License Plate**, only the **selected or captured plate photo** is sent securely to **Google Firebase AI Logic (Gemini)** so the plate number can be read and filled in for you.

- The photo is sent **only when you tap Scan**.
- VORQO does **not keep or store** the photo on any VORQO server.
- Google processes the image under its own terms and privacy policy.
- No customer records, bills or other business data are sent with the photo.

If you prefer, you can skip scanning and type the vehicle number yourself.

---

## 5. Optional online parts lookup

The parts catalog can open an online parts search (Boodmo) inside the app. If you use it, the **part name and vehicle search text** you choose are sent to that website to show results. That website is a third party and has its own privacy policy. Do not use this feature if you do not want that text shared. The rest of the app works fully without it.

---

## 6. Backups, export and sharing

- **Automatic Android cloud backup is disabled**, so your customer phone numbers and revenue figures are never uploaded without your action.
- When you **create a backup** or **export data**, the file is saved or shared **only where you choose** (for example your phone storage, Google Drive or WhatsApp).
- You can protect backup files with **AES-256-GCM password encryption**. If you forget the password, the backup cannot be recovered, so keep it safe.
- When you **share a bill or PDF**, only customer-facing information is included. Profit and internal cost details are not printed on the customer copy.

---

## 7. Security

- Optional 4-digit **App Lock PIN**, stored as a salted **PBKDF2-HMAC-SHA256** hash with 210,000 iterations.
- Exponential **cooldown lockouts** after wrong PIN attempts and configurable **auto-lock** when the app is in the background or idle.
- **Screen content is hidden in the Recents screen** while PIN lock is enabled.
- Encrypted backups use **AES-256-GCM**.

No system is perfectly secure. Keep your phone updated, use a screen lock and keep regular backups.

---

## 8. Your control over your data

You own your data and can:
- Edit or delete any record at any time.
- Clear workshop data from **Settings → App Preferences**.
- Export or back up your data whenever you want.
- Remove everything by **uninstalling** VORQO, which deletes the local data from your phone. Backups you saved elsewhere stay where you saved them, so delete those yourself if needed.

---

## 9. Customer data you enter

If you enter your customers' details (names, phone numbers, vehicle numbers), you are responsible for handling that information properly and in line with the laws that apply to your business. VORQO only stores it on your device for your use.

---

## 10. Children

VORQO is a business tool for garage owners and staff. It is not directed at children, and we do not knowingly collect information from children.

---

## 11. Changes to this policy

If the app's data handling changes, this policy will be updated and the effective date above will change. The latest version is always available in the app (**Settings → About VORQO → Privacy Policy**) and in this repository.

---

## 12. Contact

Questions about privacy, data handling or support?

📧 **saadsyed1309@gmail.com**
