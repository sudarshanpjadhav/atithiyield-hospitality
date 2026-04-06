# AtithiYield - Smart Revenue Management for Indian Guest Houses

**AtithiYield** is a high-performance hospitality management platform designed specifically for independent hotel and guest house owners in Tier-2 and Tier-3 Indian tourist hubs (e.g., Varanasi, Rishikesh, Tirupati, Shimla). It empowers owners to move beyond 'gut-feeling' pricing by syncing live rates based on local demand surges, temple calendars, and regional government exam schedules.

---

## 🚀 The Problem
Small hotel owners in India often lose up to **40% of potential revenue** due to static pricing during high-demand events like local festivals, wedding 'muhurats', or PSC/UPSC exam dates. Current revenue management software is either too expensive or too complex for the 'Atithi' guest house owner who manages operations via WhatsApp and simple ledgers.

## ✨ The Solution
AtithiYield combines hyper-local data scraping with an AI-driven pricing engine. It monitors:
- **Temple Calendars:** High footfall days for Darshans and Melas.
- **Wedding Dates:** Peak demand periods for banquet and room blocks.
- **Exam Schedules:** Large influxes of students and parents in educational hubs.
- **Competitor Pricing:** Real-time monitoring of nearby stays on OTAs.

## 🛠️ Core Features
- **Omni-Channel Sync:** One-tap price updates across MakeMyTrip, Goibibo, and Booking.com.
- **Revenue Clock:** A circular dashboard visual showing weekly earnings growth in **₹ (INR)**.
- **GST-Ready Billing:** Instant HSN-compliant digital invoices sent via WhatsApp.
- **Direct-Book UPI Link:** Generate custom payment links for 0% commission direct bookings.
- **Expense Tracker:** Simple digital ledger for 'Kirana', laundry, and electricity expenses.
- **Profit Leak Radar:** Daily alerts showing exactly how much revenue (in ₹) was lost by underpricing.

---

## 💻 Tech Stack
- **Frontend:** Next.js, TypeScript, Tailwind CSS (Earthy Indian Palette: Saffron, Deep Teal, Slate).
- **Backend:** FastAPI (Python 3.10+).
- **Database:** PostgreSQL.
- **AI Model:** Gradient Boosting Regressor for price elasticity.
- **Integrations:** Twilio/WhatsApp Business API, Razorpay/UPI Gateway.

---

## 📋 Detailed Local Setup Guide

Follow these steps to get AtithiYield running on your local machine (Windows/Mac/Linux).

### 1. Prerequisites
- **Node.js:** v18.0.0 or higher.
- **Python:** v3.10 or higher.
- **Database:** XAMPP (for MySQL) or PostgreSQL installed locally.
- **Git:** For cloning the repository.

### 2. Backend Setup (FastAPI)
1. Navigate to the engine directory:
   ```bash
   cd engine_api
   ```
2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Setup Environment Variables (`.env`):
   ```env
   DATABASE_URL=postgresql://user:password@localhost/atithiyield
   WHATSAPP_API_KEY=your_key_here
   OTA_SYNC_SECRET=your_secret
   ```
5. Run the server:
   ```bash
   uvicorn app.main:app --reload
   ```

### 3. Frontend Setup (Next.js)
1. Navigate to the web directory:
   ```bash
   cd web_ui
   ```
2. Install Node packages:
   ```bash
   npm install
   ```
3. Configure Local Environment (`.env.local`):
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:8000
   NEXT_PUBLIC_CURRENCY=INR
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open [http://localhost:3000](http://localhost:3000) in your browser.

### 4. Database Initialization (Optional via XAMPP)
- If using MySQL via XAMPP, open **phpMyAdmin**.
- Create a new database named `atithiyield_db`.
- Import the provided `schema.sql` (if available) or let the SQLAlchemy models auto-generate the tables on first run.

---

## 💰 Monetization Model (India Market)
- **Basic (Up to 15 Rooms):** ₹1,499 / Month
- **Pro (Up to 40 Rooms):** ₹3,499 / Month
- **Enterprise (Multi-property):** ₹7,999 / Month
- **Platform Fee:** 0.5% on direct UPI-processed bookings.

## 🇮🇳 Why AtithiYield?
In India, hospitality is about 'Atithi Devo Bhava'. AtithiYield ensures that while you provide the best service to your guests, our AI ensures you get the best value for your hard work, helping you climb the **Locality Leaderboard** in your PIN code.