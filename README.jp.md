# 👨‍💻 伊藤 義幸 (@thanks2music) の日本語版 README

[🌐 English Version](./README.md)

閲覧ありがとうございます 🙋‍♂️

**福岡在住、10 年以上フルリモートで働く Web エンジニアです。**
Claude Code のプラグイン・スキル・エージェントハーネスを自作した開発環境を組み上げ、それを使って Web アプリケーションとクラウドインフラを構築しています。

---

## 🤖 How I Build — どう作っているか

AI エージェントは、補完ツールではなく、仕事を任せられる同僚として扱っています。開発環境もその前提で組み上げました。

- **使う道具は自分で作る** — Claude Code の環境（プラグイン・スキル・SubAgent・hooks）は、プロダクトと同じようにバージョン管理してリリースしている。新しいマシンでもスクリプト 1 本で復元できる
- **作業はエージェント、完了の判定はゲート** — *Planner → Generator → Evaluator* のハーネス、別の AI によるクロスレビュー、CI で全 PR をレビューする `claude[bot]`。手元に届くのは、チェックを通った後の成果物だけ
- **記憶より一次情報** — エージェントは作業の前に公式ドキュメントを読む。私が間違っているときは、同調せずに指摘するよう指示している
- **仕様・スキーマ・テストは、それぞれ別の問いに答える** — 仕様が「何を作るか」、入出力境界のスキーマが「どう作るか」を決め、テストが検証する。テストの厳格さは、コードがどれだけ決定的かに合わせて変える
- **舵を握るのは人間** — 設計・判断・責任は自分が持つ。本番にそのまま反映されるマージは、人が行う

うまくいったこと・いかなかったことは、公開リポジトリ **[jarvis](https://github.com/thanks2music/jarvis)** に継続的に記録しています。

---

## 🚀 Featured — Revolution

**[Revolution](https://github.com/thanks2music/revolution)** は、LLM 記事生成パイプラインを中核に据えた Web メディア基盤の個人モノレポです。

発想は単純で、かつて手作業で 1 万記事以上を書いた経験を、モジュール化した YAML テンプレートと多段のパイプラインに落とし込みました。**RSS / URL → パイプライン → MDX → GitHub PR → 静的サイト**という流れです。記事はデータベースを持たず、すべて MDX として生成し SSG で配信します。

| レイヤー | 技術 |
|---|---|
| フロントエンド | Next.js (App Router) · React · TypeScript · Tailwind CSS · Zod — Vercel |
| AI Writer | Next.js + Express · マルチ LLM（Claude · OpenAI · Gemini）— Cloud Run |
| モノレポ | pnpm + Turborepo · Node.js |
| 運用 | Firebase Auth · Secret Manager · Cloudflare CDN · GitHub Actions |

---

## 🛠️ Building & Maintaining — 直近 1 年に触っているもの

| プロジェクト | 内容 | 技術 |
|---|---|---|
| **[revolution](https://github.com/thanks2music/revolution)** | LLM 記事生成パイプライン付き Web メディア基盤 | Next.js · React · Turborepo · Cloud Run |
| **[jarvis](https://github.com/thanks2music/jarvis)** | AI 駆動開発の検証とベストプラクティスの記録 | Docs · Shell |
| **[tony-stark-labs](https://github.com/thanks2music/tony-stark-labs)** | 個人開発ツールの polyglot モノレポ。最初のアプリは、スクリーンショット共有ツールの **refrain** | Bun · Turborepo · Biome · Cloudflare Workers + R2 |
| **[heatcheck](https://github.com/thanks2music/heatcheck)** | フレームワークのトレンド。各フレームワークが新しく得た GitHub スターのシェアを月ごとに比べる — [公開サイト](https://thanks2music.github.io/heatcheck/) | TypeScript · GitHub Pages · Actions（データを毎月更新） |
| **[languish](https://github.com/thanks2music/languish)** | プログラミング言語のトレンド。[tjpalmer/languish](https://github.com/tjpalmer/languish) の fork で、元のデータ源が途絶えた後、GitHub 公式の [Innovation Graph](https://github.com/github/innovationgraph) に切り替えて復活させた — [公開サイト](https://thanks2music.github.io/languish/) | TypeScript · GitHub Pages · Actions（データを毎月更新） |
| **[dotfiles](https://github.com/thanks2music/dotfiles)** | 開発環境の設定一式。`setup.sh` で新しい Mac に復元できる | Shell · Zsh |
| **avengers** *(private)* | AI ツール群のモノレポ。プラグインマーケットプレイス・スキル・SubAgent | Shell · Python · release-please CI |

---

## 🧰 Tech Stack

| 領域 | 技術 |
|---|---|
| **言語** | TypeScript · PHP · JavaScript · Python · Shell |
| **フロントエンド** | Next.js (App Router) · React · Tailwind CSS · Zod · SWR |
| **ランタイム / ツール** | Node.js · Bun · pnpm · Turborepo · Biome |
| **バックエンド** | Laravel · Express · Firebase Functions · Drizzle ORM · PostgreSQL · Supabase |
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
