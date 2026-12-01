<h1 align="center">Hi, I'm Axel Le Roux 👋</h1>

<p align="center">
  Software developer from Villa María, Córdoba, Argentina.<br/>
  Founder of <a href="https://rouxware.com"><b>Rouxware</b></a> · Co-founder of <a href="https://rooterra.com.ar"><b>Rooterra</b></a> · Systems Engineering student at UTN
</p>

<p align="center">
  <a href="https://rouxware.com"><img src="https://img.shields.io/badge/rouxware.com-0f172a?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Rouxware"/></a>
  <a href="https://rooterra.com.ar"><img src="https://img.shields.io/badge/rooterra.com.ar-2f6b3a?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Rooterra"/></a>
  <a href="https://www.linkedin.com/in/axel-le-roux-a9b217242/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:contacto@rouxware.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## 🧩 What I do

**[Rouxware](https://rouxware.com)** — custom software studio. We build and maintain software for businesses, municipalities, media and independent professionals across Argentina:

- 🤖 **AI assistants & WhatsApp bots** on the official WhatsApp API, answering only from the client's own data and handing off to a human when they don't know
- 📅 **Online booking systems** with WhatsApp reminders and self-service cancellation
- 🗂️ **Management systems & CRMs** with users, roles and audit trails
- 📰 **Websites & digital newspapers** with a full newsroom CMS
- 🏛️ **Software for municipalities**: citizen service via WhatsApp, health appointments, complaint tracking, public works maps
- 📱 **Mobile apps** for Android and iOS from a single codebase

**[Rooterra](https://rooterra.com.ar)** — ag-tech company I co-founded. Our main product, **AgroTracker**, connects supervisor, pilot and aircraft in aerial application work: job assignment, live satellite guidance in the field, and audit-ready reports by plot, pilot and campaign.

🎓 Studying **Systems Engineering** at UTN Facultad Regional Villa María.

---

## 🚀 Things I've built

Most client work lives in private repos, so here's what each system does and what it's made with.

### In production

| Project | What it does | Stack |
|---|---|---|
| **Municipal WhatsApp assistant** | Residents book health appointments, file complaints and ask about procedures over WhatsApp. 270k+ messages exchanged, 94% of conversations resolved by the bot alone. Understands voice notes, classifies requests and routes them to the right department. Works with OpenAI, Anthropic or Google and fails over between them. | Fastify · TypeScript · PostgreSQL · Drizzle · Redis · BullMQ · WhatsApp Cloud API · React admin |
| **Digital newspaper + newsroom CMS** | Public site plus the system where the newsroom writes, reviews and publishes. Editorial workflow (draft → review → published → archived), version history, scheduled publishing, zoned front page, ad banners and read counts. | Next.js · React · TipTap · Express · PostgreSQL · Nginx · PM2 · Cloudflare |
| **Public works map** | Open data map any resident can browse. The municipality updates it by uploading a spreadsheet, which the system validates before publishing. Version history, CSV/JSON export. | Fastify · SQLite · React · Leaflet · Playwright |
| **Online booking system** | Clients of an independent professional book from the web; the professional manages agenda, hours and services from a panel. WhatsApp reminders, cancel links, company discounts, personal data consent (Ley 25.326). | Next.js · PostgreSQL · Drizzle · Auth.js · Resend · Docker |
| **AgroTracker** (Rooterra) | Platform for aerial application: API, admin dashboard and the mobile app pilots use in the field. | Django · Next.js · React Native · Expo · TypeScript |

### Open source & side projects

| Project | What it does | Stack |
|---|---|---|
| [**Tracklytics**](https://github.com/Axel19L/Tracklytics) | Real-time F1 telemetry dashboard: live timing, 3D track map, per-driver telemetry charts, race control and weather. | Next.js 16 · React 19 · Three.js · SignalR · TanStack Query · Tailwind |
| [**orientation-platform**](https://github.com/Axel19L/orientation-platform) | Open-source vocational guidance platform for Argentine students finishing high school, with explainable recommendations. | FastAPI · React · PostgreSQL · Docker |
| **OpenLane** | Mobile app to plan, run and analyze swim workouts (pool and open water) with Garmin data import. | React Native · Expo · Zustand |
| **LoteExtract** | Extracts batch numbers and expiry dates from pharmaceutical invoice PDFs and exports to Excel. | Python · Flask · Docker |
| **Alpha 54 Racing** | Website for an F4 Italian Championship racing team. | Next.js · TypeScript |

---

## 🛠️ Tech stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Frontend & mobile**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**AI & integrations**

![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_API-191919?style=flat-square&logo=anthropic&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini_API-4285F4?style=flat-square&logo=google&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)

**Infra & tooling**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 🤝 How I work

1. **Listen first** — understand how you work today and where the time goes before writing a line of code
2. **Start small** — a first version that solves the most urgent problem, not everything at once
3. **Show progress early** — working increments you can react to in time
4. **Stay around** — put it in production and keep it running, with backups and improvements

---

## 📫 Contact

- 💼 Business: [contacto@rouxware.com](mailto:contacto@rouxware.com) · [rouxware.com](https://rouxware.com)
- 🌱 Rooterra: [rooterra.com.ar](https://rooterra.com.ar)
- ✉️ Personal: [lerouxaxel19@gmail.com](mailto:lerouxaxel19@gmail.com)
- 🔗 LinkedIn: [axel-le-roux](https://www.linkedin.com/in/axel-le-roux-a9b217242/)

<p align="center"><i>Lo hacemos nosotros. Lo mantenemos nosotros.</i></p>
