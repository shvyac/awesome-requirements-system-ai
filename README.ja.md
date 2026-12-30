# Awesome Requirements AI

[English](README.md) | 日本語

**全車両**または**全社ITシステム**レベルの最上位要求を**階層ツリー**で管理し、**開発完了後にツリー構造を更新し続ける**（実装後の同期、ベースライン、トレーサビリティ）ための、そして**AI（LLM、エージェント、MCP）を使ってそれを行う**ためのOSSキュレーションリストです。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [コードとしての要求管理（テキスト + Git）](#コードとしての要求管理テキスト--git)
- [要求エディタ / GUI](#要求エディタ--gui)
- [MBSE: 車両全体・システムモデル](#mbse-車両全体システムモデル)
- [Capella と StrictDoc の連携](#capella-と-strictdoc-の連携)
- [EA: 全社ITシステム](#ea-全社itシステム)
- [トレーサビリティ](#トレーサビリティ)
- [商用ツールとGitHub上の連携リポジトリ](#商用ツールとgithub上の連携リポジトリ)
- [AI × 要求](#ai--要求)
- [関連リスト](#関連リスト)
- [おすすめの組み合わせ](#おすすめの組み合わせ)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## コードとしての要求管理（テキスト + Git）

- [doorstop-dev/doorstop](https://github.com/doorstop-dev/doorstop) ![](https://shvyac.github.io/b/doorstop-dev/doorstop.svg) - バージョン管理を使った要求管理。文書間の親子リンクでツリーを作る。
- [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) ![](https://shvyac.github.io/b/strictdoc-project/strictdoc.svg) - 技術文書と要求管理。Web UIで階層を編集できる。
- [florath/rmtoo](https://github.com/florath/rmtoo) ![](https://shvyac.github.io/b/florath/rmtoo.svg) - 無料のOSS要求管理ツール（Python）。要求をプレーンテキストで管理し、依存関係・トレーサビリティのチェックとLaTeX/PDF/HTML出力ができる。
- [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) ![](https://shvyac.github.io/b/useblocks/sphinx-needs.svg) - Sphinx上で要求（needs）を管理。ISO 26262系のプロジェクトで使われる。
- [bmw-software-engineering/trlc](https://github.com/bmw-software-engineering/trlc) ![](https://shvyac.github.io/b/bmw-software-engineering/trlc.svg) - BMW製の "Treat Requirements Like Code"。構造変更を静的にチェックできる。
- [duncan-m/auto-story-map](https://github.com/duncan-m/auto-story-map) ![](https://shvyac.github.io/b/duncan-m/auto-story-map.svg) - ユーザーストーリーマップ（アクティビティ・ステップ・ストーリーをリリース単位で分割）をスキーマ検証付きのYAMLファイルとしてGitで管理（TypeScript）。各ストーリーを関連するPR・コミット・タグ付きテストに紐付け、AIエージェントがマップを参照・検証・編集するためのCLIとMCPサーバーを提供する。

## 要求エディタ / GUI

- [sevendays/doorhole](https://github.com/sevendays/doorhole) ![](https://shvyac.github.io/b/sevendays/doorhole.svg) - Doorstop用のグラフィカルな要求エディタ。
- [shuart/ephemeris](https://github.com/shuart/ephemeris) ![](https://shvyac.github.io/b/shuart/ephemeris.svg) - システムズエンジニアリングと要求管理のアプリ（JavaScript）。
- [osrmt/osrmt](https://github.com/osrmt/osrmt) ![](https://shvyac.github.io/b/osrmt/osrmt.svg) - OSSの要求管理ツール（Java）。

## MBSE: 車両全体・システムモデル

- [dbinfrago/py-capellambse](https://github.com/dbinfrago/py-capellambse) ![](https://shvyac.github.io/b/dbinfrago/py-capellambse.svg) - CapellaモデルをPythonからヘッドレスで操作。開発後の一括更新をスクリプト化できる。
- [Systems-Modeling/SysML-v2-Release](https://github.com/Systems-Modeling/SysML-v2-Release) ![](https://shvyac.github.io/b/Systems-Modeling/SysML-v2-Release.svg) - SysML v2 仕様のリリース。
- [Systems-Modeling/SysML-v2-API-Services](https://github.com/Systems-Modeling/SysML-v2-API-Services) ![](https://shvyac.github.io/b/Systems-Modeling/SysML-v2-API-Services.svg) - SysML v2 モデルの参照・更新用REST API。
- [Open-MBEE/exec-cameo-mdk](https://github.com/Open-MBEE/exec-cameo-mdk) ![](https://shvyac.github.io/b/Open-MBEE/exec-cameo-mdk.svg) - Cameo用プラグイン。モデル同期（MMS）と文書生成。
- [gaphor/gaphor](https://github.com/gaphor/gaphor) ![](https://shvyac.github.io/b/gaphor/gaphor.svg) - 軽量なSysML/UMLモデリングツール。
- [eclipse-syson/syson](https://github.com/eclipse-syson/syson) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/eclipse-syson/syson.svg) - Eclipse SysON: SysML v2 向けのオープンソースの Web ベースのグラフィカルモデラー（Obeo / Eclipse Foundation）。
- [Systems-Modeling/SysML-v2-Pilot-Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation) ![](https://shvyac.github.io/b/Systems-Modeling/SysML-v2-Pilot-Implementation.svg) - SysML v2 テキスト記法と可視化のパイロット実装（Eclipseプラグイン、Jupyterカーネル、PlantUML）。仕様リリースと月次で同期。
- [Open-MBEE/OpenSysML](https://github.com/Open-MBEE/OpenSysML) ![](https://shvyac.github.io/b/Open-MBEE/OpenSysML.svg) - Go製のOSS SysML v2 / KerML 1.1 実行環境・開発キット。CLI、LSP、gRPC、Jupyterカーネル、MCPサーバー（sysml-mcp）を含む。
- [airbus/apollo-11-sysml-v2](https://github.com/airbus/apollo-11-sysml-v2) ![](https://shvyac.github.io/b/airbus/apollo-11-sysml-v2.svg) - Airbusが公開したアポロ11号ミッション全体のSysML v2モデル。システム全体モデルの実例。

## Capella と StrictDoc の連携

要求ツリー（StrictDoc）とシステムアーキテクチャモデル（Eclipse Capella）をつなぐ方法です。

**連携パターン（下記パイロットで示されているもの）**

```text
StrictDoc（.sdoc、正本の要求、Git管理）
   -> ReqIF 1.0 エクスポート（StrictDoc標準機能）
   -> Eclipse Capella + Requirements Viewpoint（ReqIFを手動インポート / Diff-Merge）

要求 <-> アーキテクチャのリンク: 両ツールの外側の trace-links.yaml で管理（MIDとUUIDで対応付け）
Capellaモデルの読み取り: py-capellambse（読み取り専用）
```

- 要求ツリーは `.sdoc` を唯一の正本とし、変更のたびにReqIFを再エクスポートする。
- 交換データをバージョン管理（例: Gitタグ `v1` / `v2`）し、`SPEC-OBJECT/@IDENTIFIER`（UID）でReqIFスナップショットを比較して差分を把握する。
- 要求側からCapellaのファイルへは書き込まず、モデルの読み取りはpy-capellambse経由で行う。

**パイロットリポジトリ（初期段階、執筆時点でstar 0）**

- [dechernov-stack/reqpilot-sc](https://github.com/dechernov-stack/reqpilot-sc) ![](https://shvyac.github.io/b/dechernov-stack/reqpilot-sc.svg) - StrictDoc 0.29.0 -> ReqIF 1.0 -> Capella 7.1.0（Requirements Viewpoint 0.14.0）の相互運用パイロット。v1/v2のReqIFスナップショットとUIDによる比較を含む。
- [dechernov-stack/reqpilot-workbench](https://github.com/dechernov-stack/reqpilot-workbench) ![](https://shvyac.github.io/b/dechernov-stack/reqpilot-workbench.svg) - StrictDocとCapellaの上に載るローカルWebワークベンチ。要求のCRUD、アーキテクチャツリー、トレーサビリティグラフ、カバレッジ行列、影響分析。

**パイロットが報告している制限事項**

- 実機のCapellaでのインポートテストは、どちらのパイロットでも**未実施**（ビルド環境にCapellaのGUIとモデルがなく、フィクスチャのみを使用）。
- StrictDoc 0.29.0 のReqIFネイティブ出力で、キリル文字が `\uXXXX` のまま書き出される問題が報告されている。日本語などの非ASCII文字も、インポート前に確認が必要な可能性がある（日本語では未検証）。
- StrictDoc 0.29.0 と capellambse 0.8.0 は互換性のない `python-datauri` を要求するため、ワークベンチは仮想環境を2つに分けている。

## EA: 全社ITシステム

- [finos/waltz](https://github.com/finos/waltz) ![](https://shvyac.github.io/b/finos/waltz.svg) - 企業情報サービス。アプリ、データ、組織の関係を管理する。
- [vincentmakes/turbo-ea](https://github.com/vincentmakes/turbo-ea) ![](https://shvyac.github.io/b/vincentmakes/turbo-ea.svg) - エンタープライズアーキテクチャ管理ソリューション。
- [ModelioOpenSource/Modelio](https://github.com/ModelioOpenSource/Modelio) ![](https://shvyac.github.io/b/ModelioOpenSource/Modelio.svg) - ArchiMate、TOGAF、UML、BPMNに対応するモデリングツール。
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) ![](https://shvyac.github.io/b/tractorjuice/arc-kit.svg) - AIコーディングアシスタントで要求とトレーサビリティ付きのアーキテクチャガバナンスを回す。

## トレーサビリティ

- [itsallcode/openfasttrace](https://github.com/itsallcode/openfasttrace) ![](https://shvyac.github.io/b/itsallcode/openfasttrace.svg) - 要求トレーシングスイート。
- [goeb/reqflow](https://github.com/goeb/reqflow) ![](https://shvyac.github.io/b/goeb/reqflow.svg) - 要求トレーサビリティツール（C++）。
- [elisa-tech/BASIL](https://github.com/elisa-tech/BASIL) ![](https://shvyac.github.io/b/elisa-tech/BASIL.svg) - 要求のトレーサビリティを持つソフトウェア品質管理ツール。
- [reqstool/reqstool-client](https://github.com/reqstool/reqstool-client) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/reqstool/reqstool-client.svg) - 要求とそのソフトウェア検証ケース（テスト）・結果を管理。AI エージェントが要求とトレーサビリティ状況を照会できる MCP サーバーを備える。

## 商用ツールとGitHub上の連携リポジトリ

以下のツールは商用（OSSではない）ため、本体はメインのエントリには載せていません。GitHubで見つかった連携用リポジトリだけを載せています。IBM DOORS Next、ReqView、Cradle は、確認できる公式リポジトリがありませんでした。

- [valispace/ValispacePythonAPI](https://github.com/valispace/ValispacePythonAPI) ![](https://shvyac.github.io/b/valispace/ValispacePythonAPI.svg) - Valispace（要求・システムズエンジニアリング）のPython API。
- [valispace/ValispaceExcelPlugin](https://github.com/valispace/ValispaceExcelPlugin) ![](https://shvyac.github.io/b/valispace/ValispaceExcelPlugin.svg) - ValispaceのExcelプラグイン。
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![](https://shvyac.github.io/b/Kio-pon/innoslate-mcp.svg) - ログイン済みのブラウザ経由で、AIアシスタントがInnoslateのプロジェクトを読み書きするMCPサーバー（非公式、初期段階）。
- [FrancoisMalan/innoslate-xml-parser](https://github.com/FrancoisMalan/innoslate-xml-parser) ![](https://shvyac.github.io/b/FrancoisMalan/innoslate-xml-parser.svg) - InnoslateのエクスポートXMLを解析してカスタムCSVにする（古い、2019年）。

## AI × 要求

以下の多くは新しくstarの少ないプロジェクトです。利用前に成熟度を確認してください。説明は各リポジトリのGitHub上の説明文に基づきます。

### エージェントスキルと仕様駆動開発

- [Agile-V/agile_v_skills](https://github.com/Agile-V/agile_v_skills) ![](https://shvyac.github.io/b/Agile-V/agile_v_skills.svg) - トレーサブルな要求、独立した検証、人による承認ゲート、監査可能なAI支援エンジニアリングのためのエージェントスキル（Claude Code、Cursor、VS Code、GitHub Copilot対応）。
- [sudokar/openspec-plus](https://github.com/sudokar/openspec-plus) ![](https://shvyac.github.io/b/sudokar/openspec-plus.svg) - OpenSpecの仕様駆動開発を拡張するエージェントスキル。探索、要求、設計判断、実行計画を支援。
- [FredAntB/Spec-Driven-Development](https://github.com/FredAntB/Spec-Driven-Development) ![](https://shvyac.github.io/b/FredAntB/Spec-Driven-Development.svg) - コードの前に requirements.md、design.md、tasks.md を生成し、複数のAIコーディングツール用の設定ファイルも作るClaudeスキル。
- [agent-ix/quoin](https://github.com/agent-ix/quoin) ![](https://shvyac.github.io/b/agent-ix/quoin.svg) - Claude Code向けの仕様駆動開発。検証済みのISO/IEC/IEEE 29148準拠の仕様を作成。
- [muchengracedriver/awesome-requirements-writer](https://github.com/muchengracedriver/awesome-requirements-writer) ![](https://shvyac.github.io/b/muchengracedriver/awesome-requirements-writer.svg) - エンジニアリングの意図を、設計・レビュー・検証・追跡できる要求に変換。不足入力は閾値を作り出さずに指摘する。
- [kj648/requirement-clarifier](https://github.com/kj648/requirement-clarifier) ![](https://shvyac.github.io/b/kj648/requirement-clarifier.svg) - あいまいな要求を、検証済みでトレース可能な仕様に変えるAIコーディングエージェント向けワークフロー。

### LLMによる分析・トレーサビリティ・変更影響

- [saima-imran/safe-trace-ai](https://github.com/saima-imran/safe-trace-ai) ![](https://shvyac.github.io/b/saima-imran/safe-trace-ai.svg) - 安全要求の変更影響分析、トレーサビリティ、検証証拠レビューをAIで支援する研究プロトタイプ（Ollama、Streamlit）。
- [rtmx-ai/rtmx](https://github.com/rtmx-ai/rtmx) ![](https://shvyac.github.io/b/rtmx-ai/rtmx.svg) - エージェント型AIツールと連携したクローズドループ開発のための要求トレーサビリティマトリクス（Go製CLI、MCP対応）。
- [rioffe/speccheck](https://github.com/rioffe/speccheck) ![](https://shvyac.github.io/b/rioffe/speccheck.svg) - SPEC.md が宣言する各IDについて、コードとテストでの参照箇所を探し、証拠付きで1IDにつき1ステータスを報告。オプションで判定を下げる方向だけのLLM判定。
- [ahmedsalem84/Req-RAG-LLM](https://github.com/ahmedsalem84/Req-RAG-LLM) ![](https://shvyac.github.io/b/ahmedsalem84/Req-RAG-LLM.svg) - RAG強化LLMに知識グラフの構築とトレーサビリティ最適化を組み合わせた要求工学。
- [boxdate/ReqPipeline](https://github.com/boxdate/ReqPipeline) ![](https://shvyac.github.io/b/boxdate/ReqPipeline.svg) - USDMとローカルLLM（Ollama）による要求工学パイプライン。

### 要求ツール向けMCPサーバー

- [XORwell/jama-cli](https://github.com/XORwell/jama-cli) ![](https://shvyac.github.io/b/XORwell/jama-cli.svg) - Jama要求管理のCLI。AIアシスタント向けにMCPサーバーにも対応。
- [arthurfantaci/requirements-advisor](https://github.com/arthurfantaci/requirements-advisor) ![](https://shvyac.github.io/b/arthurfantaci/requirements-advisor.svg) - 要求管理のベストプラクティスを助言するMCPサーバー。
- [aminfara/matrix](https://github.com/aminfara/matrix) ![](https://shvyac.github.io/b/aminfara/matrix.svg) - マルチエージェント・マルチセッション作業向けの、ローカルでプロジェクト単位の要求管理MCPサーバー。
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![](https://shvyac.github.io/b/Kio-pon/innoslate-mcp.svg) - Innoslate向けMCPサーバー（上の商用ツールのセクション参照）。

### LLMエージェントによるMBSE

- [cosmindxu/mbse-workflow](https://github.com/cosmindxu/mbse-workflow) ![](https://shvyac.github.io/b/cosmindxu/mbse-workflow.svg) - 階層化されたSysML風モデルを作成し、各ステップをSysproseのチェックで関門にするLLMエージェントのワークフロー。

### AIシステム自体の要求

- [responsibleai/ASSERT](https://github.com/responsibleai/ASSERT) ![](https://shvyac.github.io/b/responsibleai/ASSERT.svg) - AIエージェントとLLMアプリ向けの要求駆動の評価ハーネス。要求から振る舞い別のテストケースを生成。
- [ybeven/4D-ARE](https://github.com/ybeven/4D-ARE) ![](https://shvyac.github.io/b/ybeven/4D-ARE.svg) - LLMエージェント向けの、帰属（attribution）駆動の要求工学フレームワーク。

### AI支援による更新ループの案（ツールではなくワークフローの提案）

1. 開発後に、変更点（差分、実装後のモデル、テスト結果）を集める。
2. LLMが要求ツリーとトレースリンクの変更案を、変更影響分析つきで提案する。
3. 人がレビューして承認する。ツリーはGit管理（`.sdoc` / Doorstop）にして、変更をレビュー可能な差分にする。
4. ReqIFを再エクスポートし、トレーサビリティを再チェックする。

## 関連リスト

- [jgsystemsconsulting/awesome-requirements-engineering](https://github.com/jgsystemsconsulting/awesome-requirements-engineering) ![](https://shvyac.github.io/b/jgsystemsconsulting/awesome-requirements-engineering.svg) - 要求工学のリソース集（標準、手法、交換フォーマット、ツール、書籍、コミュニティ）。
- [ishandutta2007/Awesome-Engineering-Requirements-Management](https://github.com/ishandutta2007/Awesome-Engineering-Requirements-Management) ![](https://shvyac.github.io/b/ishandutta2007/Awesome-Engineering-Requirements-Management.svg) - OSSの工学向け要求管理ツール集。

## おすすめの組み合わせ

| 対象 | 最上位モデル | 要求ツリー | 開発後の更新 |
|---|---|---|---|
| 車両全体 | Capella または SysML v2 | StrictDoc / Doorstop | py-capellambse / SysML v2 API でスクリプト更新。Capella と StrictDoc は ReqIF で連携（上記参照） |
| 全社ITシステム | waltz / turbo-ea | StrictDoc | Gitでベースラインを再同期し、OpenFastTraceで追跡 |
| どちらもAI併用 | 上記と同じ | 上記と同じ | LLMがツリー変更と影響を提案し、人がGitで承認（AIセクション参照） |

## コントリビュート

プルリクエスト歓迎です。1行に1エントリ、短い説明を付けて追加してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
