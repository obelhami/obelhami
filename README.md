<p align="center">
  <a href="https://www.omar-belhamid.me" title="Visit Omar Belhamid's Portfolio">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img alt="Omar Belhamid — Software Engineer, Full-Stack Development, Backend Engineering" src="./assets/header-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://www.omar-belhamid.me"><strong>Portfolio</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.omar-belhamid.me/assets/cv.pdf">Resume (PDF)</a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/omar-belhamid-01451a193/">LinkedIn</a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:omarbelhamid9@gmail.com">omarbelhamid9@gmail.com</a>
</p>

<br />

### About

I am a software engineering student at **1337 Coding School – UM6P (42 Network)** in Ben Guerir, Morocco, focused on backend engineering, relational database design, and full-stack web applications. In 2026, I completed a six-month backend engineering internship at **Laedx Digital Studio (LDS)**, where I architected the backend services for **NIBRAS**, an enterprise workspace platform.

Before entering 1337's peer-to-peer curriculum, I earned technical diplomas in **Graphic Production** (ISGI) and **Topography** (IBTP). That background shapes how I work across the stack: starting from systems fundamentals in C, C++, UNIX processes, and raw sockets, and carrying the same precision into API contracts, relational schemas, containerized environments, and uncluttered interfaces.

> *Understand the layer below before trusting the abstraction above.*

<br />

### Engineering Focus

- **Backend Engineering** — Designing modular REST APIs, authentication and session lifecycles (JWT refresh-token rotation, OAuth 2.0, RBAC), rate limiting, validation, and decoupled business workflows with Node.js / Express and Bun.js / Elysia.
- **Database Engineering** — Modeling normalized relational schemas, constraints, indexes, and reproducible migrations across PostgreSQL (Prisma), Turso (libSQL), and MariaDB / MySQL.
- **Full-Stack & Frontend Development** — Building responsive Single Page Applications and mobile interfaces in React, React Native, TypeScript, and Tailwind CSS with clean state synchronization against backend contracts.
- **Systems & Infrastructure** — Applying UNIX process control, POSIX socket programming, and HTTP/1.1 internals alongside custom Dockerfiles, Docker Compose orchestration, NGINX reverse proxying, and foundational Vagrant / Kubernetes labs.

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <img alt="" src="./assets/divider-dark.svg" width="100%" />
  </picture>
</p>

<br />

### Featured Projects

#### Athleets Platform
*Full-Stack & Backend Engineering · Built for the 1337 Community* — [Repository](https://github.com/obelhami/athleets_platform) · [Live Demo](https://athleets-platform.vercel.app)

A full-stack sports tournament management platform built to replace manual spreadsheets across 1337 campus competitions with unified tournament setup, team rosters, league and knockout progression, live match events, and time-boxed transfer windows.

- **Problem & Purpose:** Centralize multi-format competition workflows (league stages, groups, knockout brackets, player eligibility, and transfer markets) under strict role-governed rules.
- **Contribution:** Modeled the normalized **PostgreSQL** schema in **Prisma** (tournaments, groups, teams, rosters, match events, market sessions, notifications, and refresh-token families). Built the **Node.js / Express** API featuring 42 Intra OAuth, JWT refresh-token rotation, role-based authorization (`SUPER_USER`, `BDS`, `CAPTAIN`, `PLAYER`), rate limiting, and authorization tests; contributed to the **React** interface and production **Docker** setup.
- **Stack:** `Node.js` · `Express` · `PostgreSQL` · `Prisma` · `React` · `Tailwind CSS` · `Docker`

<br />

#### NIBRAS
*Backend Engineering · Internship at Laedx Digital Studio (Mar – Sep 2026)* — [Repository](https://github.com/obelhami/nibras)

A full-stack enterprise workspace platform supporting team task boards, automated workflows, behavioral insights, and real-time KPI tracking.

- **Problem & Purpose:** Deliver a fast, modular, and containerized backend architecture capable of securing workspace access, tracking KPIs reliably, and coordinating cleanly with a concurrent React frontend team.
- **Contribution:** Bootstrapped the backend and multi-service structure in **TypeScript** using **Bun.js**, **Elysia**, and **Turso (libSQL)**. Implemented JWT authentication, role-based access control, modular domain services (including the behavioral engine and workspace modules), and **Docker Compose** orchestration in coordination with frontend engineers.
- **Stack:** `TypeScript` · `Bun.js` · `Elysia` · `Turso (libSQL)` · `React` · `Docker Compose`

<br />

#### Webserv
*Systems & Network Programming · 1337 / 42 Network* — [Repository](https://github.com/obelhami/42-network/tree/main/42-cursus/webserv)

A non-blocking HTTP/1.1 web server engineered from scratch in C++98 over raw POSIX TCP/IP sockets.

- **Problem & Purpose:** Understand request parsing, socket state machines, and event-driven concurrency directly at the protocol level rather than treating web servers as black boxes.
- **Contribution:** Designed object-oriented server, configuration, location, and CGI modules multiplexed over a single non-blocking `poll()` event loop, supporting `GET`, `POST`, and `DELETE`, file uploads, autoindex, custom error pages, and CGI execution.
- **Stack:** `C++98` · `POSIX Sockets` · `HTTP/1.1` · `poll()` · `TCP/IP` · `Linux`

<br />

#### Inception
*Container Infrastructure · 1337 / 42 Network* — [Repository](https://github.com/obelhami/inception)

A multi-container web infrastructure assembled from custom Dockerfiles without relying on prebuilt third-party stacks.

- **Problem & Purpose:** Build a reproducible, network-isolated service topology from base images with strict container boundaries and persistent storage.
- **Contribution:** Authored custom Dockerfiles and orchestrated **NGINX** (TLS on `:443`), **WordPress**, **MariaDB**, Adminer, and a static site across an isolated bridge network with persistent volumes using **Docker Compose**.
- **Stack:** `Docker` · `Docker Compose` · `NGINX` · `MariaDB` · `Linux`

<br />

#### Selected 1337 / 42 Engineering Work

- **[Minishell](https://github.com/obelhami/42-network/tree/main/42-cursus/minishell)** — Bash-inspired UNIX shell written in `C`, implementing lexical parsing, pipelines, file descriptor redirections, built-ins, and POSIX process/signal handling (`fork`, `execve`, `dup2`, `waitpid`).
- **[Darkly](https://github.com/obelhami/darkly)** — Practical web security audit documenting 20 vulnerabilities across OWASP categories (IDOR, mass assignment, XXE/SSRF, insecure password reset, unrestricted upload) with reproducible `Bash` exploits and remediation notes.
- **[ft_transcendence](https://github.com/obelhami/frontend_ft_transcendence)** — Frontend SPA built in `TypeScript`, `Vite`, and `Tailwind CSS` for the 42 multiplayer capstone featuring matchmaking, live chat, leaderboards, and OAuth 2.0 integration.

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <img alt="" src="./assets/divider-dark.svg" width="100%" />
  </picture>
</p>

<br />

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | `TypeScript` · `JavaScript` · `C` · `C++` · `SQL` · `Bash` |
| **Backend** | `Node.js` · `Express.js` · `Bun.js` · `Elysia` · `REST APIs` · `JWT / OAuth 2.0` |
| **Databases & ORM** | `PostgreSQL` · `Prisma` · `Turso (libSQL)` · `MariaDB` · `MySQL` |
| **Frontend** | `React` · `React Native` · `Tailwind CSS` · `Vite` · `HTML5 / CSS3` |
| **DevOps & Systems** | `Docker` · `Docker Compose` · `NGINX` · `Linux / UNIX` · `TCP/IP & Sockets` · `Vagrant` · `Kubernetes (foundations)` |
| **Tools & Practices** | `Git` · `GitHub` · `OpenAPI / Swagger` · `OWASP Web Security` |

<br />

### Experience & Education

**Software Engineer Intern — Backend Developer** · *Laedx Digital Studio (LDS), Marrakech*  
*Mar 2026 – Sep 2026*  
Designed the backend architecture for **NIBRAS** using Bun.js, Elysia, and Turso; implemented secure JWT authentication and role-based access, containerized services with Docker Compose, and integrated automated workflows and KPI tracking in coordination with the React frontend team.

**IT Department Assistant** · *24H Print, Casablanca*  
*Jan 2022 – Dec 2022*  
Delivered daily technical assistance across IT operations and graphic design production workflows.

**Intern / Assistant** · *AXIGEO Cabinet, Marrakech*  
*Sep 2018 – Oct 2018*  
Contributed to company website maintenance, bug fixes, and content updates.

**Education**
- **1337 Coding School – UM6P (42 Network)** — Software Engineering Program *(2023 – Present · Ben Guerir)*
- **ISGI, Marrakech** — Specialized Technician Diploma in Graphic Production *(2019 – 2021)*
- **IBTP** — Specialized Technician Diploma in Topography *(2016 – 2018)*

<br />

### GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=obelhami&amp;show_icons=true&amp;hide_rank=true&amp;hide=issues&amp;card_width=392&amp;title_color=f5f5f7&amp;text_color=a2a6b2&amp;icon_color=2997ff&amp;bg_color=0d1017&amp;border_color=242834&amp;border_radius=12&amp;custom_title=GitHub%20Activity" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=obelhami&amp;show_icons=true&amp;hide_rank=true&amp;hide=issues&amp;card_width=392&amp;title_color=111111&amp;text_color=555555&amp;icon_color=0066cc&amp;bg_color=ffffff&amp;border_color=e4e6eb&amp;border_radius=12&amp;custom_title=GitHub%20Activity" />
    <img alt="Omar Belhamid GitHub Activity" src="https://github-readme-stats.vercel.app/api?username=obelhami&amp;show_icons=true&amp;hide_rank=true&amp;hide=issues&amp;card_width=392&amp;title_color=f5f5f7&amp;text_color=a2a6b2&amp;icon_color=2997ff&amp;bg_color=0d1017&amp;border_color=242834&amp;border_radius=12&amp;custom_title=GitHub%20Activity" height="168" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=obelhami&amp;layout=compact&amp;langs_count=6&amp;card_width=392&amp;title_color=f5f5f7&amp;text_color=a2a6b2&amp;bg_color=0d1017&amp;border_color=242834&amp;border_radius=12&amp;custom_title=Language%20Distribution" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=obelhami&amp;layout=compact&amp;langs_count=6&amp;card_width=392&amp;title_color=111111&amp;text_color=555555&amp;bg_color=ffffff&amp;border_color=e4e6eb&amp;border_radius=12&amp;custom_title=Language%20Distribution" />
    <img alt="Omar Belhamid Language Distribution" src="https://github-readme-stats.vercel.app/api/top-langs/?username=obelhami&amp;layout=compact&amp;langs_count=6&amp;card_width=392&amp;title_color=f5f5f7&amp;text_color=a2a6b2&amp;bg_color=0d1017&amp;border_color=242834&amp;border_radius=12&amp;custom_title=Language%20Distribution" height="168" />
  </picture>
</p>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg" />
    <img alt="" src="./assets/divider-dark.svg" width="100%" />
  </picture>
</p>

<br />

### Beyond Engineering

Outside of software, football has been a constant part of my routine — playing campus competitions at 1337, the UM6P Cup, and the UM6P African Cup, usually wearing `#10`. Competitive team play reinforces the same habits I rely on in engineering: reading structure early, keeping composure under pressure, and making the people around you more effective. It is also the direct reason I built [Athleets](https://github.com/obelhami/athleets_platform) and designed my portfolio around a minimal stadium motif.

<br />

### Contact

Open to software engineering internships, backend engineering positions, and full-stack product roles.

- **Portfolio** — [omar-belhamid.me](https://www.omar-belhamid.me)
- **Resume** — [Omar_Belhamid_CV.pdf](https://www.omar-belhamid.me/assets/cv.pdf)
- **LinkedIn** — [linkedin.com/in/omar-belhamid-01451a193](https://www.linkedin.com/in/omar-belhamid-01451a193/)
- **GitHub** — [github.com/obelhami](https://github.com/obelhami)
- **Email** — [omarbelhamid9@gmail.com](mailto:omarbelhamid9@gmail.com)
