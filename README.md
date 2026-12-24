# SuperStock — Public beta

> ⚠️ **THIS IS A TEST VERSION (BETA)**
> SuperStock is in beta. It may contain errors. **If you find a bug, report it** — your report helps us fix it before commercial release.

[![License: Proprietary](https://img.shields.io/badge/Licencia-Propietario-red)](LICENSE)

---


<p align="center">
<img src="assets/portada-windows.png" alt="SuperStock — Punto de venta e inventario para Windows" width="720">
</p>

▶️ **[Watch the demo video](https://g7-enterprise.github.io/superstock/assets/video-superstock.mp4)** — SuperStock in action

## 🌐 Languages

- **English** — this file
- [Español](README.es.md) · [Italiano](README.it.md) · [Français](README.fr.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

The **installer** also includes **português (Brasil)** — 7 languages in total.

---

## What is SuperStock?

SuperStock is a point-of-sale and inventory system for Windows with:

- 💰 **Cash register and sales** — receipts, mixed payments, credit, returns, shift closures
- 📦 **Batch inventory** — entries, exits, minimum stock, waste, orders with advance payment
- 👥 **Customers and credit** — accounts, agenda, purchase history
- 📱 **Android mobile app** — catalog, orders from your phone, payment queue on the Master
- 🌐 **Master/Esclavo network** — one central store and several autonomous registers that sync
- 🧾 **HTML/PDF web catalog** — to publish your store online
- 🧑‍💼 **HR** — employees, time clock, schedules, vacations, evaluations, payroll
- 🌍 **Interface in 6 languages** + **interactive manual** with voice in 6 languages
- 🔒 **Per-machine licenses** with a 30-day free trial

---

## 📥 Requirements

| Component | Requirement |
|---|---|
| System | Windows 10/11 (64-bit) |
| Database | [XAMPP](https://www.apachefriends.org/) with **MySQL** (port 3306) — [official download](https://www.apachefriends.org/download.html) |
| Network (optional) | For Master/Esclavo mode: local network between machines |
| Mobile (optional) | Android 8+ for the SuperStock Mobile app |

> **Do not include XAMPP in the trial if you already have MySQL/MariaDB** — you only need the service running on port 3306.


📖 **[Interactive manual online](https://g7-enterprise.github.io/superstock/manual/)** — available in 6 languages with voice read-aloud.

⬇️ **[Download XAMPP](https://www.apachefriends.org/download.html)** — choose the Windows installer.

---

## 🚀 Installation (summary)

1. Install **XAMPP** and start **MySQL** from the control panel.
2. Run `SuperStock_Network_Setup_vX.X.X.exe` → choose language → **Master** (single store) or **Slave** (autonomous register that connects to a Master).
3. On first launch, the wizard will ask for your **company details** (the `tenant_id` is generated automatically), your **tax ID (RUC)** and the **administrator user**.
4. The program creates the database automatically.

> The **tenant_id** identifies your company in the cloud. Do not share it or change it manually.

📖 **Full manual**: it is installed next to the program (`MANUAL_SUPERSTOCK_INTERACTIVO_*.html`) and is also available in the help menu, with language selector and text-to-speech.

---

## 📱 Mobile app

<p align="center">
<img src="assets/portada-android.png" alt="SuperStock Mobile para Android" width="360">
</p>


`SuperStock_Mobile.apk` — catalog, orders and payments from Android, works from anywhere with internet. Pairing via **code** generated on the Master (Mobile licenses) or QR/local network.

---

## 🐛 How to report errors (important!)

Open an **Issue** in this repo with:

- [ ] **Version** of the program (shown in the window title / `version.json`)
- [ ] **What you were doing** (e.g., "cancel sale", "change language to German")
- [ ] **What happened** (exact error text or strange behavior)
- [ ] **Screenshot** if applicable
- [ ] **Logs**: look for them in the installation folder (`logs/` or next to the exe) and attach the most recent one

Quick template:

```
Version: 4.6.xxx
Steps: 1) ... 2) ...
Expected result: ...
Actual result: ...
```

---

<details>
<summary>🔍 Keywords and search terms</summary>

SuperStock is a **point of sale (POS) and inventory system** for Windows and Android, multi-currency (USD/NIO), with billing, stock control, customers, credit management and mobile sync.

### By feature
inventory management system · stock control system · point of sale software · billing and invoicing software · cash register system · multi-currency POS (USD/NIO) · exchange rate calculator · mixed payments (cash/card/credit) · returns and shrinkage control · product catalog with images · expiry date tracking · customer and credit portfolio management · customer agenda · cash register closing / sales history · VAT exempt / tax calculation · percentage and fixed-amount discounts · batch inventory · layaway with deposit · HR and payroll · mobile sync · WhatsApp integration · user roles and permissions

### By business type
software for clothing stores · boutiques · perfume and cosmetics shops · pharmacies · supermarkets and minimarkets · hardware stores · distributors · retail businesses · SMB / SME management software · small business ERP

### By region and language
facturación Nicaragua · POS Nicaragua (cordobas and dollars) · sistema de inventario en español · software de punto de venta en español · Latin America stock control

### In Spanish
sistema de inventario · control de inventario · punto de venta · software de facturación · caja registradora · control de stock y cobros · facturación multimoneda · POS dólares y córdobas · mermas y devoluciones · inventario por lotes · pymes

</details>

---

## ⚖️ Legal notice — BETA

- This is a **test version** with no warranty. Use **test data**, not real customer data.
- The program is license-protected: each PC is identified by hardware and has a **30-day trial**.
- Do not redistribute the installer as your own or remove license notices.
- Errors found during the beta will be fixed before commercial release.

© 2026 G7 Enterprise — All rights reserved.
