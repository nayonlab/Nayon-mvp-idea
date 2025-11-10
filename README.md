# Nayon MVP — Vision & Scope

Problem
Small bars lose money due to lack of inventory control, data entry errors, and lack of reporting.

Solution (MVP)
- Product and ingredient registration (cost per ingredient)
- Web/mobile POS for orders
Persistence in PostgreSQL
- Daily job that sends a summary to the owner (via Telegram/WhatsApp)
Endpoint for reconciling physical count (loss detection)

Suggested Tech Stack
- Backend: FastAPI (Python)
- DB: PostgreSQL
- Frontend: React (PWA)
- Infra: Docker, Render / Railway
- Messaging: Telegram Bot (dev) -> Twilio/Zenvia (prod)

Milestones
1. MVP: Orders + DB + Daily report (4–6 weeks)
2. Pilot with 1 bar
3.5 paying customers

Want to build together?
If you're a full-stack dev interested in cofounder role (equity + revenue share), DM on Instagram: JeanCairuz or email: nayon.lab.official@gmail.com 
