# 👨‍💻 伊藤 義幸 (@thanks2music) の日本語版 README

[🌐 English Version](./README.md)

閲覧ありがとうございます 🙋‍♂️

**福岡在住、10 年以上フルリモートで働く Web エンジニアです。**
Claude Code のプラグイン・スキル・エージェントハーネスを自作した開発環境を組み上げ、それを使って Web アプリケーションとクラウドインフラを構築しています。

---

## 🤖 How I Build — どう作っているか

現在の開発の大半は、既製の環境ではなく、自分で作って保守している開発システムの上で回しています。

- **Claude Code のツールキットを自作** — プラグインマーケットプレイス（5 プラグイン）、30 本以上のスキル、5 つの SubAgent をすべてバージョン管理し、CI 検証と自動リリースを通している。新しい Mac でもブートストラップスクリプト 1 本で環境が復元できる
- **エージェントハーネスの実運用** — Anthropic の *Planner → Generator → Evaluator* パターンを SubAgent として実装。5 軸スコアの閾値ゲートで合否を判定してから手元に返ってくる
- **マルチ AI クロスレビュー** — Claude Code と Codex に互いの出力をレビューさせ、双方が Approved になるまで往復させる
- **CI での PR 自動レビュー** — `anthropics/claude-code-action` による `claude[bot]`。3 リポジトリで実機検証済み
- **MCP 中心のツール運用** — 常用 MCP サーバーは約 17。ブラウザ操作系 MCP は評判ではなく実測トークンコストで選定した
- **仕様駆動 → スキーマ駆動 → テスト駆動を、役割ごとに使い分ける** — `spec → plan → tasks` で「何を作るか」を確定し、全入出力境界の Zod スキーマを単一の真実源として「どう作るか」を固定し、テストで検証する。フォーマット強制とセッション終了時のテスト実行は hooks に任せている
- **テストの厳格さは決定性に合わせて変える** — 純粋関数には古典的な Red→Green→Refactor を必須、外部副作用の境界には contract test、パイプライン段階には golden file、LLM 出力は抽出可能な事実だけを assert する。非決定的な出力に決定的なアサーションを当てても、壊れやすいテストが増えるだけである

うまくいったこと・いかなかったことは、公開リポジトリ **[jarvis](https://github.com/thanks2music/jarvis)** に継続的に記録しています。

---

## 🚀 Featured — Revolution

**[Revolution](https://github.com/thanks2music/revolution)** は、LLM 記事生成パイプラインを中核に据えた Web メディア基盤の個人モノレポです。

発想は単純で、かつて手作業で 1 万記事以上を書いた経験を、モジュール化した YAML テンプレートと 18 ステップのパイプラインに落とし込みました。**RSS / URL → パイプライン → MDX → GitHub PR → 静的サイト**という流れです。記事はデータベースを持たず、すべて MDX として生成し SSG で配信します。

| レイヤー | 技術 |
|---|---|
| フロントエンド | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS · Zod — Vercel |
| AI Writer | Next.js + Express 5 · マルチ LLM（Claude · OpenAI · Gemini）— Cloud Run |
| モノレポ | pnpm 10 + Turborepo 2.5 · Node 24 |
| 運用 | Firebase Auth · Secret Manager · Cloudflare CDN · GitHub Actions |

---

## 🛠️ Building & Maintaining — 直近 1 年に触っているもの

| プロジェクト | 内容 | 技術 | 状態 |
|---|---|---|---|
| **[revolution](https://github.com/thanks2music/revolution)** | LLM 記事生成パイプライン付き Web メディア基盤 | Next.js 16 · React 19 · Turborepo · Cloud Run | Public · 開発中 |
| **[jarvis](https://github.com/thanks2music/jarvis)** | AI 駆動開発の検証とベストプラクティスの記録 | Docs · Shell | Public · 開発中 |
| **[preludex](https://github.com/thanks2music/preludex)** | ドキュメントサイトを LLM 向け Markdown で取得する CLI | TypeScript · Playwright · [npm](https://www.npmjs.com/package/preludex) · MIT | Public |
| **[dotfiles-rere](https://github.com/thanks2music/dotfiles-rere)** | 開発環境の設定一式。`setup.sh` で新しい Mac に復元できる | Shell · Zsh | Public |
| **avengers** | AI ツール群のモノレポ。プラグインマーケットプレイス・スキル・SubAgent | Shell · release-please CI | Private |
| **refrain** | 独自ドメインで動かすスクリーンショット共有ツール | Bun · Cloudflare Workers + R2 | 開発中 |

---

## 🧰 Tech Stack

| 領域 | 技術 |
|---|---|
| **言語** | TypeScript · PHP 8.4 · JavaScript · Shell |
| **フロントエンド** | Next.js 16 (App Router) · React 19 · Tailwind CSS · Zod · SWR |
| **ランタイム / ツール** | Node 24 · Bun · pnpm · Turborepo |
| **バックエンド** | Laravel 12 · Express 5 · Firebase Functions v2 · Drizzle ORM · PostgreSQL · Supabase |
| **AWS** | ECS Fargate · ALB · RDS · ElastiCache · CloudFront · Lambda@Edge · WAF · SES · Secrets Manager · VPC · IAM/OIDC |
| **その他クラウド** | Google Cloud（Cloud Run · Functions gen2 · Firebase）· Cloudflare Workers/R2 · Vercel |
| **IaC / CI/CD** | Terraform · Docker · GitHub Actions（OIDC 認証・環境分離デプロイ） |
| **AI / エージェント** | Claude API · OpenAI API · Gemini API · Claude Code · Codex · MCP |
| **テスト** | Jest · Vitest · PHPUnit · Playwright · contract / golden-file test |

---

## 📌 Background — これまで

10 年以上、フルリモートの Web エンジニアとして働いてきました。

インフラ面では、クライアント案件で本番 AWS 環境の設計・運用を担当しています。ALB 配下の ECS Fargate サービス、プライベートサブネットの PostgreSQL と Valkey、その前段の CloudFront。これらを Terraform でプロビジョニングし、OIDC 認証の GitHub Actions からデプロイする構成です。アプリケーション側は主に PHP/Laravel と TypeScript/Next.js を扱っています。

以前は Web メディアを一人で立ち上げ、コードも記事も広告も問い合わせ対応もすべて自分で書いていました。最盛期で月間 300 万ユーザーほど、累計 1 万記事以上。Revolution の LLM パイプラインは、その経験の上に組み立てています。

---

## 📬 Contact

- ✉️ [thanks2music@gmail.com](mailto:thanks2music@gmail.com)
- 🐦 X (Twitter): [@thanks2music](https://x.com/thanks2music)

---

## 🦮 WE ARE ALL ONE 🐈

福岡で、妻と、猫の「ミカ」、トイプードルの「ヨル」と暮らしています。

子どもの頃、高貴なゴールデンレトリバーの「ベン」ちゃんから教わったことを今も持ち歩いています。

> 「この世界は **WE ARE ALL ONE**。だからこそ、人には優しくしなさい。」

<table>
  <tr>
    <td align="center"><img src="./assets/ben.jpg" width="300" alt="ベン" /><br />Ven (Ben)</td>
    <td align="center"><img src="./assets/mika.jpg" width="300" alt="ミカ" /><br />Mika</td>
    <td align="center"><img src="./assets/yoru.jpg" width="300" alt="ヨル" /><br />Yoru</td>
  </tr>
</table>

仕事の合間は、ジャズとピアノ、バスケットボール、そして数えきれないほどの漫画 — [もう少し詳しく →](./ABOUT.md)

**今、この瞬間にベストを尽くす 💪 Thank you 🎵**
