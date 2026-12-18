<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f3460,100:00d4aa&height=200&section=header&text=Divyansh%20Dwivedi&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20%2B%20AI%20Engineer%20%7C%20Building%20things%20that%20matter&descAlignY=58&descSize=16&animation=fadeIn" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=800&color=00D4AA&center=true&vCenter=true&multiline=false&width=700&lines=React+%2B+Django+%2B+AI+%E2%80%94+Full+Stack+Developer;LLM+Integration+%7C+RAG+Pipelines+%7C+Generative+AI;n8n+Automation+%7C+OpenAI+%7C+Groq+%7C+LangChain;Freelance+Dev+%7C+SIH+Participant+%7C+Always+Building" alt="Typing SVG" />
</a>

<br/>

<p>
  <img src="https://komarev.com/ghpvc/?username=Divyansh1610&style=for-the-badge&color=00d4aa&label=PROFILE+VIEWS" />
  &nbsp;
  <a href="https://www.linkedin.com/in/divyansh-dwivedi1610">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  &nbsp;
  <a href="mailto:divyanshdwivedi110@gmail.com">
    <img src="https://img.shields.io/badge/Email-Hire%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  &nbsp;
  <a href="https://leetcode.com/u/Divyansh1610/">
    <img src="https://img.shields.io/badge/LeetCode-100%20Days%20Badge-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" />
  </a>
</p>

</div>

---

## `whoami`

```python
divyansh = {
    "name"        : "Divyansh Dwivedi",
    "location"    : "Lucknow, Uttar Pradesh 🇮🇳",
    "education"   : [
                      "B.Tech CSE — SRMU (2024–2027)",
                      "B.Sc Mathematics, Statistics & CS — NPC (2024)",  # dual degree
                    ],
    "identity"    : ["Full-Stack Developer", "AI/GenAI Engineer", "Freelance Dev"],
    "stack"       : ["Next.js", "React", "Django", "TypeScript", "Python", "LangChain", "LangGraph", "n8n"],
    "currently"   : "Building AI-powered web apps & looking for SDE/AI internships",
    "fun_fact"    : "I finished a B.Sc while starting a B.Tech. Stats brain + dev hands.",
}
```

---

## ⚡ What I Actually Build

> I don't collect tutorial projects. Every repo here is something I shipped — with real users, real clients, or real hackathon stakes.

<br/>

### 🎓 NextCampus — AI College Discovery Platform (RAG)
> *Full-Stack · Next.js 16 + PostgreSQL + pgvector + Gemini API · Live on Vercel*

A full-stack platform for discovering, comparing, and shortlisting Indian engineering colleges — 28+ real IITs, NITs, IIITs, and top private/government institutions. A **RAG layer** runs on **pgvector embedded directly inside PostgreSQL** (no separate vector DB), powering a grounded AI College Advisor chat widget, per-college AI Insights, and an AI-generated Compare Verdict. Grounded, data-backed answers are explicitly separated from AI-speculated content to avoid hallucinated claims.

| Layer | Tech |
|-------|------|
| Frontend | Next.js 16 (App Router) · TypeScript · Tailwind CSS · Framer Motion |
| Backend | Next.js API Routes · Prisma ORM |
| Database | PostgreSQL (Neon) · pgvector for embedding-based similarity search |
| AI Layer | Gemini embeddings (`gemini-embedding-001`) + generation (`gemini-flash-latest`) · RAG |
| Auth | JWT-based auth with bcrypt password hashing |
| Deploy | Vercel |

**Key achievements:**
- 🔎 RAG-grounded semantic search over 28+ colleges via Gemini embeddings + pgvector cosine similarity — no separate vector-DB infra
- 🤖 AI College Advisor chat widget + AI Insights + Compare Verdict, with grounded vs. speculative content clearly labelled
- 🔐 JWT-authenticated dashboard with save/compare (up to 3 colleges side-by-side)
- 🛠️ Resolved a monorepo Vercel deployment issue and shipped full mobile responsiveness

[![Live Demo](https://img.shields.io/badge/Live_Demo-next--campus--pearl.vercel.app-00d4aa?style=for-the-badge&logo=vercel&logoColor=white)](https://next-campus-pearl.vercel.app)
[![GitHub](https://img.shields.io/badge/View_Repo-DIVYANSH1610%2FNext--Campus-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DIVYANSH1610/Next-Campus)

---

### 🧠 LeetCode AI Sync — Automated RAG-Powered Solution Archive
> *AI Automation · Python + Gemini API + ChromaDB + GitHub Actions · Runs Every 6h*

An end-to-end pipeline that automatically syncs accepted LeetCode submissions to GitHub, enriches each one with Gemini-generated approach explanations, complexity analysis, and pattern tags, then embeds the whole archive into ChromaDB — turning solved problems into a **semantically queryable RAG knowledge base**. Ask *"have I solved anything like this before?"* and get a grounded answer against your own solved history.

| Layer | Tech |
|-------|------|
| Data Source | LeetCode GraphQL API |
| Enrichment | Gemini 2.5 Flash-Lite (approach, complexity, pattern, improvements) |
| Vector Store | ChromaDB · `gemini-embedding-001` embeddings |
| RAG Interface | Rich-based CLI query loop |
| Automation | GitHub Actions cron (every 6 hours) |

**Key achievements:**
- 🔁 Fully automated sync → enrich → embed pipeline on a 6-hour GitHub Actions cron, zero manual upkeep
- 🧩 Idempotent upserts prevent duplicate processing on interrupted or re-triggered runs
- 🤖 Gemini-powered enrichment turns bare solution files into reviewable study artifacts, like a senior engineer's PR review
- 🔎 RAG knowledge base over the full archive via ChromaDB + Gemini embeddings

[![GitHub](https://img.shields.io/badge/View_Repo-DIVYANSH1610%2Fleetcode--ai--sync-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DIVYANSH1610/leetcode-ai-sync)

---

### 🚗 MotoE Garage (AutoIntel) — AI Car Intelligence & Telemetry Platform
> *Full-Stack · React 19 + Django 6 REST + Gemini 2.5 Flash · Live on Vercel & Render*

A full-stack, racing-cockpit automotive platform featuring a **240-frame interactive 360° hero viewer**, **30 flagship car dossiers** enriched via cached Wikipedia summaries, a **Head-to-Head Compare Arena** (up to 3 cars side-by-side with AI verdicts), a multi-turn **AI Garage Assistant**, and an **8-factor Used Car Buying Advisor**.

| Layer | Tech |
|-------|------|
| Frontend | React 19 (Vite 8) · React Router v7 · Framer Motion · Swiper · Custom Racing HUD CSS |
| Backend | Django 6 · Django REST Framework · Session Auth + CSRF Protection |
| AI Layer | Gemini 2.5 Flash · Keyword-Weighted RAG · Multi-Factor Scoring Engine + Rule-Based Fallbacks |
| Data & Storage | Cached JSON Catalog (30 cars) · Wikipedia API Cache · SQLite / PostgreSQL (Favorites, Saved Comparisons, Activity Feed) |
| Deploy | Vercel (Frontend SPA) · Render (Backend API & Media) |

**Key achievements:**
- 🏎️ Interactive 360° showroom viewer, live catalog search/filter/sort, and a Performance Telemetry Leaderboard (Power, Top Speed, 0–100 km/h)
- ⚖️ Head-to-Head Compare Arena comparing 2–3 cars with normalized telemetry bars, Best-in-Class badges, saved comparisons, and priority-aware AI verdicts
- 🤖 Multi-turn AI Garage Assistant (catalog RAG + car-scoped modal chat) and an 8-factor Used Car Buying Advisor with INR fair-price guidance & inspection checklists
- 🔒 Session + CSRF authentication protecting Favorites, AI endpoints, and a live user Dashboard with saved machines and timestamped activity history

[![Live Demo](https://img.shields.io/badge/Live_Demo-moto--e.vercel.app-00d4aa?style=for-the-badge&logo=vercel&logoColor=white)](https://moto-e.vercel.app)
[![GitHub](https://img.shields.io/badge/View_Repo-DIVYANSH1610%2FMotoE-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DIVYANSH1610/MotoE)

---

### 🚨 RESQ — Real-Time AI Disaster Management Platform
> *Full-Stack · React + Firebase + Groq AI · SIH Project · 3rd Place Campus*

A production-grade disaster response system built for Smart India Hackathon 2025. Connects citizens to safe zones, volunteers, and emergency services through AI-powered routing and real-time communication.

| Layer | Tech |
|-------|------|
| Frontend | React.js · Tailwind CSS · Dynamic Routing |
| Backend | Node.js · Firebase Auth · Realtime DB · Cloud Messaging |
| AI Layer | Groq AI (emergency guidance) · AutoQ predictive routing |
| Maps | Google Maps API · Geolocation · Evacuation path generation |
| Deploy | GitHub Pages · GitHub CI/CD |

**Key achievements:**
- 🗺️ AutoQ predictive evacuation routing with real-time path generation
- ⚡ 30% reduction in UI load time via optimized API handling
- 🏆 Cleared SIH internal rounds · 3rd place at campus level (20+ competing teams)
- 📡 Real-time SOS alerts, Q-link communication, Q Badge volunteer system

[![Live Demo](https://img.shields.io/badge/Live_Demo-RESQ_Platform-ff4757?style=for-the-badge&logo=githubpages&logoColor=white)](https://divyansh1610.github.io/RESQ/)
[![GitHub](https://img.shields.io/badge/View_Repo-DIVYANSH1610%2FRESQ-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DIVYANSH1610/RESQ)

---

### 🏔️ Fat2Fit by Eddeys — Freelance Client Website
> *Freelance · Commercial Project · Live Client · Health & Wellness Industry*

A fully commissioned freelance website for **Fat2Fit by Eddeys** — India's high-altitude weight loss camp brand. Delivered end-to-end: from client brief to production deployment. Real client. Real money. Real deadline.

| Aspect | Detail |
|--------|--------|
| Client | Fat2Fit by Eddeys — health retreat brand, Lucknow |
| Scope | Brand website · Landing page · Mobile-responsive · WhatsApp CTA |
| Role | Sole developer — design, build, deploy |
| Status | ✅ Live in production |

**Key achievements:**
- 💼 Solo client delivery — managed communication, iterations, and deployment
- 📱 Mobile-first responsive design with optimized image galleries
- 🔗 WhatsApp CTA integration for direct client-lead conversion
- 🌐 Fully live commercial product

[![Live Site](https://img.shields.io/badge/Live_Site-fat2fitbyeddeys.com-ff6b35?style=for-the-badge&logo=googlechrome&logoColor=white)](https://fat2fitbyeddeys.com)

---

### 🏥 HEAL — Secure Digital Health Identity (SIH 2025)
> *Hackathon · React + TypeScript + shadcn/ui · Smart India Hackathon*

An Aadhaar-linked digital health identity system enabling patients and doctors to securely manage, share, and access health records via QR codes. Built for Smart India Hackathon 2025.

| Layer | Tech |
|-------|------|
| Frontend | React · TypeScript · Vite · shadcn/ui · Tailwind CSS |
| Auth | Aadhaar ID validation · Role-based access (Patient / Doctor) |
| Features | QR code generation · Health record storage · Secure sharing |
| Deploy | Lovable |

[![Live Demo](https://img.shields.io/badge/Live_Demo-health--id--joy.lovable.app-6c5ce7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://health-id-joy.lovable.app)
[![GitHub](https://img.shields.io/badge/View_Repo-Divyansh1610%2Fheal-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Divyansh1610/heal)

---

### 📊 Netflix Data Analysis — VOIS-AICTE Virtual Internship
> *Data Science · Python · Pandas · Matplotlib · Seaborn · Jul–Aug 2025*

End-to-end exploratory data analysis on the Netflix dataset — from raw CSV to insight-ready visualizations. Built as part of the VOIS-AICTE virtual internship program.

- 🧹 Cleaned and transformed **5,800+ records** · 98% data accuracy
- 📈 Built **15+ visualizations** with Matplotlib & Seaborn (85% clarity rating)
- 🌍 Surfaced insights on top-rated genres, production countries, and content trends
- 🔁 Full pipeline: preprocessing → null handling → categorical encoding → insights

[![GitHub](https://img.shields.io/badge/View_Repo-DIVYANSH1610%2FVOIS__AICTE__OCT2025-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DIVYANSH1610/VOIS_AICTE_OCT2025)

---

### ✈️ Travel Genie — Agentic AI Travel Assistant (n8n + OpenAI)
> *AI Automation · n8n · OpenAI API · Gmail · Google Sheets · Sep–Nov 2025*

Agentic AI workflow that automates personalized travel itinerary generation and user communication. Built during the MIRAI virtual internship.

- 🤖 **95% accurate** query handling via OpenAI API context-aware inference
- 📧 Automated Gmail responses + Google Sheets lead logging
- ⚡ 40% reduction in manual workflow overhead
- 🔗 5+ API nodes orchestrated in production-grade n8n pipeline

> 📁 Repository coming soon — currently being cleaned up for public release.

---

### 🌍 WanderExplorer — Real-Time Travel Destination App
> *Vanilla JS · OpenWeatherMap · Unsplash · Wikipedia REST API*

Dynamic city explorer with live weather, image galleries, Wikipedia summaries, and saved favourites. Built entirely with vanilla JS — no frameworks.

[![GitHub](https://img.shields.io/badge/View_Repo-Divyansh1610%2FWanderexplorer-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Divyansh1610/Wanderexplorer)

---

## 🧠 Tech Stack

<div align="center">

### 🖥️ Frontend
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=radixui&logoColor=white)

### ⚙️ Backend
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Next.js API Routes](https://img.shields.io/badge/Next.js_API_Routes-000000?style=for-the-badge&logo=next.js&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

### 🤖 AI / Generative AI
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logoColor=white)
![Groq AI](https://img.shields.io/badge/Groq_AI-F55036?style=for-the-badge&logoColor=white)
![n8n](https://img.shields.io/badge/n8n_Automation-EA4B71?style=for-the-badge&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![RAG](https://img.shields.io/badge/RAG_Pipelines-00d4aa?style=for-the-badge&logoColor=white)
![Multi-Agent Systems](https://img.shields.io/badge/Multi--Agent_Systems-00d4aa?style=for-the-badge&logoColor=white)

### 🗄️ Databases & Vector Stores
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=postgresql&logoColor=black)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-00d4aa?style=for-the-badge&logoColor=white)
![Prisma ORM](https://img.shields.io/badge/Prisma_ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white)

### 📊 Data Science
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)

### ☁️ Cloud & DevOps
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-web-services&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![IBM Cloud](https://img.shields.io/badge/IBM_Cloud-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

### 📐 System Design
![Scalable Architecture](https://img.shields.io/badge/Scalable_Architecture-0f3460?style=for-the-badge&logoColor=white)
![API Design](https://img.shields.io/badge/API_Design-0f3460?style=for-the-badge&logoColor=white)
![Distributed Systems](https://img.shields.io/badge/Distributed_Systems-0f3460?style=for-the-badge&logoColor=white)
![Caching Strategies](https://img.shields.io/badge/Caching_Strategies-0f3460?style=for-the-badge&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">

<table>
  <tr>
    <td align="center">
      <img src="https://github-stats-extended.vercel.app/api?username=Divyansh1610&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=00d4aa&icon_color=00d4aa&text_color=c9d1d9" height="175"/>
    </td>
    <td align="center">
      <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Divyansh1610&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00d4aa&text_color=c9d1d9&langs_count=8" height="175"/>
    </td>
  </tr>
</table>

<br/>

<img src="https://streak-stats.demolab.com/?user=Divyansh1610&theme=tokyonight&hide_border=true&background=0d1117&stroke=00d4aa&ring=00d4aa&fire=ff6b35&currStreakLabel=00d4aa" />

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Divyansh1610&bg_color=0d1117&color=00d4aa&line=00d4aa&point=ffffff&area=true&hide_border=true" width="95%"/>

</div>

---

## 🧩 LeetCode Progress

<div align="center">

<img src="https://leetcard.jacoblin.cool/Divyansh1610?theme=dark&font=baloo&ext=heatmap" alt="LeetCode Stats"/>

<br/><br/>

| Badge | Achievement |
|-------|-------------|
| 🏆 100 Days Badge 2025 | Solved problems consistently for 100+ days |
| 📅 DCC September 2025 | Completed Daily Coding Challenge streak |
| 🎯 Active 2026 | Solving daily — on track for 200 Days Badge |

</div>

---

## 🏆 Achievements & Certifications

```
🥉  Smart India Hackathon (SIH) 2025       →  3rd Place · Campus Level · 20+ Teams · HEAL Project
🎓  VOIS-AICTE Virtual Internship           →  Netflix Data Analysis · Jul–Aug 2025
🎓  MIRAI Travel Genie Virtual Internship   →  AI Automation · Sep–Nov 2025
🏆  LeetCode 100 Days Badge                 →  2025 · Consistent daily problem solving
📅  LeetCode DCC September 2025             →  Daily Coding Challenge completion badge
💼  Freelance Delivery                      →  fat2fitbyeddeys.com · Live commercial project
```

---

## 🎓 Education

| Degree | Institution | Year |
|--------|-------------|------|
| 🎓 B.Tech — Computer Science & Engineering | Shri Ramswaroop Memorial University | 2023–2027 |
| 🎓 B.Sc — Mathematics, Statistics & CS *(dual degree)* | National P.G. College, Lucknow | 2021–2024 |
| 📚 CBSE Intermediate (12th) | Rani Laxmi Bai Memorial School, Lucknow | 2021 |

> **Dual degree holder** — completed B.Sc while starting B.Tech. Combines statistical modelling and probability theory with applied software engineering. This cross-domain thinking directly informs my data analysis and AI/ML work.

---

## 🌱 Currently Exploring

- 🔗 **RAG Pipelines** — building retrieval-augmented generation systems with LangChain + vector DBs
- 🤖 **Multi-Agent Systems** — LangChain agents, ReAct patterns, tool-use orchestration
- ⚡ **Next.js** — moving beyond React for full-stack SSR/SSG applications
- 🐳 **Docker + CI/CD** — containerization and automated deployment pipelines
- 📐 **System Design** — scalable architecture patterns for production AI systems
- 🧮 **DSA** — daily LeetCode grind, targeting 300+ problems by graduation

---

## 📫 Let's Connect

<div align="center">

| Platform | Link |
|----------|------|
| 📧 Email | [divyanshdwivedi110@gmail.com](mailto:divyanshdwivedi110@gmail.com) |
| 💼 LinkedIn | [linkedin.com/in/divyansh-dwivedi1610](https://www.linkedin.com/in/divyansh-dwivedi1610) |
| 🧩 LeetCode | [leetcode.com/u/Divyansh1610](https://leetcode.com/u/Divyansh1610/) |
| 🌐 Freelance Work | [fat2fitbyeddeys.com](https://fat2fitbyeddeys.com) |
| 🚗 Live Project | [moto-e.vercel.app](https://moto-e.vercel.app) |

<br/>

**Open to:** SDE Internships · AI/GenAI Engineering Roles · Freelance Projects · Open Source Collaboration

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4aa,100:0f3460&height=100&section=footer" width="100%"/>

</div>
