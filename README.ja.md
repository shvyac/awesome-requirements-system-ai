# Awesome Requirements AI

[English](README.md) | 日本語

**全車両**または**全社ITシステム**レベルの最上位要求を**階層ツリー**で管理し、**開発完了後にツリー構造を更新し続ける**（実装後の同期、ベースライン、トレーサビリティ）ための、そして**AI（LLM、エージェント、MCP）を使ってそれを行う**ためのOSSキュレーションリストです。

⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。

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

- [doorstop-dev/doorstop](https://github.com/doorstop-dev/doorstop) ![GitHub stars](https://img.shields.io/github/stars/doorstop-dev/doorstop?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F10-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/doorstop-dev/doorstop?style=flat) - バージョン管理を使った要求管理。文書間の親子リンクでツリーを作る。
- [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) ![GitHub stars](https://img.shields.io/github/stars/strictdoc-project/strictdoc?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/strictdoc-project/strictdoc?style=flat) - 技術文書と要求管理。Web UIで階層を編集できる。
- [florath/rmtoo](https://github.com/florath/rmtoo) ![GitHub stars](https://img.shields.io/github/stars/florath/rmtoo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F07%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/florath/rmtoo?style=flat) - 無料のOSS要求管理ツール（Python）。要求をプレーンテキストで管理し、依存関係・トレーサビリティのチェックとLaTeX/PDF/HTML出力ができる。
- [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) ![GitHub stars](https://img.shields.io/github/stars/useblocks/sphinx-needs?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/useblocks/sphinx-needs?style=flat) - Sphinx上で要求（needs）を管理。ISO 26262系のプロジェクトで使われる。
- [bmw-software-engineering/trlc](https://github.com/bmw-software-engineering/trlc) ![GitHub stars](https://img.shields.io/github/stars/bmw-software-engineering/trlc?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bmw-software-engineering/trlc?style=flat) - BMW製の "Treat Requirements Like Code"。構造変更を静的にチェックできる。
- [duncan-m/auto-story-map](https://github.com/duncan-m/auto-story-map) ![GitHub stars](https://img.shields.io/github/stars/duncan-m/auto-story-map?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/duncan-m/auto-story-map?style=flat) - ユーザーストーリーマップ（アクティビティ・ステップ・ストーリーをリリース単位で分割）をスキーマ検証付きのYAMLファイルとしてGitで管理（TypeScript）。各ストーリーを関連するPR・コミット・タグ付きテストに紐付け、AIエージェントがマップを参照・検証・編集するためのCLIとMCPサーバーを提供する。

## 要求エディタ / GUI

- [sevendays/doorhole](https://github.com/sevendays/doorhole) ![GitHub stars](https://img.shields.io/github/stars/sevendays/doorhole?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sevendays/doorhole?style=flat) - Doorstop用のグラフィカルな要求エディタ。
- [shuart/ephemeris](https://github.com/shuart/ephemeris) ![GitHub stars](https://img.shields.io/github/stars/shuart/ephemeris?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2020%2F04%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/shuart/ephemeris?style=flat) - システムズエンジニアリングと要求管理のアプリ（JavaScript）。
- [osrmt/osrmt](https://github.com/osrmt/osrmt) ![GitHub stars](https://img.shields.io/github/stars/osrmt/osrmt?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2019%2F07%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/osrmt/osrmt?style=flat) - OSSの要求管理ツール（Java）。

## MBSE: 車両全体・システムモデル

- [dbinfrago/py-capellambse](https://github.com/dbinfrago/py-capellambse) ![GitHub stars](https://img.shields.io/github/stars/dbinfrago/py-capellambse?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F01%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/dbinfrago/py-capellambse?style=flat) - CapellaモデルをPythonからヘッドレスで操作。開発後の一括更新をスクリプト化できる。
- [Systems-Modeling/SysML-v2-Release](https://github.com/Systems-Modeling/SysML-v2-Release) ![GitHub stars](https://img.shields.io/github/stars/Systems-Modeling/SysML-v2-Release?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Systems-Modeling/SysML-v2-Release?style=flat) - SysML v2 仕様のリリース。
- [Systems-Modeling/SysML-v2-API-Services](https://github.com/Systems-Modeling/SysML-v2-API-Services) ![GitHub stars](https://img.shields.io/github/stars/Systems-Modeling/SysML-v2-API-Services?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Systems-Modeling/SysML-v2-API-Services?style=flat) - SysML v2 モデルの参照・更新用REST API。
- [Open-MBEE/exec-cameo-mdk](https://github.com/Open-MBEE/exec-cameo-mdk) ![GitHub stars](https://img.shields.io/github/stars/Open-MBEE/exec-cameo-mdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F10%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Open-MBEE/exec-cameo-mdk?style=flat) - Cameo用プラグイン。モデル同期（MMS）と文書生成。
- [gaphor/gaphor](https://github.com/gaphor/gaphor) ![GitHub stars](https://img.shields.io/github/stars/gaphor/gaphor?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gaphor/gaphor?style=flat) - 軽量なSysML/UMLモデリングツール。
- [eclipse-syson/syson](https://github.com/eclipse-syson/syson) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/eclipse-syson/syson?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/eclipse-syson/syson?style=flat) - Eclipse SysON: SysML v2 向けのオープンソースの Web ベースのグラフィカルモデラー（Obeo / Eclipse Foundation）。
- [Systems-Modeling/SysML-v2-Pilot-Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation) ![GitHub stars](https://img.shields.io/github/stars/Systems-Modeling/SysML-v2-Pilot-Implementation?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Systems-Modeling/SysML-v2-Pilot-Implementation?style=flat) - SysML v2 テキスト記法と可視化のパイロット実装（Eclipseプラグイン、Jupyterカーネル、PlantUML）。仕様リリースと月次で同期。
- [Open-MBEE/OpenSysML](https://github.com/Open-MBEE/OpenSysML) ![GitHub stars](https://img.shields.io/github/stars/Open-MBEE/OpenSysML?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Open-MBEE/OpenSysML?style=flat) - Go製のOSS SysML v2 / KerML 1.1 実行環境・開発キット。CLI、LSP、gRPC、Jupyterカーネル、MCPサーバー（sysml-mcp）を含む。
- [airbus/apollo-11-sysml-v2](https://github.com/airbus/apollo-11-sysml-v2) ![GitHub stars](https://img.shields.io/github/stars/airbus/apollo-11-sysml-v2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/airbus/apollo-11-sysml-v2?style=flat) - Airbusが公開したアポロ11号ミッション全体のSysML v2モデル。システム全体モデルの実例。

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

- [dechernov-stack/reqpilot-sc](https://github.com/dechernov-stack/reqpilot-sc) ![GitHub stars](https://img.shields.io/github/stars/dechernov-stack/reqpilot-sc?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dechernov-stack/reqpilot-sc?style=flat) - StrictDoc 0.29.0 -> ReqIF 1.0 -> Capella 7.1.0（Requirements Viewpoint 0.14.0）の相互運用パイロット。v1/v2のReqIFスナップショットとUIDによる比較を含む。
- [dechernov-stack/reqpilot-workbench](https://github.com/dechernov-stack/reqpilot-workbench) ![GitHub stars](https://img.shields.io/github/stars/dechernov-stack/reqpilot-workbench?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/dechernov-stack/reqpilot-workbench?style=flat) - StrictDocとCapellaの上に載るローカルWebワークベンチ。要求のCRUD、アーキテクチャツリー、トレーサビリティグラフ、カバレッジ行列、影響分析。

**パイロットが報告している制限事項**

- 実機のCapellaでのインポートテストは、どちらのパイロットでも**未実施**（ビルド環境にCapellaのGUIとモデルがなく、フィクスチャのみを使用）。
- StrictDoc 0.29.0 のReqIFネイティブ出力で、キリル文字が `\uXXXX` のまま書き出される問題が報告されている。日本語などの非ASCII文字も、インポート前に確認が必要な可能性がある（日本語では未検証）。
- StrictDoc 0.29.0 と capellambse 0.8.0 は互換性のない `python-datauri` を要求するため、ワークベンチは仮想環境を2つに分けている。

## EA: 全社ITシステム

- [finos/waltz](https://github.com/finos/waltz) ![GitHub stars](https://img.shields.io/github/stars/finos/waltz?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/finos/waltz?style=flat) - 企業情報サービス。アプリ、データ、組織の関係を管理する。
- [vincentmakes/turbo-ea](https://github.com/vincentmakes/turbo-ea) ![GitHub stars](https://img.shields.io/github/stars/vincentmakes/turbo-ea?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/vincentmakes/turbo-ea?style=flat) - エンタープライズアーキテクチャ管理ソリューション。
- [ModelioOpenSource/Modelio](https://github.com/ModelioOpenSource/Modelio) ![GitHub stars](https://img.shields.io/github/stars/ModelioOpenSource/Modelio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ModelioOpenSource/Modelio?style=flat) - ArchiMate、TOGAF、UML、BPMNに対応するモデリングツール。
- [tractorjuice/arc-kit](https://github.com/tractorjuice/arc-kit) ![GitHub stars](https://img.shields.io/github/stars/tractorjuice/arc-kit?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/tractorjuice/arc-kit?style=flat) - AIコーディングアシスタントで要求とトレーサビリティ付きのアーキテクチャガバナンスを回す。

## トレーサビリティ

- [itsallcode/openfasttrace](https://github.com/itsallcode/openfasttrace) ![GitHub stars](https://img.shields.io/github/stars/itsallcode/openfasttrace?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/itsallcode/openfasttrace?style=flat) - 要求トレーシングスイート。
- [goeb/reqflow](https://github.com/goeb/reqflow) ![GitHub stars](https://img.shields.io/github/stars/goeb/reqflow?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2019%2F03%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/goeb/reqflow?style=flat) - 要求トレーサビリティツール（C++）。
- [elisa-tech/BASIL](https://github.com/elisa-tech/BASIL) ![GitHub stars](https://img.shields.io/github/stars/elisa-tech/BASIL?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/elisa-tech/BASIL?style=flat) - 要求のトレーサビリティを持つソフトウェア品質管理ツール。
- [reqstool/reqstool-client](https://github.com/reqstool/reqstool-client) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/reqstool/reqstool-client?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/reqstool/reqstool-client?style=flat) - 要求とそのソフトウェア検証ケース（テスト）・結果を管理。AI エージェントが要求とトレーサビリティ状況を照会できる MCP サーバーを備える。

## 商用ツールとGitHub上の連携リポジトリ

以下のツールは商用（OSSではない）ため、本体はメインのエントリには載せていません。GitHubで見つかった連携用リポジトリだけを載せています。IBM DOORS Next、ReqView、Cradle は、確認できる公式リポジトリがありませんでした。

- [valispace/ValispacePythonAPI](https://github.com/valispace/ValispacePythonAPI) ![GitHub stars](https://img.shields.io/github/stars/valispace/ValispacePythonAPI?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/valispace/ValispacePythonAPI?style=flat) - Valispace（要求・システムズエンジニアリング）のPython API。
- [valispace/ValispaceExcelPlugin](https://github.com/valispace/ValispaceExcelPlugin) ![GitHub stars](https://img.shields.io/github/stars/valispace/ValispaceExcelPlugin?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F10%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/valispace/ValispaceExcelPlugin?style=flat) - ValispaceのExcelプラグイン。
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![GitHub stars](https://img.shields.io/github/stars/Kio-pon/innoslate-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Kio-pon/innoslate-mcp?style=flat) - ログイン済みのブラウザ経由で、AIアシスタントがInnoslateのプロジェクトを読み書きするMCPサーバー（非公式、初期段階）。
- [FrancoisMalan/innoslate-xml-parser](https://github.com/FrancoisMalan/innoslate-xml-parser) ![GitHub stars](https://img.shields.io/github/stars/FrancoisMalan/innoslate-xml-parser?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/FrancoisMalan/innoslate-xml-parser?style=flat) - InnoslateのエクスポートXMLを解析してカスタムCSVにする（古い、2019年）。

## AI × 要求

以下の多くは新しくstarの少ないプロジェクトです。利用前に成熟度を確認してください。説明は各リポジトリのGitHub上の説明文に基づきます。

### エージェントスキルと仕様駆動開発

- [Agile-V/agile_v_skills](https://github.com/Agile-V/agile_v_skills) ![GitHub stars](https://img.shields.io/github/stars/Agile-V/agile_v_skills?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Agile-V/agile_v_skills?style=flat) - トレーサブルな要求、独立した検証、人による承認ゲート、監査可能なAI支援エンジニアリングのためのエージェントスキル（Claude Code、Cursor、VS Code、GitHub Copilot対応）。
- [sudokar/openspec-plus](https://github.com/sudokar/openspec-plus) ![GitHub stars](https://img.shields.io/github/stars/sudokar/openspec-plus?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sudokar/openspec-plus?style=flat) - OpenSpecの仕様駆動開発を拡張するエージェントスキル。探索、要求、設計判断、実行計画を支援。
- [FredAntB/Spec-Driven-Development](https://github.com/FredAntB/Spec-Driven-Development) ![GitHub stars](https://img.shields.io/github/stars/FredAntB/Spec-Driven-Development?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/FredAntB/Spec-Driven-Development?style=flat) - コードの前に requirements.md、design.md、tasks.md を生成し、複数のAIコーディングツール用の設定ファイルも作るClaudeスキル。
- [agent-ix/quoin](https://github.com/agent-ix/quoin) ![GitHub stars](https://img.shields.io/github/stars/agent-ix/quoin?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/agent-ix/quoin?style=flat) - Claude Code向けの仕様駆動開発。検証済みのISO/IEC/IEEE 29148準拠の仕様を作成。
- [muchengracedriver/awesome-requirements-writer](https://github.com/muchengracedriver/awesome-requirements-writer) ![GitHub stars](https://img.shields.io/github/stars/muchengracedriver/awesome-requirements-writer?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/muchengracedriver/awesome-requirements-writer?style=flat) - エンジニアリングの意図を、設計・レビュー・検証・追跡できる要求に変換。不足入力は閾値を作り出さずに指摘する。
- [kj648/requirement-clarifier](https://github.com/kj648/requirement-clarifier) ![GitHub stars](https://img.shields.io/github/stars/kj648/requirement-clarifier?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kj648/requirement-clarifier?style=flat) - あいまいな要求を、検証済みでトレース可能な仕様に変えるAIコーディングエージェント向けワークフロー。

### LLMによる分析・トレーサビリティ・変更影響

- [saima-imran/safe-trace-ai](https://github.com/saima-imran/safe-trace-ai) ![GitHub stars](https://img.shields.io/github/stars/saima-imran/safe-trace-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/saima-imran/safe-trace-ai?style=flat) - 安全要求の変更影響分析、トレーサビリティ、検証証拠レビューをAIで支援する研究プロトタイプ（Ollama、Streamlit）。
- [rtmx-ai/rtmx](https://github.com/rtmx-ai/rtmx) ![GitHub stars](https://img.shields.io/github/stars/rtmx-ai/rtmx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rtmx-ai/rtmx?style=flat) - エージェント型AIツールと連携したクローズドループ開発のための要求トレーサビリティマトリクス（Go製CLI、MCP対応）。
- [rioffe/speccheck](https://github.com/rioffe/speccheck) ![GitHub stars](https://img.shields.io/github/stars/rioffe/speccheck?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rioffe/speccheck?style=flat) - SPEC.md が宣言する各IDについて、コードとテストでの参照箇所を探し、証拠付きで1IDにつき1ステータスを報告。オプションで判定を下げる方向だけのLLM判定。
- [ahmedsalem84/Req-RAG-LLM](https://github.com/ahmedsalem84/Req-RAG-LLM) ![GitHub stars](https://img.shields.io/github/stars/ahmedsalem84/Req-RAG-LLM?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ahmedsalem84/Req-RAG-LLM?style=flat) - RAG強化LLMに知識グラフの構築とトレーサビリティ最適化を組み合わせた要求工学。
- [boxdate/ReqPipeline](https://github.com/boxdate/ReqPipeline) ![GitHub stars](https://img.shields.io/github/stars/boxdate/ReqPipeline?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/boxdate/ReqPipeline?style=flat) - USDMとローカルLLM（Ollama）による要求工学パイプライン。

### 要求ツール向けMCPサーバー

- [XORwell/jama-cli](https://github.com/XORwell/jama-cli) ![GitHub stars](https://img.shields.io/github/stars/XORwell/jama-cli?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/XORwell/jama-cli?style=flat) - Jama要求管理のCLI。AIアシスタント向けにMCPサーバーにも対応。
- [arthurfantaci/requirements-advisor](https://github.com/arthurfantaci/requirements-advisor) ![GitHub stars](https://img.shields.io/github/stars/arthurfantaci/requirements-advisor?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/arthurfantaci/requirements-advisor?style=flat) - 要求管理のベストプラクティスを助言するMCPサーバー。
- [aminfara/matrix](https://github.com/aminfara/matrix) ![GitHub stars](https://img.shields.io/github/stars/aminfara/matrix?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/aminfara/matrix?style=flat) - マルチエージェント・マルチセッション作業向けの、ローカルでプロジェクト単位の要求管理MCPサーバー。
- [Kio-pon/innoslate-mcp](https://github.com/Kio-pon/innoslate-mcp) ![GitHub stars](https://img.shields.io/github/stars/Kio-pon/innoslate-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Kio-pon/innoslate-mcp?style=flat) - Innoslate向けMCPサーバー（上の商用ツールのセクション参照）。

### LLMエージェントによるMBSE

- [cosmindxu/mbse-workflow](https://github.com/cosmindxu/mbse-workflow) ![GitHub stars](https://img.shields.io/github/stars/cosmindxu/mbse-workflow?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/cosmindxu/mbse-workflow?style=flat) - 階層化されたSysML風モデルを作成し、各ステップをSysproseのチェックで関門にするLLMエージェントのワークフロー。

### AIシステム自体の要求

- [responsibleai/ASSERT](https://github.com/responsibleai/ASSERT) ![GitHub stars](https://img.shields.io/github/stars/responsibleai/ASSERT?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/responsibleai/ASSERT?style=flat) - AIエージェントとLLMアプリ向けの要求駆動の評価ハーネス。要求から振る舞い別のテストケースを生成。
- [ybeven/4D-ARE](https://github.com/ybeven/4D-ARE) ![GitHub stars](https://img.shields.io/github/stars/ybeven/4D-ARE?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ybeven/4D-ARE?style=flat) - LLMエージェント向けの、帰属（attribution）駆動の要求工学フレームワーク。

### AI支援による更新ループの案（ツールではなくワークフローの提案）

1. 開発後に、変更点（差分、実装後のモデル、テスト結果）を集める。
2. LLMが要求ツリーとトレースリンクの変更案を、変更影響分析つきで提案する。
3. 人がレビューして承認する。ツリーはGit管理（`.sdoc` / Doorstop）にして、変更をレビュー可能な差分にする。
4. ReqIFを再エクスポートし、トレーサビリティを再チェックする。

## 関連リスト

- [jgsystemsconsulting/awesome-requirements-engineering](https://github.com/jgsystemsconsulting/awesome-requirements-engineering) ![GitHub stars](https://img.shields.io/github/stars/jgsystemsconsulting/awesome-requirements-engineering?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jgsystemsconsulting/awesome-requirements-engineering?style=flat) - 要求工学のリソース集（標準、手法、交換フォーマット、ツール、書籍、コミュニティ）。
- [ishandutta2007/Awesome-Engineering-Requirements-Management](https://github.com/ishandutta2007/Awesome-Engineering-Requirements-Management) ![GitHub stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Engineering-Requirements-Management?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Engineering-Requirements-Management?style=flat) - OSSの工学向け要求管理ツール集。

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

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
