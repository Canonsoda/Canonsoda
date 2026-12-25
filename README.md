<h1 align="center">Hey, I'm Aryan</h1>

<p align="center">
  <b>ECE undergrad at BIT Mesra</b> • Full-stack &amp; backend developer • Open-source contributor at <b>Open Food Facts</b>
</p>

<p align="center">
  <a href="https://github.com/openfoodfacts/smooth-app/pulls?q=is%3Apr+author%3ACanonsoda+is%3Amerged"><img src="https://img.shields.io/badge/Open_Food_Facts-20_PRs_merged-FF8714?style=for-the-badge&logo=github&logoColor=white" alt="20 PRs merged at Open Food Facts"/></a>
  <img src="https://img.shields.io/badge/Codeforces-Pupil-77FF77?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces Pupil"/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/akd11"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:aryankumardwivedi11@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### 🧑‍💻 About me

- 🎓 B.Tech in Electronics &amp; Communication Engineering at BIT Mesra (2023 – 2027)
- 🍊 Contributing to the **[Open Food Facts mobile app](https://github.com/openfoodfacts/smooth-app)** (Flutter / Dart)
- ⚙️ I build full-stack and backend software in **TypeScript, Python, Go and JavaScript**
- 🤖 Working with LLM APIs (Claude, Gemini) for agents and document parsing
- 📈 Codeforces **Pupil** · 700+ DSA problems solved

---

### 🍊 Open Source: Open Food Facts

I contribute to the official **[Open Food Facts mobile app](https://github.com/openfoodfacts/smooth-app)** (Flutter / Dart): scan a food product to see its Nutri-Score, NOVA group and Green-Score ([all my PRs](https://github.com/openfoodfacts/smooth-app/pulls?q=author%3ACanonsoda)).

> **20 PRs merged** · features with unit tests · bugs found by reading the code · dark mode &amp; design consistency · a fix in the [openfoodfacts-dart](https://github.com/openfoodfacts/openfoodfacts-dart) library

<details open>
<summary><b>✨ Features</b></summary>

- [#8131](https://github.com/openfoodfacts/smooth-app/pull/8131): report a wrong product property to Nutri-Patrol, the first Nutri-Patrol integration in the app ([#7124](https://github.com/openfoodfacts/smooth-app/issues/7124))
- [#8146](https://github.com/openfoodfacts/smooth-app/pull/8146): nudge to set your preferences on the "For me" tab of cosmetics, pet food and other products ([#8144](https://github.com/openfoodfacts/smooth-app/issues/8144), opened and merged the same day)
- [#8130](https://github.com/openfoodfacts/smooth-app/pull/8130): the NOVA / Green-Score / Nutri-Score links of the knowledge panels open the in-app guides ([#6942](https://github.com/openfoodfacts/smooth-app/issues/6942))
- [#8125](https://github.com/openfoodfacts/smooth-app/pull/8125): personal choices in the "For me" tab for cosmetics, pet food and other products ([#7745](https://github.com/openfoodfacts/smooth-app/issues/7745))
- [#8107](https://github.com/openfoodfacts/smooth-app/pull/8107) · [#8111](https://github.com/openfoodfacts/smooth-app/pull/8111) · [#8113](https://github.com/openfoodfacts/smooth-app/pull/8113) · [#8088](https://github.com/openfoodfacts/smooth-app/pull/8088) · [#8115](https://github.com/openfoodfacts/smooth-app/pull/8115): dialog → bottom sheet migration ([#5868](https://github.com/openfoodfacts/smooth-app/issues/5868)): pending contributions, food preferences reset, list management, leaving product addition

</details>

<details open>
<summary><b>🐛 Bugs I found in the code</b></summary>

- [#8133](https://github.com/openfoodfacts/smooth-app/pull/8133): price amounts accepted "Infinity", "NaN" or "1e3"
- [#8139](https://github.com/openfoodfacts/smooth-app/pull/8139): controllers and focus nodes never disposed on 12 screens (memory leaks)
- [#8143](https://github.com/openfoodfacts/smooth-app/pull/8143): `setState` after `dispose` on closed screens, and a `LateInitializationError` in the Rive animation
- [#8134](https://github.com/openfoodfacts/smooth-app/pull/8134): the portion calculator added its listener again instead of removing it

</details>

<details>
<summary><b>🎨 Design &amp; dark mode</b></summary>

- [#8091](https://github.com/openfoodfacts/smooth-app/pull/8091) · [#8099](https://github.com/openfoodfacts/smooth-app/pull/8099): knowledge panel icons visible again on colored circles and in dark mode
- [#8106](https://github.com/openfoodfacts/smooth-app/pull/8106): legible "packaging is complete" toggle in dark mode
- [#8081](https://github.com/openfoodfacts/smooth-app/pull/8081): dark mode version of the Food Preferences illustration
- [#8087](https://github.com/openfoodfacts/smooth-app/pull/8087): Nova score layout aligned with the other badges on product addition
- [#8084](https://github.com/openfoodfacts/smooth-app/pull/8084): the "For me" score message is no longer cut off

</details>

<details>
<summary><b>🔍 In review &amp; other contributions</b></summary>

- Translatable texts and nutrient names on the side by side comparison ([#8161](https://github.com/openfoodfacts/smooth-app/pull/8161), merged), settings search analytics ([#8135](https://github.com/openfoodfacts/smooth-app/pull/8135))
- More bottom sheets for [#5868](https://github.com/openfoodfacts/smooth-app/issues/5868), a minimizable "uploading your edits" banner, readable sign-up errors
- [openfoodfacts-dart#1330](https://github.com/openfoodfacts/openfoodfacts-dart/pull/1330): Search-a-licious taxonomy names, to fix the brands autocomplete
- Reported `pull_request_target` workflows failing under GitHub's new defaults ([#8086](https://github.com/openfoodfacts/smooth-app/issues/8086))

</details>

---

### 💼 Experience

**Software Development Engineer Intern · HimAI Labs** (Mar 2026 – Apr 2026)
Python, FastAPI, SQLAlchemy, LLM APIs
- Data layer of a pharmacy ERP with SQLAlchemy (SQLite, PostgreSQL support)
- JWT authentication on the OAuth2 password flow, role-based access
- AI invoice parsing: pdfplumber + Tesseract OCR, then Claude / Gemini to structured JSON that auto-fills purchase entries

---

### 🚀 Featured Projects

| Project | Description | Stack |
|--------|-------------|-------|
| [🧠 Vyuha AI](https://github.com/Canonsoda/vyuha-ai) | AI agent orchestrator: a planner splits a goal into a task graph, agents run in parallel, a validator requests revisions, live progress on a React Flow graph | Next.js, TypeScript, Go, gRPC, Kafka, Redis |
| [🔍 JobSniff](https://github.com/Canonsoda/Job-Sniff) ([live](https://job-sniff.onrender.com/)) | AI recruitment platform with typo-tolerant, skill-based candidate search and AI resume summaries | React, Node.js, MongoDB, Elasticsearch, Gemini |
| [💸 BrokeBuddy](https://github.com/Canonsoda/BrokeBuddy) ([live](https://brokebuddy.onrender.com/)) | Peer-to-peer lending app with lender/borrower dashboards, JWT + Google OAuth and automated repayment reminders | React, Node.js, Express, MongoDB |

---

### 🛠️ Tech Stack

**Languages**
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)

**Backend**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat&logo=grpc&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)

**Frontend &amp; Mobile**
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

**AI &amp; Tools**
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-4285F4?style=flat&logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

### 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Canonsoda&show_icons=true&theme=tokyonight&hide_border=true" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Canonsoda&layout=compact&theme=tokyonight&hide_border=true" height="165" />
</p>

---

### 🏆 Achievements

- 🟩 **Codeforces Pupil** (1300+) · global rank 2550 in Educational Codeforces Round 1034 (Div. 3)
- 🧩 700+ DSA problems solved, including 98 Hard on LeetCode · LeetCode contest rating 1550
- 📅 LeetCode 365 Days badge (2026)
- ✅ HackerRank certified: Software Engineer and Software Engineer Intern

---

<p align="center">
  <sub>Open to internship opportunities • Feel free to reach out!</sub>
</p>
