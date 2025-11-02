# MyMood – Personal Journal & Mood Tracker

---

## Description
**MyMood** ek full-stack web application hai jahan users apne **daily moods aur thoughts likh sakte hain**, bilkul ek personal diary ki tarah.  
App unke mood patterns ko visualize karta hai via **interactive charts** (Pie/Line charts) jisse wo apne emotional trends samajh sakte hain.  
Iska UI ek **soothing dark mode** theme mein design kiya gaya hai — eyes ke liye relaxing, aur experience ekdum personal aur premium lagta hai. 🌙✨  

---

## Problem
Aaj ke busy life mein log apni feelings express nahi kar paate, aur stress ya emotions ko track karna mushkil ho jaata hai.  
MyMood ek safe aur private platform provide karta hai jahan user apne emotions likh kar apne mental patterns samajh sake aur emotionally aware ban sake.  

---

## Approach / Solution
- A modern journaling web app built using **MERN Stack (MongoDB, Express, React, Node)**  
- Simple authentication (login/signup) system  
- Daily mood + note entry system  
- Interactive mood analytics chart  
- Professional dark UI using Tailwind CSS + Framer Motion  

---

## Core Features
1. **Authentication System**  
   - Secure Signup/Login using JWT  
   - Password hashing with bcrypt  

2. **Daily Journal Entry**  
   - Add mood (dropdown/emojis) + text notes  
   - Auto-save with date & time  
   - Edit/Delete previous entries  

3. **Mood Analytics Dashboard**  
   - Pie or Line charts to show mood trends  
   - Weekly/monthly filters  
   - Recharts / Chart.js integration  

4. **Calendar View (Optional)**  
   - Visualize mood colors on calendar dates  

5. **Relaxing Dark UI (Midnight Calm Theme)**  
   - Modern dark theme with soothing color tones  
   - Framer Motion animations for smooth transitions  
   - Clean typography (Inter / Poppins)  

---

## Theme: “Midnight Calm”
> A minimal, dark, emotionally relaxing theme — built to make journaling feel private, peaceful, and premium.  

| Element | Color | Description |
|----------|--------|-------------|
| Background Primary | `#0D1117` | Deep soft black-blue |
| Background Secondary | `#161B22` | Slight contrast container background |
| Text Primary | `#E6EDF3` | Gentle off-white |
| Text Secondary | `#9BA3AF` | Muted gray |
| Accent (Mood Highlight) | `#6EE7B7` | Soothing teal-green |
| Error/Negative | `#F87171` | Soft coral red |
| Card Shadow | `rgba(255,255,255,0.05)` | Smooth low-contrast shadow |

---

## UI Pages

### 1️⃣ Landing Page
- Gradient dark background (`from-[#0D1117] to-[#161B22]`)  
- Floating blurred shapes using Framer Motion  
- Welcome heading: *“Reflect. Relax. Record your mood.”*  
- CTA: **Login** / **Sign Up** (rounded teal buttons)  

### 2️⃣ Dashboard
- Navbar with transparent blur effect  
- Left: “Add New Entry” form  
- Right: Mood chart section (Pie/Line Chart)  
- Smooth fade-in cards for each entry  

### 3️⃣ Journal Entry Page
- Large textarea (“How are you feeling today?”)  
- Emoji mood selector (😊 😢 😡 😴 etc.)  
- Save button with teal glow hover  
- Entries shown in scrollable list  

### 4️⃣ Analytics Page
- Charts showing mood history  
- Weekly/Monthly filter buttons  
- Pastel chart colors (no harsh tones)  

---

## Tech Stack
**Frontend:** React, Tailwind CSS, Framer Motion, Recharts / Chart.js  
**Backend:** Node.js (Express.js)  
**Database:** MongoDB (Mongoose)  
**Authentication:** JWT + bcrypt  
**Deployment:** Render / Vercel / MongoDB Atlas  

---

## Folder Structure Example
