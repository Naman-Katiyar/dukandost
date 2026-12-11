# DukanDost — Smart Kirana Assistant for Bharat 🇮🇳

**▶ Live demo: https://dukandost.onrender.com** — open it, tap **Billing**, add items, save a bill; dashboard & stock update instantly. Hindi toggle top-right.

**Rack It Up 2026** (48-hour online hackathon) • Theme: **Local Business & Commerce**
Built by **Naman Katiyar** (solo team `namankatiyar120`)

## The problem
India has 12 million+ kirana and local stores. Most still run on paper khata, memory, and guesswork:
- Items finish without warning → customers go back empty-handed
- No proper bills → GST and profit tracking is guesswork
- Udhaar (credit) written in a notebook → forgotten, awkward to ask
- No idea what to reorder, what earns, or what festival demand is coming

## The solution — DukanDost
A free, bilingual (Hindi + English) web app that gives every dukandar a digital dost:

| Feature | What it does |
|---|---|
| 📊 **Dashboard** | Today's sales & profit, low-stock alerts, pending udhaar, 7-day sales chart |
| 📦 **Smart Stock** | Add/search items, margin % per item, one-tap stock +/−, LOW/OUT alerts |
| 🧾 **Instant GST Billing** | Tap-to-add cart, CGST 2.5% + SGST 2.5% bill, print-ready; saving a bill auto-reduces stock |
| 📒 **Udhaar Khata** | Digital credit book with days-pending, partial payments, one-tap polite WhatsApp reminders |
| 🤖 **AI Dost** | Live insights engine: reorder-by-sales-velocity, thin-margin warnings, dead-stock money lock-up, udhaar risk, top sellers, seasonal/festival tips |

All data saves automatically on the device (localStorage), so the app works instantly with demo data and keeps working offline after load. A **Reset Demo Data** button restores the sample store anytime.

## Tech stack
- **Frontend:** HTML, CSS, vanilla JavaScript (responsive, mobile-first, Hindi/English toggle)
- **Backend:** Node.js + Express (static hosting + `/api/health`)
- **Storage:** Browser localStorage (zero setup for shopkeepers)
- **Deployment:** Render (free tier)

## Run locally
```bash
npm install
npm start
# open http://localhost:3000
```

## AI Dost — how the insights work
The insight engine analyses live store data (no external API needed):
- **Reorder urgency:** `daysLeft = stock ÷ (sold ÷ 30)` → alerts when an item will finish in ≤ 4 days, with a suggested order quantity for 14 days
- **Margin check:** flags items earning < 10% margin that sell well, with a suggested price
- **Dead stock:** finds money locked in slow movers and suggests discount/combo clearance
- **Udhaar risk:** surfaces the oldest pending credit with a WhatsApp reminder action
- **Seasonal tips:** month-aware demand advice (festivals, summer, monsoon)

## Impact
- Zero cost, zero training — designed for first-time smartphone shopkeepers
- Hindi-first option for Bharat's dukandars
- Every feature maps to a daily pain point of a real kirana store

---
*All code written during the Rack It Up 2026 hackathon window (11–13 Dec 2026).*
