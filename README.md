# Hi 🙋‍♂️ I'm Yoshiyuki Ito (@thanks2music) 🎩

[🇯🇵 日本語はこちら](./README.jp.md)

**Web engineer in Fukuoka, Japan — remote for over 10 years.**
I build my own AI-native development system — Claude Code plugins, skills, and agent harnesses — and use it to ship web applications and cloud infrastructure.

---

## 🤖 How I Build

I treat AI agents as capable colleagues I delegate to — and I've built the environment around that.

- **I build the tools I build with** — my Claude Code setup (plugins, skills, subagents, hooks) is versioned and released like a product, and restores on a new machine with one script.
- **Agents do the work; gates decide when it's done** — a *Planner → Generator → Evaluator* harness, a second AI cross-reviewing the first, and `claude[bot]` reviewing every PR in CI. Work reaches me after it has been checked, not before.
- **Primary sources over memory** — agents read the official docs before acting, and are told to push back when I'm wrong instead of agreeing with me.
- **Spec, schema, test — each settles a different question** — specs settle *what*, schemas at every I/O boundary settle *how*, and tests verify, with rigor matched to how deterministic the code is.
- **Humans at the helm** — design, decisions, and accountability stay with me. Anything that merges straight into production is merged by a person.

I keep a public, continuously updated record of what works and what doesn't in **[jarvis](https://github.com/thanks2music/jarvis)**.

---

## 🚀 Featured — Revolution

**[Revolution](https://github.com/thanks2music/revolution)** is my personal monorepo: a web media platform with an LLM article-generation pipeline at its core.

The premise is simple. I once wrote over 10,000 articles by hand. Revolution encodes that experience into modular YAML templates and a multi-step pipeline — **RSS / URL → pipeline → MDX → GitHub PR → static site**. Articles have no database; everything is generated as MDX and served via SSG.

| Layer | Stack |
|---|---|
| Frontend | Next.js (App Router) · React · TypeScript · Tailwind CSS · Zod — on Vercel |
| AI Writer | Next.js + Express · multi-LLM (Claude · OpenAI · Gemini) — on Cloud Run |
| Monorepo | pnpm + Turborepo · Node.js |
| Ops | Firebase Auth · Secret Manager · Cloudflare CDN · GitHub Actions |

---

## 🛠️ Building & Maintaining

What I've actually been working on over the past year:

| Project | What it is | Stack |
|---|---|---|
| **[revolution](https://github.com/thanks2music/revolution)** | Web media platform with an LLM article pipeline | Next.js · React · Turborepo · Cloud Run |
| **[jarvis](https://github.com/thanks2music/jarvis)** | Experiments and best practices for AI-driven development | Docs · Shell |
| **[tony-stark-labs](https://github.com/thanks2music/tony-stark-labs)** | Polyglot monorepo for my personal tools. First app: **refrain**, a screenshot-sharing tool | Bun · Turborepo · Biome · Cloudflare Workers + R2 |
| **[heatcheck](https://github.com/thanks2music/heatcheck)** | Framework trends: each framework's share of new GitHub stars, month by month — [live site](https://thanks2music.github.io/heatcheck/) | TypeScript · GitHub Pages · Actions (monthly data refresh) |
| **[languish](https://github.com/thanks2music/languish)** | Programming language trends. A fork of [tjpalmer/languish](https://github.com/tjpalmer/languish), revived on official [GitHub Innovation Graph](https://github.com/github/innovationgraph) data after the original's sources ran dry — [live site](https://thanks2music.github.io/languish/) | TypeScript · GitHub Pages · Actions (monthly data refresh) |
| **[dotfiles](https://github.com/thanks2music/dotfiles)** | My dev environment, restorable on a new Mac via `setup.sh` | Shell · Zsh |
| **avengers** *(private)* | Monorepo for my AI tooling — plugin marketplace, skills, subagents | Shell · Python · release-please CI |

---

## 🧰 Tech Stack

| Area | Stack |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · Shell · PHP |
| **Frontend** | Next.js (App Router) · React · Tailwind CSS · Zod · SWR |
| **Runtime / Tooling** | Node.js · Bun · pnpm · Turborepo · Biome |
| **Backend** | Express · Firebase Functions · Drizzle ORM · PostgreSQL · Supabase · Laravel |
| **AWS** | ECS Fargate · ALB · RDS · ElastiCache · CloudFront · Lambda@Edge · WAF · SES · Secrets Manager · VPC · IAM/OIDC |
| **Other Cloud** | Google Cloud (Cloud Run · Functions gen2 · Firebase) · Cloudflare Workers/R2 · Vercel |
| **IaC / CI/CD** | Terraform · Docker · GitHub Actions (OIDC-authenticated, environment-separated deploys) |
| **AI / Agents** | Claude API · OpenAI API · Gemini API · Claude Code · Codex · MCP |
| **Testing** | Jest · Vitest · Playwright · PHPUnit · contract & golden-file tests |

---

## 📌 Background

I've been a web engineer for over a decade, fully remote the whole time.

On the infrastructure side, I design and operate production AWS environments for client projects — ECS Fargate services behind an ALB, PostgreSQL and Valkey in private subnets, CloudFront in front, all provisioned with Terraform and deployed through OIDC-authenticated GitHub Actions. On the application side, I work primarily in TypeScript/Next.js, and also in PHP/Laravel.

Earlier in my career I launched a web media site on my own — writing the code, the articles, the ads, and the support replies myself. At its peak it reached roughly 3 million monthly users, and I wrote over 10,000 articles along the way. That experience is what the LLM pipeline in Revolution is built on top of.

---

## 📬 Contact

- ✉️ [thanks2music@gmail.com](mailto:thanks2music@gmail.com)
- 🐦 X (Twitter): [@thanks2music](https://x.com/thanks2music)

---

## 🦮 WE ARE ALL ONE 🐈

I live in Fukuoka with my wife, our cat **Mika**, and our toy poodle **Yoru**.

When I was a child, a noble golden retriever named **Ven (Ben)** taught me something I still carry:

> The world is **WE ARE ALL ONE**. So be kind to others.

<table>
  <tr>
    <td align="center"><img src="./assets/ben.jpg" width="300" alt="Ven (Ben)" /><br />Ven (Ben)</td>
    <td align="center"><img src="./assets/mika.jpg" width="300" alt="Mika" /><br />Mika</td>
    <td align="center"><img src="./assets/yoru.jpg" width="300" alt="Yoru" /><br />Yoru</td>
  </tr>
</table>

Off-hours: jazz and piano while I work, basketball, and a very long list of manga — [more about me →](./ABOUT.md)
