<div align="center">

# 🏨 Hotel Booking AI System

**Manajemen hotel cerdas — AI concierge, dynamic pricing, booking automation & guest experience**

[![WhatsApp](https://img.shields.io/badge/WhatsApp-Concierge-25D366?style=for-the-badge&logo=whatsapp)](https://whatsapp.com)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-412991?style=for-the-badge&logo=openai)](https://openai.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Made in Indonesia](https://img.shields.io/badge/Made%20in-Indonesia-red?style=for-the-badge)](https://github.com/azizaeffendi)

</div>

---

## 🌟 Fitur Utama

### 🤖 AI WhatsApp Concierge
- Check-in/check-out informasi otomatis
- Room service order via chat
- Rekomendasi restoran & wisata lokal
- Permintaan khusus (extra pillow, late checkout)
- Keluhan tamu → eskalasi ke staff + solusi

### 💰 Dynamic Pricing Engine
```
Faktor yang dipertimbangkan:
- Occupancy rate real-time
- Event lokal (konser, konferensi, liburan)
- Kompetitor pricing (web scraping otomatis)
- Histori booking pattern
- Lead time (booking mendadak = harga lebih tinggi)

Hasil: Revenue per available room (RevPAR) +20-35%
```

### 📅 Booking & Channel Management
- Sync ketersediaan ke: Booking.com, Agoda, Traveloka, Airbnb
- Prevent double booking otomatis
- Waiting list management
- Group booking dengan quote otomatis
- Direct booking discount incentive

### ⭐ Review Management AI
```
Auto-respond reviews di:
- Google Maps
- TripAdvisor
- Booking.com
- Traveloka

Response dipersonalisasi per review:
- Positive: ucapan terima kasih + invite kembali + tag highlight
- Neutral: acknowledge + explain + invite direct contact
- Negative: empati + solusi + offline resolution offer
```

### 📊 Analytics Hotel
- Occupancy rate trend (harian/mingguan/bulanan)
- Revenue breakdown per channel & room type
- Guest origin analysis
- Review sentiment trend
- Staff efficiency metrics

---

## 🏗️ Tech Stack
```
Backend:  Node.js + Express + PostgreSQL + Redis
Frontend: Next.js + Tailwind CSS (dashboard)
AI:       OpenAI GPT-4 + LangChain
Bot:      WhatsApp Cloud API
Pricing:  Custom ML model + OpenAI
Channel:  SiteMinder API / direct OTA APIs
```

---

## 📁 Struktur
```
hotel-booking-ai-system/
├── src/
│   ├── concierge-bot/      # WhatsApp AI concierge
│   ├── pricing-engine/     # Dynamic pricing ML
│   ├── channel-manager/    # OTA synchronization
│   ├── review-manager/     # Auto review response
│   └── dashboard/          # Management dashboard
├── docs/
└── examples/
    ├── boutique-hotel/
    ├── budget-guesthouse/
    └── resort/
```

---

## 📜 Lisensi
MIT © [azizaeffendi](https://github.com/azizaeffendi)
<div align="center">**Muhammad Aziz A Effendi** · AI Marketing Engineer · Indonesia</div>