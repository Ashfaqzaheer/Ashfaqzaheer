<div align="center">

<img src="assets/hero.svg" alt="Mohammed Ashfaq Zaheer. Aspiring DevOps and Cloud Engineer and full stack developer, open to internships and entry-level roles." width="100%">

<br>

<a href="#featured-projects"><img src="assets/btn-projects.svg" alt="View projects" height="48"></a>&nbsp;&nbsp;&nbsp;<a href="https://www.linkedin.com/in/ashfaq-zaheer"><img src="assets/btn-linkedin.svg" alt="Connect on LinkedIn" height="48"></a>

<br>

</div>

<img src="assets/divider.svg" alt="" width="100%">

## About

I'm a Computer Science graduate (B.Tech, 2024) from Hyderabad, aiming for a **Junior DevOps or Cloud Engineer** role. I like the part of software that starts after the code works: packaging it, provisioning the infrastructure it runs on, and making deployment repeatable.

- I work with **AWS** (EC2, S3, IAM and Application Load Balancers) and keep learning the rest of the cloud toolkit by building with it.
- I build **full stack web applications** with Next.js, Node.js and Python, and run them in Docker.
- I'm building **AI-powered SaaS products**: Viraly, a growth platform for Instagram creators, and CharacterForge AI, which generates consistent AI characters across scenes.
- I learn by shipping small, documented projects and improving them.

<img src="assets/divider.svg" alt="" width="100%">

## Technical Skills

Icons show tools I've used or studied. The [DevOps & Cloud](#devops--cloud-engineering) section shows how deep each one goes.

<table>
  <tr>
    <td><b>Cloud</b></td>
    <td><img src="https://skillicons.dev/icons?i=aws&theme=dark" alt="AWS"></td>
  </tr>
  <tr>
    <td><b>DevOps &amp; Infrastructure</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,githubactions,linux,bash&theme=dark" alt="Docker, GitHub Actions, Linux, Bash"></td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=js,ts,py&theme=dark" alt="JavaScript, TypeScript, Python"></td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,tailwind&theme=dark" alt="React, Next.js, Tailwind CSS"></td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=nodejs,express,fastapi&theme=dark" alt="Node.js, Express, FastAPI"></td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td><img src="https://skillicons.dev/icons?i=postgres,redis,supabase,prisma&theme=dark" alt="PostgreSQL, Redis, Supabase, Prisma"></td>
  </tr>
  <tr>
    <td><b>Developer Tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=git,github,vscode,vercel&theme=dark" alt="Git, GitHub, VS Code, Vercel">&nbsp; Railway, Kiro</td>
  </tr>
</table>

<img src="assets/divider.svg" alt="" width="100%">

## Featured Projects

### Viraly: AI content system for Instagram creators
Full stack SaaS that turns trending patterns into shooting-ready reel scripts and scores existing reels.

- **Stack:** Next.js 14, TypeScript, Tailwind CSS, Express, FastAPI, PostgreSQL with Prisma, Redis, Docker Compose
- **Trend-aware script generator** with a two-step flow from idea to a scene-by-scene shooting guide
- **Virality analysis** with sub-scores for hook strength, retention, shareability and trend alignment
- **Daily mission and streak system** with reward milestones, plus a library of 61 seeded hooks
- **Runs with one command** (`docker-compose up --build`) with automatic migrations and seed data, and a documented Nginx and SSL production setup

[Repository](https://github.com/Ashfaqzaheer/viraly)<!-- CONFIRM: add " &nbsp;|&nbsp; [Live demo](https://project-5mmwn.vercel.app)" once you've checked the link works -->

### PromptShrink: prompt compression for LLM apps
Web app and API that shortens LLM prompts to cut token usage and cost, while checking that the meaning survives.

- **Stack:** FastAPI (Python), Next.js, TypeScript, Docker Compose
- **Multi-provider:** OpenAI, Anthropic, Google Gemini, Groq, and local models through Ollama
- **Content-aware compression:** detects code, logs, prose and other content types and applies a matching strategy
- **Live metrics:** token counts, cost estimates and savings, with a diff view of the compressed text
- **Security by design:** API keys and input text are not stored, with rate limiting and CORS protection
- **Tested:** backend and frontend suites with many property-based tests, plus Docker Compose integration tests

[Repository](https://github.com/Ashfaqzaheer/promptshrink)

### CharacterForge AI: consistent AI character generation
Web app for creating characters with persistent "memory" fields and generating scenes that keep them consistent.

- **Stack:** Next.js, TypeScript, Prisma, Supabase, Docker Compose, Replicate for generation, Cloudflare R2 for storage
- Character creation with memory fields, reference image uploads, scene generation and generation history
- Credit-based usage, and a **mock AI mode** so the whole app runs locally in Docker without paid API calls
- Vitest set up for testing, and environment templates that keep secrets out of the repo

[Repository](https://github.com/Ashfaqzaheer/Characterforge-ai)

### Developer Portfolio
Personal site built with Next.js, TypeScript and Tailwind CSS, deployed on Vercel.

[Repository](https://github.com/Ashfaqzaheer/my-portfolio)<!-- CONFIRM: add " &nbsp;|&nbsp; [Live site](https://my-portfolio-sage-eight-68.vercel.app)" once verified -->

<img src="assets/divider.svg" alt="" width="100%">

## DevOps & Cloud Engineering

An honest map of what is built, what is practiced, and what is next.

| Area | What I've done | Status |
|---|---|---|
| Containers | Multi-service Docker Compose stack (web, API, AI service, Postgres, Redis) with health checks and automatic migrations in Viraly | Built |
| Containers | Dockerfile and Compose setup for a Next.js and Prisma app with env templates in CharacterForge AI | Built |
| Containers | Docker Compose setup for a FastAPI backend and Next.js frontend, with integration tests for the Compose stack in PromptShrink | Built |
| Reverse proxy and TLS | Nginx proxy with Let's Encrypt certificate renewal, documented as the production setup for Viraly | Built, documented |
| Cloud | EC2, S3, IAM and Application Load Balancer | Hands-on |
| Cloud | VPC, Auto Scaling, ECR and RDS | Studied |
| CI/CD | GitHub Actions pipeline for a containerized app | Learning, project planned |

**Next showcase project:** an app packaged in Docker, pushed to ECR, and deployed on EC2 behind an Application Load Balancer and Auto Scaling Group, with a GitHub Actions pipeline handling the deploys. I'll document it with an architecture diagram when it's done.

<img src="assets/divider.svg" alt="" width="100%">

## Currently Learning

These are active learning areas, not claims of expertise.

- **Advanced AWS architecture**: multi-tier designs, load balancing, scaling and networking
- **CI/CD pipelines**: building and deploying containers with GitHub Actions
- **Cloud infrastructure automation**: replacing manual console work with code

<img src="assets/divider.svg" alt="" width="100%">

## Connect

<a href="https://www.linkedin.com/in/ashfaq-zaheer"><img src="https://img.shields.io/badge/LinkedIn-ashfaq--zaheer-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Ashfaqzaheer"><img src="https://img.shields.io/badge/GitHub-Ashfaqzaheer-0F1A33?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
<!-- CONFIRM: add your portfolio and professional email here once verified, for example:
<a href="https://YOUR-PORTFOLIO-URL"><img src="https://img.shields.io/badge/Portfolio-visit-22D3EE?style=flat-square&labelColor=0A1128" alt="Portfolio"></a>
<a href="mailto:YOUR-EMAIL"><img src="https://img.shields.io/badge/Email-contact-3B82F6?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
-->

Open to Junior DevOps Engineer, Cloud Engineer, AWS, and Full Stack Developer roles and internships.
