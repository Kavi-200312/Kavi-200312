<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:0D1117,50:16263D,100:1B365D&height=160&section=header&text=Kaviyarasu%20C&fontSize=42&fontColor=F0F6FC&fontAlignY=42&desc=Full%20Stack%20Developer%20(Backend-Heavy)%20%E2%80%A2%20Node.js%20%C2%B7%20TypeScript%20%C2%B7%20MySQL%20%C2%B7%20React&descAlignY=68&descSize=15" alt="Kaviyarasu C — Full Stack Developer (Backend-Heavy)" />

<p>
  <a href="https://linkedin.com/in/kaviyarasu2003">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://kaviyarasu-portfolio.web.app">
    <img src="https://img.shields.io/badge/Portfolio-1B365D?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="mailto:cskkavi2003@gmail.com">
    <img src="https://img.shields.io/badge/cskkavi2003%40gmail.com-161B22?style=flat-square&logo=gmail&logoColor=EA4335" alt="Email" />
  </a>
</p>

<sub>Salem, India · Open to Full Stack &amp; Backend roles in Bengaluru, Chennai, Coimbatore, Salem, and Remote (India)</sub>

</div>

---

### About Me

Full Stack Developer with **1.5+ years** of production experience building enterprise web applications with **Node.js, Express.js, TypeScript, MySQL, and React.js**. My primary focus is backend architecture and database reliability — designing clean service boundaries, tuning MySQL query plans and locking behavior, and shipping maintainable production systems.

Most of my day-to-day engineering work lives in private company repositories; my public GitHub focuses on developer tooling, security-minded backend infrastructure, and full-stack projects.

---

### Featured Projects

#### [Secure MySQL MCP Server](https://github.com/Kavi-200312/mysql-mcp)

**AST-guarded Model Context Protocol server sitting between AI coding agents and MySQL databases.**

Standard MySQL MCP servers execute raw SQL strings directly. `mysql-mcp` adds an AST validation layer, write-approval policies, and isolated connection pools so AI agents can inspect schemas and query databases safely.

```text
AI Agent (MCP / stdio)
  └─▶ node-sql-parser (AST Guard)
        └─▶ Write Approval Policy
              └─▶ Read-Only / Transactional Writer Pools
                    └─▶ Automated SSH Tunnel ──▶ MySQL
```

- **SQL Safety Gate:** Blocks multi-statement injection, destructive DDL, and unguarded `UPDATE` / `DELETE` queries missing `WHERE` clauses.
- **Pool Isolation & Connectivity:** Separate read-only and transactional writer pools via `mysql2`, plus automated SSH tunneling.
- **Observability & Quality:** Zod schema validation, credential-redacting `Pino` audit logs, strict TypeScript 5.8, and `Vitest` test suite.

<p>
  <img src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js%2020+-161B22?style=flat-square&logo=nodedotjs&logoColor=339933" alt="Node.js" />
  <img src="https://img.shields.io/badge/MySQL-161B22?style=flat-square&logo=mysql&logoColor=61AEE3" alt="MySQL" />
  <img src="https://img.shields.io/badge/Zod-161B22?style=flat-square&logo=zod&logoColor=58A6FF" alt="Zod" />
  <img src="https://img.shields.io/badge/Pino-161B22?style=flat-square&logo=nodedotjs&logoColor=68A634" alt="Pino" />
  <img src="https://img.shields.io/badge/Vitest-161B22?style=flat-square&logo=vitest&logoColor=6E9F18" alt="Vitest" />
</p>

[View Repository →](https://github.com/Kavi-200312/mysql-mcp)

<br />

<table>
  <tr>
    <td width="460" valign="top">
      <strong><a href="https://github.com/Kavi-200312/Chat-App">Real-Time Chat Application</a></strong><br />
      <sub>Full-stack messaging with persistent history and live presence.</sub>
      <br /><br />
      • JWT authentication &amp; bcrypt hashing<br />
      • Direct &amp; room messaging via Socket.IO<br />
      • Online presence &amp; read/unread states
      <br /><br />
      <p>
        <img src="https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB" />
        <img src="https://img.shields.io/badge/Express-161B22?style=flat-square&logo=express&logoColor=FFFFFF" alt="Express" />
        <img src="https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs&logoColor=339933" alt="Node.js" />
        <img src="https://img.shields.io/badge/Socket.IO-161B22?style=flat-square&logo=socketdotio&logoColor=FFFFFF" alt="Socket.IO" />
      </p>
      <a href="https://github.com/Kavi-200312/Chat-App">Repository</a> · <a href="https://chatty-app-kavi-1312.onrender.com/">Live Demo</a>
    </td>
    <td width="460" valign="top">
      <strong><a href="https://github.com/Kavi-200312/devops-mern-todo">Containerized MERN &amp; CI/CD</a></strong><br />
      <sub>Multi-container MERN stack with Docker Compose and Actions.</sub>
      <br /><br />
      • 3-service Compose (Mongo, API, UI) + volume<br />
      • Isolated bridge network &amp; env-scoped configs<br />
      • Separate CI (<code>ci.yml</code>) &amp; CD (<code>cd.yml</code>) workflows
      <br /><br />
      <p>
        <img src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
        <img src="https://img.shields.io/badge/Compose-161B22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker Compose" />
        <img src="https://img.shields.io/badge/GitHub%20Actions-161B22?style=flat-square&logo=githubactions&logoColor=58A6FF" alt="GitHub Actions" />
        <img src="https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB" />
        <img src="https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs&logoColor=339933" alt="Node.js" />
      </p>
      <a href="https://github.com/Kavi-200312/devops-mern-todo">Repository</a>
    </td>
  </tr>
</table>

---

### Engineering Focus

<table>
  <tr>
    <td width="460" valign="top">
      <strong>Backend Architecture</strong><br />
      Modular REST APIs in Node.js, Express.js, and TypeScript using controller-service-repository layering, Kysely, and Zod/OpenAPI validation.
    </td>
    <td width="460" valign="top">
      <strong>Database Optimization</strong><br />
      MySQL composite indexing, sargable query rewrites, N+1 elimination, connection-pool sizing, and resolving InnoDB row-locking contention.
    </td>
  </tr>
  <tr>
    <td width="460" valign="top">
      <strong>Asynchronous Job Processing</strong><br />
      Redis and BullMQ background queues, scheduled End-of-Day (EOD) cron workflows, and reliable recurring policy automation.
    </td>
    <td width="460" valign="top">
      <strong>Authentication &amp; Authorization</strong><br />
      Role- and scope-based access control (RBAC), centralized SSO onboarding, JWT, OTP, WebAuthn flows, and structured audit logging.
    </td>
  </tr>
  <tr>
    <td width="460" valign="top">
      <strong>REST API &amp; Observability</strong><br />
      Contract-first request validation, Swagger/OpenAPI documentation, Pino structured request tracing, and clean domain error handling.
    </td>
    <td width="460" valign="top">
      <strong>Full-Stack Application Delivery</strong><br />
      React.js and TypeScript interfaces with Redux Toolkit, TanStack Query, TanStack Table (server-side pagination &amp; filtering), and Tailwind CSS.
    </td>
  </tr>
</table>

---

### Tech Stack

**Languages**  
<img src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
<img src="https://img.shields.io/badge/JavaScript%20(ES6+)-161B22?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
<img src="https://img.shields.io/badge/SQL-161B22?style=flat-square&logo=mysql&logoColor=61AEE3" alt="SQL" />

**Backend**  
<img src="https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs&logoColor=339933" alt="Node.js" />
<img src="https://img.shields.io/badge/Express.js-161B22?style=flat-square&logo=express&logoColor=FFFFFF" alt="Express.js" />
<img src="https://img.shields.io/badge/Kysely-161B22?style=flat-square&logo=typescript&logoColor=3178C6" alt="Kysely" />
<img src="https://img.shields.io/badge/Zod-161B22?style=flat-square&logo=zod&logoColor=58A6FF" alt="Zod" />
<img src="https://img.shields.io/badge/Swagger%20%2F%20OpenAPI-161B22?style=flat-square&logo=swagger&logoColor=85EA2D" alt="Swagger/OpenAPI" />
<img src="https://img.shields.io/badge/Pino-161B22?style=flat-square&logo=nodedotjs&logoColor=68A634" alt="Pino" />

**Databases &amp; Caching**  
<img src="https://img.shields.io/badge/MySQL-161B22?style=flat-square&logo=mysql&logoColor=61AEE3" alt="MySQL" />
<img src="https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB" />
<img src="https://img.shields.io/badge/Redis-161B22?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
<img src="https://img.shields.io/badge/BullMQ-161B22?style=flat-square&logo=redis&logoColor=FF6B6B" alt="BullMQ" />

**Frontend**  
<img src="https://img.shields.io/badge/React.js-161B22?style=flat-square&logo=react&logoColor=61DAFB" alt="React.js" />
<img src="https://img.shields.io/badge/Redux%20Toolkit-161B22?style=flat-square&logo=redux&logoColor=9B72E8" alt="Redux Toolkit" />
<img src="https://img.shields.io/badge/TanStack%20Query-161B22?style=flat-square&logo=reactquery&logoColor=FF4154" alt="TanStack Query" />
<img src="https://img.shields.io/badge/TanStack%20Table-161B22?style=flat-square&logo=react&logoColor=61DAFB" alt="TanStack Table" />
<img src="https://img.shields.io/badge/Tailwind%20CSS-161B22?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />

**DevOps &amp; Infrastructure**  
<img src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
<img src="https://img.shields.io/badge/Nginx-161B22?style=flat-square&logo=nginx&logoColor=00B140" alt="Nginx" />
<img src="https://img.shields.io/badge/PM2-161B22?style=flat-square&logo=pm2&logoColor=A78BFA" alt="PM2" />
<img src="https://img.shields.io/badge/Linux-161B22?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux" />
<img src="https://img.shields.io/badge/GitHub%20Actions-161B22?style=flat-square&logo=githubactions&logoColor=58A6FF" alt="GitHub Actions" />

**Tools &amp; Auth**  
<img src="https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git&logoColor=F05032" alt="Git" />
<img src="https://img.shields.io/badge/JWT-161B22?style=flat-square&logo=jsonwebtokens&logoColor=FFFFFF" alt="JWT" />
<img src="https://img.shields.io/badge/RBAC%20%2F%20SSO%20%2F%20OTP%20%2F%20WebAuthn-161B22?style=flat-square&logo=auth0&logoColor=58A6FF" alt="Auth" />

---

### Connect

<table>
  <tr>
    <td width="307" align="center" valign="top">
      <strong>LinkedIn</strong><br />
      <sub>Experience, updates &amp; DMs</sub><br /><br />
      <a href="https://linkedin.com/in/kaviyarasu2003"><strong>/in/kaviyarasu2003 →</strong></a>
    </td>
    <td width="307" align="center" valign="top">
      <strong>Portfolio</strong><br />
      <sub>Projects &amp; background</sub><br /><br />
      <a href="https://kaviyarasu-portfolio.web.app"><strong>kaviyarasu-portfolio.web.app →</strong></a>
    </td>
    <td width="307" align="center" valign="top">
      <strong>Email</strong><br />
      <sub>Roles &amp; engineering inquiries</sub><br /><br />
      <a href="mailto:cskkavi2003@gmail.com"><strong>cskkavi2003@gmail.com →</strong></a>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Open to Full Stack &amp; Backend-Heavy roles · Bengaluru · Chennai · Coimbatore · Salem · Remote (India)</sub>
</p>
