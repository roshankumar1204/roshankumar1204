<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=6C63FF&center=true&vCenter=true&width=700&lines=Hi%2C+I'm+Roshan+Kumar+%F0%9F%91%8B;GenAI+%26+Full-Stack+Engineer;LLMs+%E2%80%A2+RAG+%E2%80%A2+Tool+Calling;Shipping+real+products+to+real+users" alt="Typing SVG" />

<p>
  <a href="https://linksoni.in/"><img src="https://img.shields.io/badge/Soni-linksoni.in-6C63FF?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://rizhu.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-rizhu.netlify.app-111827?style=for-the-badge&logo=netlify&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/roshan-kumar1204/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:roshanhere03@gmail.com"><img src="https://img.shields.io/badge/Email-roshanhere03-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<img src="https://komarev.com/ghpvc/?username=roshankumar1204&label=Profile%20views&color=6C63FF&style=flat-square" alt="profile views" />

</div>

---

### ⚡ About me

```yaml
name:      Roshan Kumar
location:  New Delhi, India  (open to relocate)
focus:     [Generative AI, LLM systems, Full-stack, Mobile]
shipped:   3 Android apps · 2 live GenAI products · ERP used daily by 150+ employees
education: MCA 2026 · Presidency University, Bengaluru
currently: building Soni — AI products for Indian businesses
learning:  [Kafka, LangGraph, PyTorch]
```

---

### 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,cpp,react,nextjs,tailwind,nodejs,express,fastapi,flask&perline=11" />
  <br/>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,firebase,redis,mongodb,tensorflow,sklearn,opencv,docker,gcp,githubactions,vercel,git,linux&perline=14" />
</p>

<div align="center">

| | |
|---|---|
| 🤖 **GenAI** | LLMs · RAG · Embeddings · Tool calling (MCP) · Structured outputs · Vision LLMs · LangChain · Gemini |
| 🧠 **ML / Vision** | TensorFlow / Keras · scikit-learn · OpenCV · MediaPipe · BiLSTM |
| 📱 **Mobile** | React Native (New Architecture) · Expo · Zustand · BLE native modules |
| ☁️ **Infra** | Docker · Cloud Run · Cloud Scheduler · Cloud Tasks · GitHub Actions · pytest |

</div>

---

### 🚀 Live products

<table>
<tr>
<td width="50%" valign="top">

#### 🧾 [Soni Vault](https://vault.linksoni.in)
**AI bill management for businesses & CAs**

A vision LLM reads GST bills into validated JSON (GSTIN format, taxable + tax = total). Low-confidence fields go to a review queue, bills are filed to Google Drive, and approved ones go to TallyPrime in one click.

`Vision LLM` `Next.js` `Expo` `Google Drive API`

![Live](https://img.shields.io/badge/status-live-22C55E?style=flat-square)

</td>
<td width="50%" valign="top">

#### 🤝 [Joining Desk](https://linksoni.in/joining-desk/)
**AI follow-up engine for recruitment agencies**

Plans daily candidate check-ins, drafts WhatsApp messages and flags drop-off risk. Runs on the Soni LLM engine: MCP-style tool calling, RAG memory, scheduled jobs and **183 pytest tests**.

`Flask` `LangChain` `RAG` `PostgreSQL` `Cloud Run`

![Live](https://img.shields.io/badge/status-live-22C55E?style=flat-square)

</td>
</tr>
</table>

---

### 💼 Experience

| Role | Company | When | Highlights |
|---|---|---|---|
| **Contract Software Developer** | [Shubham Engineering](https://shubhameng.in/) | Jul – Dec 2026 | ERP (web + [Android app](https://play.google.com/store/apps/details?id=in.shubhameng.portal)) for 150+ employees · PostgreSQL + Row-Level Security · GST reconciliation recovered **₹74,071** |
| **App Dev Contributor (Architecture & Backend)** | Vyanx | Jun – Sep 2026 | React Native app for a BLE wearable, [live on Google Play](https://play.google.com/store/apps/details?id=com.vyanx) · native SDK module · backoff reconnect · 🏅 Certificate of Recognition |
| **Associate Software Engineer Intern** | Mphasis | Mar – May 2026 | Python forecasting pipelines with Random Forest & Linear Regression · hours → minutes |

---

### 🧪 Featured projects

<details open>
<summary><b>📊 AI Spend Observability</b> · <a href="https://ai-usage-ledger.vercel.app/">Live</a></summary>

> One trustworthy number for AI cost, usage and identity across ChatGPT, Copilot and Cursor.

- **Canonical schema**: every vendor maps into one `AIUsageEvent`; a new vendor is one parser file
- **Deterministic dedup**: hashed `dedup_key`, so a re-delivered event is never double-counted
- **Late-cost backfill**: billing lag patches the existing row instead of creating a duplicate
- **Drift detection**: a silent vendor field rename raises `DRIFT_DETECTED` instead of writing zeros
- **Proof-based identity**: accounts are linked only on recorded proof, never a fuzzy guess
- **Snapshot regression tests**: fixing one parser can't silently break another

`FastAPI` `PostgreSQL` `React` `TypeScript` `TanStack Query` `Recharts`
</details>

<details>
<summary><b>🤟 ISL Translator</b>: Indian Sign Language → Hindi · <a href="https://github.com/roshankumar1204/ISL">Repo</a></summary>

```
Video → MediaPipe Holistic (30 × 258) → BiLSTM 256/128 → ISL word → Gemini → Hindi text + speech
```
- Stacked bidirectional LSTM in TensorFlow / Keras, Adam, sparse categorical cross-entropy
- Handles variable FPS and video length; Gradio UI for webcam or upload

`TensorFlow` `MediaPipe` `OpenCV` `Gemini` `Gradio`
</details>

<details>
<summary><b>🌐 Cloner</b>: any website → clean HTML / React + Tailwind · <a href="https://cloner-256999128320.asia-south1.run.app/">Live</a></summary>

- Shared headless browser with per-job contexts, a concurrency cap and auto-restart
- Live progress over Server-Sent Events; pixelmatch visual diff to check the clone
- A 10-page site in under 2 minutes on Google Cloud Run

`Node.js` `Express` `Puppeteer` `Gemini` `Docker` `Cloud Run`
</details>

<details>
<summary><b>🎬 Timeline Editor</b>: agentic AI video editor · <a href="https://github.com/roshankumar1204/timiline_video-editor/">Repo</a></summary>

- LLM agent finds transcript context with embeddings search (RAG) and issues structured tool calls
- Lamport-timestamped op-log keeps edits idempotent under concurrency; pytest checks determinism

`React` `FastAPI` `LangChain` `RAG`
</details>

<details>
<summary><b>🔀 Workflow Automation Platform</b> · <a href="https://vectorshift-tau.vercel.app/">Live</a></summary>

- Drag-and-drop pipeline canvas built with React Flow
- FastAPI backend validates DAGs with DFS cycle detection (3-state tracking); returns node/edge counts and DAG status on every save

`React` `React Flow` `FastAPI` `Tailwind CSS`
</details>

---

### 📈 GitHub stats

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=roshankumar1204&show_icons=true&hide_border=true&theme=tokyonight&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=roshankumar1204&layout=compact&hide_border=true&theme=tokyonight" />
  <br/>
  <img src="https://streak-stats.demolab.com?user=roshankumar1204&hide_border=true&theme=tokyonight" />
</div>

---

<div align="center">

**🎓 MCA** · Presidency University, Bengaluru · 2026 · CGPA 8.6 &nbsp;|&nbsp; **BCA** · Amity University, Ranchi · 2024 · CGPA 7.65
<br/>
**📜** AWS SimuLearn: Cloud Practitioner · Java (HackerRank)

<br/>

💬 *Open to GenAI, AI Engineer and Full-Stack roles. Let's build something real.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=6C63FF&height=90&section=footer" />

</div>
