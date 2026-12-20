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

<table>
  <tr>
    <td colspan="2">
      <h4><a href="https://github.com/Kavi-200312/mysql-mcp">Secure MySQL MCP Server (mysql-mcp)</a> &nbsp;·&nbsp; <sub>Flagship Project</sub></h4>
      <p><strong>AST-guarded Model Context Protocol server sitting between AI coding agents and MySQL databases.</strong></p>
      <p>Standard MySQL MCP servers execute raw SQL strings directly. <code>mysql-mcp</code> adds an AST validation layer, write-approval policies, and isolated connection pools so AI agents can inspect schemas and query databases safely.</p>
<pre><code>AI Agent (MCP / stdio) ──▶ node-sql-parser (AST Guard) ──▶ Approval Policy ──▶ Read-Only / Writer Pools ──▶ SSH Tunnel ──▶ MySQL</code></pre>
      <ul>
        <li><strong>SQL Safety Gate:</strong> Blocks multi-statement injection, destructive DDL, and unguarded <code>UPDATE</code> / <code>DELETE</code> queries missing <code>WHERE</code> clauses.</li>
        <li><strong>Pool Isolation &amp; Connectivity:</strong> Separate read-only and transactional writer pools via <code>mysql2</code>, plus automated SSH tunneling.</li>
        <li><strong>Observability &amp; Quality:</strong> Zod schema validation, credential-redacting <code>Pino</code> audit logs, strict TypeScript 5.8, and <code>Vitest</code> test suite.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Node.js%2020+-161B22?style=flat-square&logo=nodedotjs&logoColor=339933" alt="Node.js" />
        <img src="https://img.shields.io/badge/MySQL-161B22?style=flat-square&logo=mysql&logoColor=4479A1" alt="MySQL" />
        <img src="https://img.shields.io/badge/Zod-161B22?style=flat-square&logo=zod&logoColor=3E67B1" alt="Zod" />
        <img src="https://img.shields.io/badge/Pino-161B22?style=flat-square&logo=nodedotjs&logoColor=687634" alt="Pino" />
        <img src="https://img.shields.io/badge/Vitest-161B22?style=flat-square&logo=vitest&logoColor=6E9F18" alt="Vitest" />
        &nbsp;→&nbsp; <a href="https://github.com/Kavi-200312/mysql-mcp"><strong>Repository</strong></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Kavi-200312/Chat-App">Real-Time Chat Application</a></h4>
      <p>Full-stack real-time messaging platform with persistent chat history and live user presence.</p>
      <ul>
        <li>JWT-based authentication and bcrypt password hashing</li>
        <li>Direct &amp; room messaging over WebSockets (Socket.IO)</li>
        <li>Online user presence and read/unread indicators</li>
      </ul>
      <p>
        <code>MongoDB</code> <code>Express.js</code> <code>React.js</code> <code>Node.js</code> <code>Socket.IO</code>
      </p>
      <p>
        <a href="https://github.com/Kavi-200312/Chat-App"><strong>Repository</strong></a> &nbsp;·&nbsp;
        <a href="https://chatty-app-kavi-1312.onrender.com/"><strong>Live Demo</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Kavi-200312/devops-mern-todo">Containerized MERN Stack &amp; CI/CD</a></h4>
      <p>Multi-container full-stack application packaged with Docker Compose and automated GitHub Actions workflows.</p>
      <ul>
        <li>3-service <code>docker-compose.yml</code> (<code>mongo</code>, <code>backend</code>, <code>frontend</code>) on a bridge network with persistent volume</li>
        <li>Separate <code>ci.yml</code> and <code>cd.yml</code> GitHub Actions pipelines</li>
        <li>Environment-scoped production configuration</li>
      </ul>
      <p>
        <code>Docker</code> <code>Docker Compose</code> <code>GitHub Actions</code> <code>MERN</code>
      </p>
      <p>
        <a href="https://github.com/Kavi-200312/devops-mern-todo"><strong>Repository</strong></a>
      </p>
    </td>
  </tr>
</table>

---

### Engineering Focus

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Backend Architecture</strong><br />
      Modular REST APIs in Node.js, Express.js, and TypeScript using controller-service-repository layering, Kysely, and Zod/OpenAPI validation.
    </td>
    <td width="50%" valign="top">
      <strong>Database Optimization</strong><br />
      MySQL composite indexing, sargable query rewrites, N+1 elimination, connection-pool sizing, and resolving InnoDB row-locking contention.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Asynchronous Job Processing</strong><br />
      Redis and BullMQ background queues, scheduled End-of-Day (EOD) cron workflows, and reliable recurring policy automation.
    </td>
    <td width="50%" valign="top">
      <strong>Authentication &amp; Authorization</strong><br />
      Role- and scope-based access control (RBAC), centralized SSO onboarding, JWT, OTP, WebAuthn flows, and structured audit logging.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>REST API &amp; Observability</strong><br />
      Contract-first request validation, Swagger/OpenAPI documentation, Pino structured request tracing, and clean domain error handling.
    </td>
    <td width="50%" valign="top">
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
<img src="https://img.shields.io/badge/SQL-161B22?style=flat-square&logo=mysql&logoColor=4479A1" alt="SQL" />

**Backend**  
<img src="https://img.shields.io/badge/Node.js-161B22?style=flat-square&logo=nodedotjs&logoColor=339933" alt="Node.js" />
<img src="https://img.shields.io/badge/Express.js-161B22?style=flat-square&logo=express&logoColor=FFFFFF" alt="Express.js" />
<img src="https://img.shields.io/badge/Kysely-161B22?style=flat-square&logo=typescript&logoColor=3178C6" alt="Kysely" />
<img src="https://img.shields.io/badge/Zod-161B22?style=flat-square&logo=zod&logoColor=3E67B1" alt="Zod" />
<img src="https://img.shields.io/badge/Swagger%20%2F%20OpenAPI-161B22?style=flat-square&logo=swagger&logoColor=85EA2D" alt="Swagger/OpenAPI" />
<img src="https://img.shields.io/badge/Pino-161B22?style=flat-square&logo=nodedotjs&logoColor=687634" alt="Pino" />

**Databases &amp; Caching**  
<img src="https://img.shields.io/badge/MySQL-161B22?style=flat-square&logo=mysql&logoColor=4479A1" alt="MySQL" />
<img src="https://img.shields.io/badge/MongoDB-161B22?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB" />
<img src="https://img.shields.io/badge/Redis-161B22?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
<img src="https://img.shields.io/badge/BullMQ-161B22?style=flat-square&logo=redis&logoColor=FF6B6B" alt="BullMQ" />

**Frontend**  
<img src="https://img.shields.io/badge/React.js-161B22?style=flat-square&logo=react&logoColor=61DAFB" alt="React.js" />
<img src="https://img.shields.io/badge/Redux%20Toolkit-161B22?style=flat-square&logo=redux&logoColor=764ABC" alt="Redux Toolkit" />
<img src="https://img.shields.io/badge/TanStack%20Query-161B22?style=flat-square&logo=reactquery&logoColor=FF4154" alt="TanStack Query" />
<img src="https://img.shields.io/badge/TanStack%20Table-161B22?style=flat-square&logo=react&logoColor=61DAFB" alt="TanStack Table" />
<img src="https://img.shields.io/badge/Tailwind%20CSS-161B22?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />

**DevOps &amp; Infrastructure**  
<img src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
<img src="https://img.shields.io/badge/Nginx-161B22?style=flat-square&logo=nginx&logoColor=009639" alt="Nginx" />
<img src="https://img.shields.io/badge/PM2-161B22?style=flat-square&logo=pm2&logoColor=2B037A" alt="PM2" />
<img src="https://img.shields.io/badge/Linux-161B22?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux" />
<img src="https://img.shields.io/badge/GitHub%20Actions-161B22?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />

**Tools &amp; Auth**  
<img src="https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git&logoColor=F05032" alt="Git" />
<img src="https://img.shields.io/badge/JWT-161B22?style=flat-square&logo=jsonwebtokens&logoColor=FFFFFF" alt="JWT" />
<img src="https://img.shields.io/badge/RBAC%20%2F%20SSO%20%2F%20OTP%20%2F%20WebAuthn-161B22?style=flat-square&logo=auth0&logoColor=58A6FF" alt="Auth" />

---

<div align="center">

### Connect

<a href="https://linkedin.com/in/kaviyarasu2003">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://kaviyarasu-portfolio.web.app">
  <img src="https://img.shields.io/badge/Portfolio-1B365D?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" />
</a>
<a href="mailto:cskkavi2003@gmail.com">
  <img src="https://img.shields.io/badge/Email-161B22?style=flat-square&logo=gmail&logoColor=EA4335" alt="Email" />
</a>

</div>
