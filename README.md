```text
   ╭────────────────────╮    shyamsundheraaj@github
   │   ╭────────────╮   │    ─────────────────────────────
   │   │  >_  { }   │   │    role      Intern @ Core Integra
   │   │            │   │    degree    B.Tech CSE (AI), Parul University
   │   │  py · sql  │   │    base      Surat, India
   │   ╰────────────╯   │    focus     Python APIs · Databases · Applied AI
   ╰────────────────────╯    status    Open to connect & collaborate
```

> I build AI backends where the rules live in code and databases, not wishful prompts.

[Portfolio](https://shyamsundheraaj.vercel.app/) · [LinkedIn](https://linkedin.com/in/shyamsundheraaj-s) · [LeetCode](https://leetcode.com/u/algoShyam) · [Shyamsundheraaj05@gmail.com](mailto:Shyamsundheraaj05@gmail.com)

---

### Selected builds

#### **Resumate.ai** &nbsp;`Solo` · `Deployment ready`
Evidence-grounded resume review that ties every suggestion to your exact bullet lines instead of inventing metrics. Deterministic Python rules lock down ATS (est.) and keyword matching; a structured LLM grades only impact and streams replies over SSE.

```text
PDF/DOCX ──► magic-byte + PyMuPDF ──► Python rules ──► Redis (24h/7d) ──► LangGraph SSE
```
[Source](https://github.com/Shyamsundheraaj5/MateAi)

<br />

#### **claims-ai** &nbsp;`Solo` · `Live · Render + Neon`
Employee expense reimbursement and approval workflow built to survive race conditions and bad data. Receipt scans pre-fill a form without saving; humans decide under optimistic version locks (`409 Conflict`), and a PostgreSQL trigger prevents editing past decisions.

```text
Receipt ──► Vision LLM prefill ──► Policy rules ──► 409 version lock ──► Immutable audit log
```
`28` REST endpoints · `5` PostgreSQL tables · `21` Alembic migrations · `39` CI tests on real PostgreSQL  
[Live app](https://claims-ai.onrender.com/) · [API docs](https://claims-ai.onrender.com/docs) · [Source](https://github.com/Shyamsundheraaj5/claims-ai)

<br />

#### **ChargeIQ** &nbsp;`Team project` · `Live · Vercel + Render`
Three-service EV charging platform mapping `5,000+` stations across India with charger-type prediction, OSRM route planning, and a `40+` language assistant. My focus was the FastAPI station discovery and routing backend on Render.

```text
Next.js + Leaflet (Vercel) ──┬──► FastAPI + Places + OSRM (Render)   ← my focus
                             └──► Flask + Multilingual LLM via Groq (Render)
```
[Live app](https://ev-station-finder-eight.vercel.app/) · [Source](https://github.com/Shyamsundheraaj5/chargeiq)

---

### Stack

```text
stack/
├── backend   Python · FastAPI · Pydantic · SQLAlchemy · Alembic · SSE · Argon2/OAuth/JWT · Flask · Java
├── ai        LangGraph · LangChain · LLM APIs · pgvector · Tavily · LangSmith (PII-masked)
├── data      PostgreSQL · Redis · Neon · SQL · MySQL · SQLite
├── web       React · Next.js · TypeScript · JavaScript · Tailwind CSS · Leaflet · OSRM · Framer Motion · Vite
└── infra     Docker · GitHub Actions · pytest · Render · Vercel · Git · Linux
```

---

### Highlights

```text
experience    Intern @ Core Integra Global Services Pvt. Ltd. (Jan 2027 – Present)
education     B.Tech CSE (AI), Parul University (2023 – 2027 · CGPA 7.63)
hackathons    Smart India Hackathon (University Selected) · HackVerse, Vadodara
certificates  NPTEL IoT (Silver · 77/100) · AWS Educate GenAI (Verified)
```

---

<sub>Deterministic rules first. Strict schemas always. Real database tests before shipping.</sub>
