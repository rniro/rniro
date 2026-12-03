## Hi there 👋

I'm **rniro**. I build servers, networks, and the infrastructure behind them —
mostly for the things I actually use every day: a Minecraft server, a small
self-hosted cloud, and AI agents that can touch all of it.

I like the unglamorous part: making a service come back after a reboot,
keeping secrets out of repos, and getting old hardware and old browsers to
run modern software anyway.

### What I do

- **Self-hosted infrastructure** — a small mesh network of a Mac, a home VM,
  a VPS and a laptop. Internal DNS, reverse proxy, monitoring, CI and a
  Cloudflare Tunnel for the few things that should be public.
- **Minecraft** — running a cross-play server (Java + Bedrock) for friends and
  keeping it online.
- **AI agents** — running local models with Ollama, wiring MCP servers into
  OpenCode, and letting agents build, deploy and operate the lab.

---

### Selected work

Most of my code stays private, but here is what I spend time on.

| Project | What it is | Stack |
|---|---|---|
| **Loilonote modded client** | Desktop and iPad clients that load the real app and only replace CSS/fonts — a "modded client", not a dashboard | Electron, Expo / React Native |
| **Loilonote MCP** (fork) | Extended an open-source MCP server so AI agents can drive Loilonote | TypeScript, pnpm, Chrome |
| **Bedrock menu panel** | Script API addon for a Bedrock server: menu, server transfer, Misskey link | Minecraft Script API |
| **Discord–Misskey–Minecraft bridge** | Relays chat between Minecraft, Discord and follower-only Misskey notes | Node.js, discord.js, Misskey API |
| **AX role bot** | Purchase-role management bot with catalog, balance checks and renewals | discord.js v14, SQLite |
| **0ch BBS** | Small textboard with AI thread and reply bots running unattended | Perl, Python, Ollama |

### Home lab

```text
Mac Studio (M1 Max) ── ZeroTier ── VPS (nginx / DNS / Gitea)
        │                              │
        ├── Multipass VM (Ubuntu) ─────┤
        │     └─ Docker: monitoring, bots, LLM proxy
        ├── MacBook (Big Sur)
        └── Android / iPad ── ADB, Expo
```

- **CI without opening ports** — Gitea on the VPS, a runner on the home VM,
  and jobs that call the AI agent on the Mac. The runner only dials out.
- **One entry point** — nginx does name-based routing; unknown hostnames get
  a clear error instead of a bad gateway.
- **Monitoring that survives** — Uptime Kuma, Beszel and a shell monitor,
  plus `Restart=always` and watchdogs on everything that matters.
- **Local LLM** — Ollama keeps a model resident on the Mac; heavier jobs go
  to a cloud GPU only on weekends.

### Tech stack

```
Languages   Go · TypeScript · JavaScript · Python
Frontend    Next.js · React · Astro · Electron · Expo
Backend     Node.js · discord.js · MCP servers
Infra       Docker · Multipass / VMs · ZeroTier · nginx · systemd
            Cloudflare Tunnel · Gitea Actions
Data        PostgreSQL · SQLite · Redis
AI          OpenCode · Ollama · MCP · DeepSeek V4
OS          macOS · Ubuntu Linux
Also        Gradle / Android SDK · ffmpeg · ADB automation
```

### AI I use daily

OpenCode · Manus · DeepSeek V4 · GitHub Copilot

CLI-first, agent-heavy. I use agents for refactors, server operations and
debugging, but I still read the diff and keep the rollback path.

### How I work

- **Local first.** Build and test on the Mac; publish only what needs to be
  public.
- **No router port forwarding.** Public things go through Cloudflare Tunnel.
- **Secrets never in repos.** Environment variables and `600` files instead.
- **Assume a reboot.** If it does not come back by itself, it is not done.
- **Fix the cause, not the symptom.** No "Bad Gateway" as an answer.

### Outside the terminal

I'm into Vocaloid and doujin music (Hatsune Miku, Kafu, and that scene), and I
enjoy puzzle and quiz nights. I try to keep my digital life quiet: Proton for
mail, no router port forwarding, no secrets in repos. I've also started
building small Android apps with Jetpack Compose, sanity-checking them with
local models on the Mac.

### What's next

My personal projects mostly stay private, but I'm aiming to contribute more to
open source — reporting issues and sending pull requests.
Found a bug in something I use? Feel free to reach out, and don't be surprised
if a PR from me shows up in your repo someday.

---

Always sleepy

<details>
<summary>日本語</summary>

## はじめまして

**rniro** です。サーバーやネットワークなど、インフラ周りを構築するのが好きです。
毎日使っているもの——Minecraft サーバー、小さなセルフホスト環境、それを操作できる
AI エージェント——のために作っています。

派手さより「再起動しても戻る」「秘密情報がリポジトリに残らない」「古い端末でも
最新のソフトが動く」といった地味な部分を大事にしています。

### やっていること

- **セルフホスト** — Mac・自宅 VM・VPS・ノート PC をメッシュ接続し、内部 DNS、
  リバースプロキシ、監視、CI、公開用トンネルまで自前で運用。
- **Minecraft** — Java と Bedrock のクロスプレイサーバーを運営し、安定して
  動かし続けています。
- **AI エージェント** — Ollama でローカル LLM を常駐させ、MCP サーバーを OpenCode に
  つなぎ、エージェントからビルド・デプロイ・運用まで実行。

### 主なプロジェクト

基本は非公開ですが、主に触っているものは以下です。

| プロジェクト | 内容 | 技術 |
|---|---|---|
| **ロイロノート 改造クライアント** | 本家をそのまま読み込み、CSS とフォントだけ差し替えるデスクトップ / iPad クライアント | Electron, Expo / React Native |
| **ロイロノート MCP**（fork） | OSS の MCP サーバーを拡張し、AI エージェントからロイロノートを操作 | TypeScript, pnpm, Chrome |
| **Bedrock メニューパネル** | メニュー・サーバー転送・Misskey 連携を行う Script API アドオン | Minecraft Script API |
| **Discord–Misskey–Minecraft Bridge** | Minecraft・Discord・Misskey のフォロワー限定ノートを相互中継 | Node.js, discord.js, Misskey API |
| **AX ロール Bot** | 購入ロールの管理・カタログ・残高確認・更新を行う Bot | discord.js v14, SQLite |
| **0ch 掲示板** | AI によるスレッド作成・返信 Bot が無人で動く小さな掲示板 | Perl, Python, Ollama |

### 自宅ラボ

```text
Mac Studio (M1 Max) ── ZeroTier ── VPS (nginx / DNS / Gitea)
        │                              │
        ├── Multipass VM (Ubuntu) ─────┤
        │     └─ Docker: 監視・Bot・LLM プロキシ
        ├── MacBook (Big Sur)
        └── Android / iPad ── ADB, Expo
```

- **ポートを開けない CI** — VPS の Gitea、自宅 VM の Runner、Mac の AI エージェントを
  連携。Runner は外向きに接続するだけ。
- **入口は 1 つ** — nginx がホスト名で振り分け、不明なホストは Bad Gateway ではなく
  意味のあるエラーを返す。
- **落ちても戻る監視** — Uptime Kuma、Beszel、シェル監視に加え、重要なサービスは
  `Restart=always` と watchdog で復帰。
- **ローカル LLM** — Ollama でモデルを常駐。重い処理だけ週末にクラウド GPU へ。

### 技術スタック

```
言語        Go · TypeScript · JavaScript · Python
フロント    Next.js · React · Astro · Electron · Expo
バック      Node.js · discord.js · MCP サーバー
インフラ    Docker · Multipass / VM · ZeroTier · nginx · systemd
            Cloudflare Tunnel · Gitea Actions
データ      PostgreSQL · SQLite · Redis
AI          OpenCode · Ollama · MCP · DeepSeek V4
OS          macOS · Ubuntu Linux
その他      Gradle / Android SDK · ffmpeg · ADB 自動化
```

### 日頃使っている AI

OpenCode · Manus · DeepSeek V4 · GitHub Copilot

CLI 中心・エージェント活用。リファクタ、サーバー運用、デバッグはエージェントに
任せますが、差分は自分で読み、戻せる状態を保つようにしています。

### 作業方針

- **ローカルファースト** — Mac で作って試し、公開が必要なものだけ外に出す。
- **ルーターのポート開放はしない** — 公開は Cloudflare Tunnel 経由。
- **秘密情報はリポジトリに置かない** — 環境変数と `600` のファイルへ。
- **再起動を前提にする** — 勝手に戻らないなら未完成。
- **対症療法をしない** — 「Bad Gateway」で済ませず原因まで直す。

### 趣味とこだわり

Vocaloid や同人音楽（初音ミク、花譜、可不 など）をよく聴き、謎解きやクイズも好きです。
デジタル周りは静かに保つ主義で、メールは Proton、ルーターのポートは開けず、
秘密情報はリポジトリに置きません。最近は Jetpack Compose で小さな Android アプリも
作り始め、Mac 上のローカル LLM で動作を確認しております。

### これからについて

個人で開発したコードは基本非公開ですが、OSS への貢献（Issue の報告・Pull Request）を
目標にしています。
バグを見つけた際は Issue でお知らせいただければ幸いです。こちらからも、お世話になって
いるリポジトリに PR を送ることがあるかもしれません。

</details>

