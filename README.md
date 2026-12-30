<div align="center">

# 🏥 Hospital Appointment System

**Desktop appointment management app with patient and doctor portals**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tkinter-GUI-2C5364?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Storage-JSON-000000?style=for-the-badge&logo=json&logoColor=white"/>
  <img src="https://img.shields.io/badge/Dependencies-none-brightgreen?style=for-the-badge"/>
</p>

</div>

---

## 📌 Overview

A lightweight **hospital appointment automation** app built with Python's standard GUI library, **Tkinter** (with `ttk` widgets).

It supports two roles, **patient** and **doctor**, and stores all data in local JSON files. It runs with **zero external dependencies**.

---

## ✨ Features

### 🧑 Patient Portal
- **Registration & login** with name, email and password (input validated with regex)
- **Dynamic booking**: pick a department (Cardiology, ENT, …) and the doctor list updates automatically
- **Choose a date & time** for the appointment
- **Upcoming / past views**: appointments are split into two lists by date
- **Cancel** any upcoming appointment

### 🩺 Doctor Portal
- **Doctor login** with name and password
- **Appointment list** with patient details, both upcoming and past
- **Automatic status tags** (*Upcoming* / *Past*) based on the current date

---

## 🏗️ Design

```text
┌──────────────────────── Uygulama (tk.Tk) ────────────────────────┐
│  Frame router: cerceveyi_degistir()                               │
│                                                                   │
│   GirisCercevesi ──► Patient frame  ──► book / list / cancel      │
│   (login & sign-up)  Doctor frame   ──► view assigned appointments│
└───────────────────────────────┬───────────────────────────────────┘
                                │  object ⇄ dict serialization
                    ┌───────────┴───────────┐
                    │  Hasta    │   Doktor  │   ← domain models
                    └───────────┬───────────┘
                                ▼
                  hastane_verileri/*.json  (persistent storage)
```

- **OOP domain models**: `Hasta` (patient) and `Doktor` (doctor), each with dict serialization for JSON storage
- **Single-window frame navigation**: one `Tk` root that swaps frames
- **Auto-bootstrap**: on first run it creates `hastane_verileri/` with a default `doktorlar.json`
- **Safe shutdown**: all data is saved when the window closes

---

## 🚀 Getting Started

```bash
git clone https://github.com/Banihzn/Hastane-Randevu-Sistemi.git
cd Hastane-Randevu-Sistemi
python Hastane_Randevu_Sistemi.py
```

Requires **Python 3.8+**. Tkinter ships with the standard Python installer.

---

## 👥 Team

Developed as a team project.

| Contributor | GitHub |
|---|---|
| Ali Said Şaşmaz | [@Alisasmaz1](https://github.com/Alisasmaz1) |
| Bani Haznevi | [@Banihzn](https://github.com/Banihzn) |
