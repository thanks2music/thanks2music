# Hi 🙋‍♂️ I'm Yoshiyuki Ito (@thanks2music) 🎩

[🇯🇵 日本語はこちら](./README.jp.md)

**Web engineer in Fukuoka, Japan — remote for over 10 years.**
I build my own AI-native development system — Claude Code plugins, skills, and agent harnesses — and use it to ship web applications and cloud infrastructure.

---

## 🤖 How I Build

Most of my work now runs through a development environment I authored and maintain myself, rather than an off-the-shelf setup:

- **Self-authored Claude Code toolkit** — a plugin marketplace (5 plugins), 30+ skills, and 5 subagents, all version-controlled with CI validation and automated releases. A single bootstrap script restores the whole environment on a new machine.
- **Agent harness in daily use** — Anthropic's *Planner → Generator → Evaluator* pattern implemented as subagents, with a 5-axis scored gate deciding pass/fail before work comes back to me.
- **Multi-AI cross review** — Claude Code and Codex review each other's output and iterate until both approve.
- **Automated PR review in CI** — `claude[bot]` via `anthropics/claude-code-action`, verified across 3 repositories.
- **MCP-driven tooling** — ~17 MCP servers in daily use. Browser automation MCPs were selected by measured token cost, not by reputation.
- **Spec-driven → schema-driven → test-driven, each doing a different job** — `spec → plan → tasks` settles *what* to build; Zod schemas act as a single source of truth at every I/O boundary to settle *how*; tests verify. Hooks enforce formatting and run the suite on session stop.
- **Test rigor scaled to determinism** — classic Red→Green→Refactor is mandatory for pure functions, contract tests for side-effect boundaries, golden files for pipeline stages, and LLM output is asserted only on extractable facts. Putting deterministic assertions on non-deterministic output buys nothing but flaky suites.

I keep a public, continuously updated record of what works and what doesn't in **[jarvis](https://github.com/thanks2music/jarvis)**.

---

## 🚀 Featured — Revolution

**[Revolution](https://github.com/thanks2music/revolution)** is my personal monorepo: a web media platform with an LLM article-generation pipeline at its core.

The premise is simple. I once wrote over 10,000 articles by hand. Revolution encodes that experience into modular YAML templates and an 18-step pipeline — **RSS / URL → pipeline → MDX → GitHub PR → static site**. Articles have no database; everything is generated as MDX and served via SSG.

| Layer | Stack |
|---|---|
| Frontend | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS · Zod — on Vercel |
| AI Writer | Next.js + Express 5 · multi-LLM (Claude · OpenAI · Gemini) — on Cloud Run |
| Monorepo | pnpm 10 + Turborepo 2.5 · Node 24 |
| Ops | Firebase Auth · Secret Manager · Cloudflare CDN · GitHub Actions |

---

## 🛠️ Building & Maintaining

What I've actually been working on over the past year:

| Project | What it is | Stack | Status |
|---|---|---|---|
| **[revolution](https://github.com/thanks2music/revolution)** | Web media platform with an LLM article pipeline | Next.js 16 · React 19 · Turborepo · Cloud Run | Public · Active |
| **[jarvis](https://github.com/thanks2music/jarvis)** | Experiments and best practices for AI-driven development | Docs · Shell | Public · Active |
| **[preludex](https://github.com/thanks2music/preludex)** | CLI that downloads documentation sites as LLM-ready Markdown | TypeScript · Playwright · [npm](https://www.npmjs.com/package/preludex) · MIT | Public |
| **[dotfiles-rere](https://github.com/thanks2music/dotfiles-rere)** | My dev environment, restorable on a new Mac via `setup.sh` | Shell · Zsh | Public |
| **avengers** | Monorepo for my AI tooling — plugin marketplace, skills, subagents | Shell · release-please CI | Private |
| **refrain** | Screenshot sharing tool on my own domain | Bun · Cloudflare Workers + R2 | In development |

---

## 🧰 Tech Stack

| Area | Stack |
|---|---|
| **Languages** | TypeScript · PHP 8.4 · JavaScript · Shell |
| **Frontend** | Next.js 16 (App Router) · React 19 · Tailwind CSS · Zod · SWR |
| **Runtime / Tooling** | Node 24 · Bun · pnpm · Turborepo |
| **Backend** | Laravel 12 · Express 5 · Firebase Functions v2 · Drizzle ORM · PostgreSQL · Supabase |
| **AWS** | ECS Fargate · ALB · RDS · ElastiCache · CloudFront · Lambda@Edge · WAF · SES · Secrets Manager · VPC · IAM/OIDC |
| **Other Cloud** | Google Cloud (Cloud Run · Functions gen2 · Firebase) · Cloudflare Workers/R2 · Vercel |
| **IaC / CI/CD** | Terraform · Docker · GitHub Actions (OIDC-authenticated, environment-separated deploys) |
| **AI / Agents** | Claude API · OpenAI API · Gemini API · Claude Code · Codex · MCP |
| **Testing** | Jest · Vitest · PHPUnit · Playwright · contract & golden-file tests |

---

## 📌 Background

I've been a web engineer for over a decade, fully remote the whole time.

On the infrastructure side, I design and operate production AWS environments for client projects — ECS Fargate services behind an ALB, PostgreSQL and Valkey in private subnets, CloudFront in front, all provisioned with Terraform and deployed through OIDC-authenticated GitHub Actions. On the application side, I work primarily in PHP/Laravel and TypeScript/Next.js.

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
