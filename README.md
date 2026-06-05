# AI Agent Engineering Portfolio

AI エージェントを使った開発を、ライブコーディングの速さから、仕様・検証・安全ゲート・ローカル AI 基盤まで拡張するためのポートフォリオです。

このページは、公開リポジトリや非公開案件の成果を「何を作ったか」ではなく、**どの能力の証拠か**という観点で整理する入口です。

## Positioning

私の強みは、AI に「速く作らせる」ことだけではありません。

**AI エージェントが失敗しうる前提で、仕様・権限・検証・レビュー・復旧可能性を設計し、実験的なプロトタイプから運用に近い AI 開発基盤まで作れること**です。

主に示したい能力は次の 3 つです。

| 領域 | 何を示すか | 主なリポジトリ |
|---|---|---|
| **Agent Governance / Safety** | AI エージェントに開発を任せる際の仕様逸脱・破壊的操作・検証不足を防ぐ設計力 | [claude-skills](https://github.com/nob-git-dev/claude-skills) |
| **Local AI Infrastructure** | DGX Spark / Blackwell / ARM64 環境でローカル LLM・音声認識・エージェント基盤を構築する実装力 | [dgx_spark_code](https://github.com/nob-git-dev/dgx_spark_code) |
| **AI-native Prototyping** | AI ライブコーディングやプロンプト駆動開発で、低レイヤー・OS API・エージェントツールまで試作する探索力 | [vibe-whims](https://github.com/nob-git-dev/vibe-whims) |

## Quick Review Path

時間が限られている場合は、この順番で見てください。

### 5 minutes

1. この README の `Portfolio Map` を読む。
2. [claude-skills](https://github.com/nob-git-dev/claude-skills) の冒頭 `Portfolio Snapshot` を読む。
3. [dgx_spark_code](https://github.com/nob-git-dev/dgx_spark_code) のプロジェクト一覧を見る。

### 15 minutes

1. [claude-skills/sdlc-skills](https://github.com/nob-git-dev/claude-skills/tree/main/sdlc-skills) で Supervisor / SDLC / Hook の構造を見る。
2. [dgx_spark_code/vllm-nemotron-9b-nvfp4](https://github.com/nob-git-dev/dgx_spark_code/tree/main/vllm-nemotron-9b-nvfp4) で量子化とベンチマークを見る。
3. [vibe-whims](https://github.com/nob-git-dev/vibe-whims) で NES Binary Experiment のデモ導線を見る。

### 30 minutes

1. `claude-skills` の `sdlc-skills` と `learning-skills` を読み、AI 開発プロセスと自己改善パイプラインを見る。
2. `dgx_spark_code` の `aiagent-mission-ctrl`、`dgx-update-check`、`local-agent` を読み、ローカル AI 運用基盤を見る。
3. `vibe-whims` の `speech-tap` / `web-scraper` ブランチを読み、AI ネイティブな試作範囲を見る。
4. 非公開案件は [case-studies](case-studies/) の形式で匿名化して整理する。

## Portfolio Map

### 1. Agent Governance / Safety

**Flagship:** [claude-skills](https://github.com/nob-git-dev/claude-skills)

AI エージェントを単なるコード生成器としてではなく、仕様・設計・検証・安全ゲートを備えた開発実行基盤として扱うための Claude Code 拡張集です。

| 観点 | 内容 |
|---|---|
| **Problem** | AI エージェントは速く実装できるが、仕様確認・安全確認・レビュー・検証が抜け落ちやすい。 |
| **Approach** | Supervisor、SDLC オーケストレーター、PreToolUse Hook、TDD / review / security / deploy の品質ゲートを組み合わせる。 |
| **Evidence** | 12 個の専門スキル、4 サブエージェント、3 フック、SPEC.md 駆動ワークフロー、行動の憲法、設計判断ドキュメント。 |
| **What it demonstrates** | AI エージェント開発におけるプロセス設計、安全設計、人間承認ゲート、レビュー駆動の実装力。 |

代表的な見どころ:

- `Supervisor`: 開発タスク・質問・危険操作を最初に分類する常駐エージェント。
- `SPEC.md` 駆動: 仕様を唯一の根拠として、設計・実装・レビュー・デプロイを進める。
- `PreToolUse Hooks`: 危険な Bash / Write / Edit 操作を実行前に止める。
- `learning-skills`: プロジェクト完了後の学習を、候補化・提案・回帰検査・人間レビューに分ける。

### 2. Local AI Infrastructure

**Flagship:** [dgx_spark_code](https://github.com/nob-git-dev/dgx_spark_code)

NVIDIA DGX Spark / Grace Blackwell / ARM64 環境で、ローカル LLM 推論、NVFP4 量子化、音声認識、マルチエージェント管制を実装・検証する実機向けプロジェクト集です。

| 観点 | 内容 |
|---|---|
| **Problem** | DGX Spark のような新しい AI ワークステーションでは、ARM64、Blackwell、CUDA、vLLM、NVFP4、統合メモリの制約で既存手順がそのまま動かない。 |
| **Approach** | Docker / FastAPI / Redis / WebSocket / vLLM / ModelOpt を使い、実機制約に合わせてサービスを分解・検証する。 |
| **Evidence** | Nemotron 9B NVFP4 の BF16 比 2.3 倍高速・GPU メモリ効率 4.5 倍改善、29 エンドポイントの管制 API、副作用ゼロの更新確認スキル。 |
| **What it demonstrates** | ローカル AI インフラ、GPU メモリ制約、LLM serving、音声認識、マルチエージェント運用の実装力。 |

代表的な見どころ:

- `vllm-nemotron-9b-nvfp4`: NVFP4 量子化と実機ベンチマーク。
- `vllm-qwen122b-nvfp4`: Qwen3.5-122B MoE + NVFP4 + SM121 向け vLLM カスタムビルド。
- `aiagent-mission-ctrl`: 複数 Claude エージェントのアクティビティ宣言、Kanban、作業記録、インフラ監視を提供する REST / WebSocket API。
- `dgx-update-check`: DGX Spark のアップデート内容を read-only / sudo なし / 副作用ゼロで確認する安全設計。
- `local-agent`: Ollama と Docker サンドボックスを使った ReAct 型ローカルエージェント。

### 3. AI-native Prototyping

**Flagship:** [vibe-whims](https://github.com/nob-git-dev/vibe-whims)

AI ライブコーディングやプロンプト駆動開発で、通常の Web アプリに閉じない試作を行う実験リポジトリです。

| 観点 | 内容 |
|---|---|
| **Problem** | AI 支援開発は、低レイヤー、OS ネイティブ API、エージェント連携、セキュリティ制約のある実装にどこまで適用できるのか。 |
| **Approach** | 実験ごとに制約を明確化し、AI にプロトタイプ生成・設計補助・実装・テスト整備を担わせ、人間が受け入れ条件と検証観点を定義する。 |
| **Evidence** | ブラウザで遊べる NES emulator、Swift test suite、Web scraper のモックベーステストとセキュリティ設計。 |
| **What it demonstrates** | AI ネイティブな発想力、ライブコーディング適性、制約付きプロトタイピング、検証可能な実験設計。 |

代表的な見どころ:

- `main`: AI が注釈付き hex を直接書き、`.nes` ROM を生成する NES Binary Experiment。
- `speech-tap`: macOS の特定アプリ音声だけをオンデバイスでリアルタイム文字起こしする Swift メニューバーアプリ。
- `web-scraper`: URL + JSON Schema から構造化 JSON を抽出する Python パッケージと Hermes プラグイン。

## Capability Matrix

| 能力 | 証拠 |
|---|---|
| AI エージェント開発プロセス設計 | `claude-skills` の Supervisor / SDLC / Hook / learning pipeline |
| 仕様駆動開発 | SPEC.md を中心にしたフェーズ分離、受け入れ条件照合、固定要件の明文化 |
| 安全設計 | PreToolUse Hook、read-only skill、sudo なし、破壊的操作の事前ブロック |
| ローカル LLM インフラ | vLLM、Ollama、NVFP4、Docker Compose、GPU メモリ制約下のサービス設計 |
| マルチエージェント運用 | `aiagent-mission-ctrl` の activity / Kanban / journal / ADR / WebSocket |
| AI ライブコーディング | `vibe-whims` の NES / speech-tap / web-scraper 実験 |
| 検証可能性 | ベンチマーク、テスト、モック、制約事項、既知の制限の明示 |

## Public vs Private Work

公開リポジトリは、技術的な中身を直接確認できる証拠として使います。

非公開リポジトリや業務案件は、ソースコードではなく **匿名化ケーススタディ**として整理します。見る側に必要なのは、機密コードそのものではなく、次の情報です。

- どの課題を解いたか
- どの制約があったか
- AI エージェントをどう使ったか
- 人間がどこを判断したか
- どう検証したか
- 何が改善したか

雛形は [case-studies/TEMPLATE.md](case-studies/TEMPLATE.md) に置いています。

## Current State

このポートフォリオは、現時点では「公開成果物の入口」として整理しています。

今後追加すると効果が高いもの:

- 各プロジェクトの 1 分デモ GIF / 動画
- 非公開案件の匿名化ケーススタディ
- GitHub Profile README からこのリポジトリへの導線
- 代表プロジェクトごとのスクリーンショット
- `experiment` / `usable` / `operational` の成熟度ラベル

