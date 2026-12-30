<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <img src="./assets/banner-light.svg" alt="Ali Fnier, full-stack engineer, Tripoli, Libya" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ali-fnier-0a6066200"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ali.fnier.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://giga.ly"><img src="https://img.shields.io/badge/Giga.ly-38BDF8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Giga.ly" /></a>
  <img src="https://img.shields.io/badge/Open%20to%20collaboration-22C55E?style=for-the-badge" alt="Open to collaboration" />
</p>

<p align="center">
  <a href="#featured-projects">Projects</a> ·
  <a href="#tech-stack">Stack</a> ·
  <a href="#what-i-can-help-with">What I Can Help With</a> ·
  <a href="#github-activity">Activity</a> ·
  <a href="#lets-connect">Contact</a>
</p>

---

Hi (أهلاً), I'm Ali. I'm a full-stack engineer in Tripoli, Libya, and I work at **Giga.LTD** on **[Giga.ly](https://giga.ly)**. I build the web pages customers use, the APIs behind them, and the internal tools our team relies on.

Most days I'm writing TypeScript, Node.js and React, or Go and Laravel on the backend, usually with PostgreSQL behind it. Mobile is more of a hobby for me: I build apps with Flutter and React Native in my own time.

## Featured Projects

### Needly

[![needly-backend CI status](https://github.com/AliFnieer/needly-backend/actions/workflows/ci.yml/badge.svg)](https://github.com/AliFnieer/needly-backend/actions/workflows/ci.yml)

A shopping list app that a whole household can share. You add what's missing, and whoever is at the shop can tick it off.

- [needly-mobile](https://github.com/AliFnieer/needly-mobile) is the Android and iOS app, written in React Native with Expo and TypeScript.
- [needly-backend](https://github.com/AliFnieer/needly-backend) is the API, in Go with Gin, PostgreSQL and Redis. It pushes list changes over WebSockets and uses Redis Pub/Sub so that still works with more than one server running.

### Vaultix

[![vaultix-mobile CI status](https://github.com/AliFnieer/vaultix-mobile/actions/workflows/ci.yml/badge.svg)](https://github.com/AliFnieer/vaultix-mobile/actions/workflows/ci.yml)
[![vaultix-backend CI status](https://github.com/AliFnieer/vaultix-backend/actions/workflows/ci.yml/badge.svg)](https://github.com/AliFnieer/vaultix-backend/actions/workflows/ci.yml)

A password manager. It's still in development.

- [vaultix-mobile](https://github.com/AliFnieer/vaultix-mobile) is the Flutter app. It works offline, keeps its local database encrypted, and generates 2FA codes for your other accounts on the device.
- [vaultix-backend](https://github.com/AliFnieer/vaultix-backend) is the Go and MongoDB API. Saved passwords and notes are encrypted with AES-256-GCM, and security events go to an audit log.

### Morph

[![morph CI status](https://github.com/AliFnieer/morph/actions/workflows/ci.yml/badge.svg)](https://github.com/AliFnieer/morph/actions/workflows/ci.yml)

[Morph](https://github.com/AliFnieer/morph) converts files on your own computer, so nothing gets uploaded to a website you don't know. It handles documents, PDFs, images, spreadsheets, archives and data files like JSON and YAML.

It's a command-line tool written in Go, with [downloads](https://github.com/AliFnieer/morph/releases/latest) for Linux, macOS and Windows. There's also a [web page](https://github.com/AliFnieer/morph/tree/main/web) for it in Next.js, if you'd rather drop a file than type a command.

<p>
  <img src="./assets/morph-demo.svg" alt="Terminal recording of morph converting a JSON file to YAML and PNG images to JPG" width="640" />
</p>

### Auth

[auth](https://github.com/AliFnieer/auth) is a login service you can reuse in other projects: sign-up, JWTs, email verification and password reset. It uses Express, Prisma and PostgreSQL.

## Tech Stack

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" title="React" width="42" height="42" />
  <img src="./assets/tanstack-query.svg" alt="TanStack Query" title="TanStack Query" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" title="Node.js" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original-wordmark.svg" alt="Go" title="Go" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/laravel/laravel-original.svg" alt="Laravel" title="Laravel" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/flutter/flutter-original.svg" alt="Flutter" title="Flutter" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" alt="MongoDB" title="MongoDB" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" alt="Redis" title="Redis" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" title="Tailwind CSS" width="42" height="42" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="Linux" title="Linux" width="42" height="42" />
</p>

| Area | Technologies |
|---|---|
| **Languages** | TypeScript, JavaScript, Go, PHP, Dart, SQL |
| **Backend** | Node.js, Express, NestJS, Gin, Laravel |
| **Frontend** | React, Next.js, TanStack Query, Redux, Tailwind CSS |
| **Mobile (hobby)** | Flutter, React Native, Expo |
| **Data** | PostgreSQL, MongoDB, Redis, SQLite, Prisma |
| **Delivery** | Docker, GitHub Actions, Jest, Linux |
| **Other** | LLM integration, RFID hardware |

## What I Can Help With

Web apps, dashboards and REST APIs. I can take something from the database through to the screens people use, or just work on the part you need. I'm also happy to look at something that already exists and has become slow.

## GitHub Activity

<!-- These images are generated daily by .github/workflows/profile-assets.yml -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-rainbow.svg" />
    <img src="./profile-3d-contrib/profile-green.svg" alt="3D graph of Ali's GitHub contributions over the past year" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/stats.svg" />
    <img height="170" src="./profile/stats-light.svg" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/top-langs.svg" />
    <img height="170" src="./profile/top-langs-light.svg" alt="Most used languages" />
  </picture>
</p>

## Let's Connect

If you have a project in mind, want to work on something together, or just want to talk about code, send me an [email](mailto:ali.fnier.dev@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/ali-fnier-0a6066200).

<p align="center">
  <a href="mailto:ali.fnier.dev@gmail.com"><img src="https://img.shields.io/badge/Email%20me-38BDF8?style=for-the-badge" alt="Email me" /></a>
  <a href="https://github.com/AliFnieer/AliFnieer/issues/new?title=%F0%9F%91%8B+Guestbook&body=Leave+me+a+message%21"><img src="https://img.shields.io/badge/Sign%20my%20guestbook-22C55E?style=for-the-badge" alt="Sign my guestbook" /></a>
</p>
