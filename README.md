# 🏥 Clinic Manager

DocPulse-inspired clinic management software — **patient records + staff attendance** — in a single HTML file. No install, no server, no internet needed. Data stays on the device (localStorage).

## How to run

Just double-click `index.html` (or drag it into any browser — Chrome/Edge/Firefox/Safari).

> Data is saved in the browser's localStorage of the device you use it on. Use the **Backup tab** to download a JSON backup regularly, and to move data to another device (export on one, import on the other).

## Features

| Tab | What it does |
|---|---|
| 📊 Dashboard | Total patients, staff, today's present/absent, today's visits, today's attendance strip, recent patients |
| 🧑‍🤝‍🧑 Patients | Add / edit / delete patients (name, phone, age, gender, address, notes). Search by name/phone/ID. Per-patient **visit history** (date, complaint, diagnosis, treatment, fees) |
| 📋 Attendance | Add/edit/remove staff (receptionist, nurse, doctor, pharmacist…). Daily register — mark **Present / Absent / Leave** per day. "Mark All Present". Date navigation + **monthly calendar view** per staff |
| 💾 Backup | Export JSON backup, import JSON backup, load demo data, erase all data |

## Files

- `index.html` — the entire app (design + logic)
- `README.md` — this file

## Tech

- Vanilla HTML/CSS/JS — zero dependencies, works offline
- Data model: patients (with visits), staff, attendance map keyed by date + staff id
- Design: dark luxe emerald + gold, glassmorphism (same design language as the Sanjeevani Homeo prototype)
