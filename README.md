<div align="center">
  <a href="https://www.unlimited-knowledge.org">
    <img src="./assets/hero.svg" alt="Kerolos Nady Farag - Full-Stack Software Engineer & Technical Lead" width="100%" />
  </a>

  <br />
  <br />

  <!-- Primary Action & Profile Links -->
  <a href="https://www.unlimited-knowledge.org">
    <img src="https://img.shields.io/badge/Unlimited_Knowledge-Founder_%26_CEO-6366F1?style=for-the-badge&logo=vercel&logoColor=white" alt="Unlimited Knowledge" />
  </a>
  <a href="https://www.linkedin.com/in/kerolos-farag-3a8378311">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:kerolosnady444@gmail.com">
    <img src="https://img.shields.io/badge/Email-kerolosnady444%40gmail.com-EC4899?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://medianesta.sa/profile/kerolos_farag">
    <img src="https://img.shields.io/badge/Medianesta-Freelance-06B6D4?style=for-the-badge&logo=rocket&logoColor=white" alt="Medianesta" />
  </a>
  <a href="https://khamsat.com/user/kerolos_farag">
    <img src="https://img.shields.io/badge/Khamsat-Services-10B981?style=for-the-badge&logo=fiverr&logoColor=white" alt="Khamsat" />
  </a>
  <a href="https://mostaql.com/u/Kerolos_Farag1">
    <img src="https://img.shields.io/badge/Mostaql-Portfolio-8B5CF6?style=for-the-badge&logo=briefcase&logoColor=white" alt="Mostaql" />
  </a>
</div>

<br />

<!-- Engineering Telemetry Bento Cards -->
<div align="center">
  <img src="./assets/metrics.svg" alt="Engineering Telemetry: Zero-Knowledge Security, LLM Pipelines, 145+ Tests, EN/AR Systems" width="100%" />
</div>

<br />

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

## 🚀 Founder Spotlight: [Unlimited Knowledge](https://www.unlimited-knowledge.org)

> **Founder, CEO & Technical Lead** (`Jul 2026 – Present`) — A bilingual (`EN/AR`) Learning Management System & Academic Platform serving Ahram Canadian University (ACU) engineering students, built on **Django, PostgreSQL, Dockerized Ubuntu VPS, WebAuthn/Passkeys, and Generative AI**.

Instead of building a static LMS, I engineered **four production-grade subsystems** to solve real institutional bottlenecks:

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Smart Academic Q&amp;A Router</h3>
      <p><b>Problem:</b> Faculty inbox overload &amp; conflicting lecture announcements.</p>
      <p><b>Solution:</b> Multi-stage deduplication + threshold-triggered AI synthesis pipeline that consolidates student inquiries into one formal brief emailed to professors with <b>single-use signed response links</b>, caching verified answers as an instant FAQ.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Zero-Knowledge Petition System</h3>
      <p><b>Problem:</b> Student fear of academic retaliation &amp; rumor-spreading.</p>
      <p><b>Solution:</b> Privacy-preserving portal (<code>@acu.edu.eg</code> OTP + dynamic faculty isolation) using <b>one-way SHA-256 nullifier hashes</b>, IP/UA-scrubbing middleware, blind voting with semester quotas, and <b>QR-verifiable bilingual (AR/EN) PDF reports</b>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>💬 Two-Tier Peer Q&amp;A Forum</h3>
      <p><b>Problem:</b> Unstructured peer help &amp; low organic discoverability.</p>
      <p><b>Solution:</b> Bilingual forum separating Public SEO hubs from <code>@acu.edu.eg</code>-verified spaces, with obfuscation-resistant EN/AR profanity &amp; karma-gated link moderation, <b>PostgreSQL GIN full-text search</b>, +25 Karma accepted answers, 3-report auto-quarantine, and 1-click WhatsApp sharing.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Community Suggested Videos</h3>
      <p><b>Problem:</b> Scattered, unvetted external tutorial links.</p>
      <p><b>Solution:</b> Crowdsourced YouTube recommendation engine inside course pages with strict embed/URL sanitization, usefulness &amp; endorsement ranking, 3-report auto-quarantine, a banned-video registry, and founder-pick curation.</p>
    </td>
  </tr>
</table>

### ⚡ System Architecture Blueprint: AI Q&A Synthesis Pipeline

```mermaid
flowchart LR
    A["Student Inquiry"] --> B["Multi-Stage Deduplication"]
    B --> C{"Threshold Reached?"}
    C -- "No" --> D["Cluster & Queue"]
    C -- "Yes" --> E["LLM Synthesis Pipeline<br/>(Gemini / OpenAI)"]
    E --> F["Formal Faculty Brief<br/>(Brevo SMTP)"]
    F --> G["Single-Use Signed<br/>Response Link"]
    G --> H["Verified Instant FAQ<br/>(PostgreSQL Cache)"]

    classDef primary fill:#1E1B4B,stroke:#6366F1,stroke-width:2px,color:#E0E7FF
    classDef accent fill:#083344,stroke:#06B6D4,stroke-width:2px,color:#CFFAFE
    classDef success fill:#064E3B,stroke:#10B981,stroke-width:2px,color:#D1FAE5
    class A,B,D primary
    class C,E,F accent
    class G,H success
```

<details>
<summary>🔐 <b>Expand Blueprint: Zero-Knowledge Anonymous Grievance &amp; Petition Flow</b></summary>

```mermaid
flowchart TD
    U["Student (@acu.edu.eg)"] --> OTP["Brevo SMTP OTP +<br/>Dynamic Faculty Isolation"]
    OTP --> SCRUB["IP & User-Agent<br/>Scrubbing Middleware"]
    SCRUB --> HASH["One-Way SHA-256<br/>Nullifier Hash"]
    HASH --> VOTE["Blind Voting Engine<br/>(Semester Quotas)"]
    VOTE --> PDF["ReportLab Bilingual (AR/EN)<br/>Statistical PDF + QR Verification"]

    classDef sec fill:#1E1B4B,stroke:#8B5CF6,stroke-width:2px,color:#EDE9FE
    classDef mid fill:#0F172A,stroke:#06B6D4,stroke-width:2px,color:#CFFAFE
    classDef out fill:#064E3B,stroke:#10B981,stroke-width:2px,color:#D1FAE5
    class U,OTP sec
    class SCRUB,HASH,VOTE mid
    class PDF out
```

</details>

<br />

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

## 💼 Engineering Experience & Featured Systems

| Role / Project | Stack | Key Engineering Impact |
| :--- | :--- | :--- |
| **Full-Stack Software Engineer** — *Arkanzax* (`Nov 2025 – Apr 2026`) | `Laravel 12` `PHP` `Django` `MySQL` `GSAP` | Engineered the company's bilingual (AR/EN) platform & custom CMS; integrated external CRMs via RESTful APIs for real-time lead sync; built a Django/MySQL ERP & responsive GSAP web apps (including *FitZone*). |
| **Enterprise ERP System** | `Django` `Python` `MySQL` `Bootstrap` | Arabic-first ERP for inventory management, workflow analytics, and automated e-commerce operations with optimized SQL queries & strict RBAC. |
| **Project-To-Project (P2P) Launcher & Dictionary** | `C# (.NET 10)` `SQL Server LocalDB` `WinForms` | Desktop hub application and sign language dictionary built with strict OOP principles and clean desktop UI architecture. |
| **Smart Project & Task Management System** | `Systems Analysis` `ERD` `DFD` `PERT/Gantt` | Formalized architectural specifications, context-level DFDs, normalized ERDs, logical decision tables, and PERT/Gantt schedules. |
| **Desktop & Spreadsheet Automation** | `C#` `WinForms` `ClosedXML` | Custom productivity utilities including `ExcelDuplicateRemover` and `EasyAttend` for automated attendance & data deduplication. |

<br />

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

## 🛠️ Tech Stack Matrix

<div align="center">

**Backend & APIs**
<br />
<img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Laravel_12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel" />
<img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
<img src="https://img.shields.io/badge/.NET_10_(C%23)-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET" />
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/DRF_REST_APIs-A30000?style=for-the-badge&logo=fastapi&logoColor=white" alt="DRF" />

<br />

**Frontend & Motion**
<br />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
<img src="https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/GSAP_Animations-88CE02?style=for-the-badge&logo=greensock&logoColor=black" alt="GSAP" />
<img src="https://img.shields.io/badge/RTL%2FLTR_i18n-6366F1?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Bilingual i18n" />

<br />

**Databases, Security & DevOps**
<br />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Linux_(Bash%2FKali)-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/WebAuthn_%2F_Passkeys-10B981?style=for-the-badge&logo=passkeys&logoColor=white" alt="WebAuthn" />
<img src="https://img.shields.io/badge/Zero--Knowledge_SHA--256-8B5CF6?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="Zero-Knowledge" />

<br />

**AI & Emerging Tech**
<br />
<img src="https://img.shields.io/badge/Google_Gemini_API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
<img src="https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
<img src="https://img.shields.io/badge/AI_Agent_Workflows-06B6D4?style=for-the-badge&logo=probot&logoColor=white" alt="AI Agents" />

</div>

<br />

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

## 🎓 Education & Certifications

- **Ahram Canadian University (ACU)** — *Bachelor of Science in Computer Science*
  - Core Coursework: Data Structures, Algorithms (`200+` solved problems), OOP, DBMS, Operating Systems, Systems Analysis & Design, Data Communication.
- **Full-Stack Engineering & Backend Specialization** — *ALX Africa*
- **Web Development Bootcamp** — *Sprints.ai x Microsoft*
- **Software Testing Certification** — *Sprints.ai*
- **Linux Essentials** — *Cisco Networking Academy*
- **Prompt Craft & AI Interaction Track** — *IBM Skills Build*

<br />

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

## 🐍 Live Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kerolosnady1/Kerolosnady1/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Kerolosnady1/Kerolosnady1/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/Kerolosnady1/Kerolosnady1/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">
  <img src="./assets/footer.svg" alt="Turning Institutional Bottlenecks into Scalable, Security-First Software" width="100%" />
</div>
