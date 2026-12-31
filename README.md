# cpp-ai-harness

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![C++](https://img.shields.io/badge/C%2B%2B-17%2B-blue.svg)
![GitHub Copilot](https://img.shields.io/badge/GitHub-Copilot-black.svg)
![Status](https://img.shields.io/badge/Status-Under%20Development-orange.svg)

**AI-driven development harness for embedded C++ applications using GitHub Copilot.**

GitHub Copilot を使った組み込みC++開発向けのAI駆動開発ハーネスです。  
要件定義から設計、実装、コードレビュー、テストまでをV字モデルに沿って進めるための Instructions、Skills、Agents、Hooks をまとめています。

> 本プロジェクトは現在開発中です。組み込みC++開発向けのハーネスを中心に整備しており、汎用C++や Computer Vision への拡張は今後を予定しています。

## Overview / 概要

コード生成だけでなく、要件定義からテストまでの開発工程全体を支援するためのハーネスです。

本プロジェクトでは以下の方針を採っています。

- V字モデルに基づく要件・設計・テストの対応付け
- 設計ドキュメントと実装の整合性維持
- 各工程での人間による確認と承認
- 専門エージェントによるコードレビューとテストの反復
- Dev Container を用いた PC 上の開発・テスト環境の再現性確保
- 検証済み項目と未検証項目の明確な区別

## Features / 特徴

| 機能                  | 概要                                               |
| --------------------- | -------------------------------------------------- |
| Instructions          | プロジェクト共通の開発ルールと制約の定義           |
| Skills                | 要件定義・設計・実装・レビュー・テストの手順を定義 |
| Agents                | 専門エージェントによるレビューとテストの支援       |
| Hooks                 | ファイル編集後の自動チェック                       |
| Harness Configuration | プロジェクト固有の開発環境・制約の管理             |
| V-model               | 要件・設計と各テストレベルの対応付け               |
| Review Loop           | コードレビューと修正の反復                         |
| Test Loop             | テストコードの生成・実行・修正                     |
| Dev Container         | C++・Python開発環境のコンテナ化                    |

## Development Workflow / 開発プロセス

### V字モデル

```mermaid
block-beta
    columns 7
    REQ["要件定義"] space:5 ST["総合テスト"]
    space:7
    space BD["基本設計"] space:3 IT["結合テスト"] space
    space:7
    space:2 DD["詳細設計"] space UT["単体テスト"] space:2
    space:7
    space:2 IMPL["実装・コードレビュー"]:3 space:2

    REQ --> BD
    BD --> DD
    DD --> IMPL
    IMPL --> UT
    UT --> IT
    IT --> ST

    REQ -. "検証" .- ST
    BD -. "検証" .- IT
    DD -. "検証" .- UT

    classDef design fill:#1c2333,stroke:#3b82f6,stroke-width:2px,color:#ffffff
    classDef test fill:#162625,stroke:#0d9488,stroke-width:2px,color:#ffffff
    classDef impl fill:#232529,stroke:#64748b,stroke-width:2px,color:#ffffff
    class REQ,BD,DD design
    class ST,IT,UT test
    class IMPL impl
```

| 開発工程 | 対応するテスト |
| -------- | -------------- |
| 要件定義 | 総合テスト     |
| 基本設計 | 結合テスト     |
| 詳細設計 | 単体テスト     |

各工程では人間による確認と承認を行い、承認前に次の工程へ進みません。

### Code Review Loop

以下の4つの観点から、専門エージェントが並列でコードレビューを行います。

- Correctness：正当性
- Security：セキュリティ
- Performance：性能
- Maintainability：保守性

指摘に基づいてコードを修正し、再レビューを行います。自動修正は最大3回までとし、残った問題は人間に判断を求めます。

### Test Loop

単体・結合・総合テストの仕様書を作成し、人間の承認後にテストコードを生成・実行します。

テスト失敗時は原因を以下のように分類します。

| 分類 | 内容                 |
| ---- | -------------------- |
| T    | テスト側の問題       |
| I    | 実装側の不具合の疑い |
| E    | 開発・実行環境の問題 |

テスト側の問題（T）のみを自動修正の対象とし、実装側（I）や環境側（E）の問題は人間に報告して停止します。

テストを通すことだけを目的として期待値を変更したり、本番コードへテスト専用の分岐を入れたりしません。

## Quick Start / クイックスタート

### 前提条件

共通の前提条件は次のとおりです。

- Git
- Visual Studio Code
- GitHub Copilot

Dev Container を使用する場合は、以下も必要です。

- Docker
- VS Code Dev Containers 拡張機能

Ubuntu（ホスト環境）で直接開発する場合は、以下も必要です。

- Ubuntu 環境
- C++17 対応コンパイラ（`g++` など）、`cmake`、`clang-format`、`clang-tidy`
- `libgtest-dev`、`libgmock-dev`
- `python3`、`python3-venv`

### 1. リポジトリの取得

```bash
git clone https://github.com/beginnernote-evan/cpp-ai-harness.git
cd cpp-ai-harness
```

### 2. 開発環境の準備

#### Dev Container を使用する場合

VS Code でリポジトリを開き、コマンドパレットから以下を実行します。

```text
Dev Containers: Reopen in Container
```

コンテナ起動時には [`.devcontainer/init-firewall.sh`](./.devcontainer/init-firewall.sh) が実行され、GitHub、GitHub Copilot、PyPI などの許可された通信先以外への接続が制限されます。また、`build/` と `.venv/` はホスト側の環境と分離するため Docker ボリュームにマウントされます。

コンテナ起動後、以下のスクリプトで開発環境を確認します。

```bash
bash .devcontainer/verify.sh
```

このスクリプトは、C++ / GoogleTest のビルドと実行、`clang-format` と `clang-tidy` の動作、Python フックのテスト（`pytest`、`ruff`）、ディレクトリへの書き込み権限、および通信制限を確認します。

#### Ubuntu（ホスト環境）で直接開発する場合

必要なパッケージを導入します。

```bash
sudo apt-get update && sudo apt-get install -y \
  build-essential cmake clang-format clang-tidy \
  libgtest-dev libgmock-dev python3 python3-venv
```

Python の仮想環境を作成し、開発用ツール（`pytest`、`pytest-cov`、`ruff`）を導入します。

```bash
python3 -m venv .venv
.venv/bin/pip install -r .devcontainer/requirements-dev.txt
```

編集後チェック用フックのテストを実行して動作を確認します。

```bash
.venv/bin/python -m pytest -q .github/hooks/tests
```

編集後フック（`.github/hooks/scripts/lint_edited_file.py`）は、`.venv/bin/` または `PATH` 上にある `ruff` と `clang-format` を参照します。

### 3. ハーネスの設定

プロジェクト固有の設定を以下のファイルに記載します。

```text
.github/harness-config.yaml
```

設定項目は以下のとおりです。

| 設定          | 内容                       |
| ------------- | -------------------------- |
| target        | RTOS・マイコン             |
| build         | コンパイラ・ビルドシステム |
| standards     | コーディング規約・安全規格 |
| hardware_test | 実機テスト・書き込み設定   |

未定の項目は `TBD` のまま開発を開始できます。パスワードやアクセストークンなどの秘密情報は記載しないでください。

### 4. プロジェクトの初期化

Copilot Chat の Agent モードで以下のスキルを実行します。

```text
/initial-project
```

アイデア検討から要件定義、基本設計、詳細設計までを順番に進めます。

### 5. 機能の追加

```text
/feature
```

機能要求のヒアリング、タスクリスト作成、実装、コードレビュー、ドキュメント更新、テストを進めます。

## Repository Structure / ディレクトリ構成

```text
cpp-ai-harness/
├── .agents/
│   └── skills/
│       └── yomiyasu/
├── .github/
│   ├── agents/
│   ├── skills/
│   ├── hooks/
│   ├── copilot-instructions.md
│   └── harness-config.yaml
├── .devcontainer/
├── .claude/
├── changes/
├── docs/
│   ├── ideas/
│   ├── specs/
│   │   └── interfaces/
│   └── tests/
│       ├── unit/
│       ├── integration/
│       └── system/
├── .clang-format
├── .gitignore
├── .mcp.json
├── CLAUDE.md
├── LICENSE
├── README.md
└── skills-lock.json
```

### Instructions

| ファイル                          | 役割                               |
| --------------------------------- | ---------------------------------- |
| `.github/copilot-instructions.md` | 開発工程・成果物の配置・共通ルール |
| `.github/harness-config.yaml`     | プロジェクト固有の設定             |

GitHub Copilot 向けの工程順序と成果物の配置は、`.github/copilot-instructions.md` に定義しています。

### Skills

`.github/skills/` に各開発工程の手順とドキュメントテンプレートを配置しています。

| Skill                     | 役割                   |
| ------------------------- | ---------------------- |
| `initial-project`         | プロジェクト初期化     |
| `feature`                 | 機能追加               |
| `requirements-definition` | 要件定義               |
| `basic-design`            | 基本設計               |
| `detailed-design`         | 詳細設計               |
| `code-review-loop`        | コードレビューループ   |
| `code-review-conventions` | コードレビュー規約     |
| `unit-testing`            | 単体テスト仕様作成     |
| `integration-testing`     | 結合テスト仕様作成     |
| `system-testing`          | 総合テスト仕様作成     |
| `test-loop`               | テスト生成・実行・修正 |
| `googletest-conventions`  | GoogleTest の規約      |
| `pytest-conventions`      | pytest の規約          |

また、`.agents/skills/yomiyasu/` には日本語文書の推敲用スキル（`yomiyasu`）を配置しています。`skills-lock.json` で外部スキルの参照元を管理しています。

### Agents

`.github/agents/` に専門エージェントを配置しています。

| Agent                      | 役割                                   |
| -------------------------- | -------------------------------------- |
| `reviewer-correctness`     | 正当性のレビュー                       |
| `reviewer-security`        | セキュリティのレビュー                 |
| `reviewer-performance`     | 性能のレビュー                         |
| `reviewer-maintainability` | 保守性のレビュー                       |
| `testspec-writer`          | テスト仕様書の作成                     |
| `test-to-code`             | テストコードの生成・修正               |
| `test-runner`              | テストの実行・失敗原因の分類           |
| `document-editor`          | README・技術文書・ブログ記事の推敲支援 |

`document-editor` は技術文書の推敲用エージェント（手動呼び出し向け）です。日本語の表現や構成の推敲では `yomiyasu` スキルと併用できます。

### Hooks

| ファイル                                    | 役割                         |
| ------------------------------------------- | ---------------------------- |
| `.github/hooks/lint.json`                   | フックの設定                 |
| `.github/hooks/scripts/lint_edited_file.py` | ファイル編集後のチェック     |
| `.github/hooks/tests/`                      | フック自体のテスト           |
| `.clang-format`                             | C++ のコードフォーマット規約 |

## Development Environment / 開発環境

### AI Coding Tools

| ツール                  | 対応状況                                             |
| ----------------------- | ---------------------------------------------------- |
| GitHub Copilot          | 主な開発対象                                         |
| Claude Code             | フォーク元の設定を保持。改変後の環境での動作保証なし |
| その他のAI Coding Tools | 今後検討                                             |

### Development Tools

| ツール                  | 用途                     |
| ----------------------- | ------------------------ |
| C++17 以上              | C++ アプリケーション開発 |
| Python 3                | 開発支援ツール・フック   |
| CMake                   | ビルドシステム           |
| GoogleTest / GoogleMock | C++ のテスト             |
| pytest                  | Python のテスト          |
| clang-format            | C++ のコードフォーマット |
| clang-tidy              | C++ の静的解析           |
| ruff                    | Python のコードチェック  |
| Docker / Dev Container  | 開発環境の再現性確保     |

現在の Dev Container は PC 上での開発・テストを対象としており、マイコン用のクロスコンパイラや用途固有のライブラリは含まれていません。必要に応じてプロジェクト側で追加してください。

## Usage / 既存プロジェクトへの導入

別の C++ プロジェクトで利用する場合は、以下のファイル・ディレクトリを同じ配置のままコピーします。

### 必須

```text
.github/copilot-instructions.md
.github/harness-config.yaml
.github/skills/
.github/agents/
```

Skills は各ディレクトリ内の `SKILL.md` とテンプレートをまとめてコピーしてください。

### 推奨

```text
.github/hooks/
.devcontainer/
.clang-format
```

既存プロジェクトの構成に合わせて設定を調整してください。

文書推敲用のエージェントとスキル（`document-editor`、`yomiyasu`）を使う場合は、あわせて以下を含めてください。不要な場合は除外して構いません。

```text
.agents/skills/yomiyasu/
.github/agents/document-editor.agent.md
skills-lock.json
```

本ハーネスのコピーまたは実質的な部分を再配布する場合は、元の著作権表示および MIT License の許諾文を保持してください。コピー先に既存のライセンスがある場合は、`THIRD_PARTY_NOTICES.md` などに元のライセンス全文を記載する方法もあります。

GitHub Copilot のみを利用する場合、以下の Claude Code 向けファイルは原則不要です。フックの重複登録に注意してください。

```text
.claude/
CLAUDE.md
.mcp.json
```

## Examples / 適用事例

ハーネスを実際のアプリケーション開発に適用し、開発プロセスと品質を検証します。

### Water Level Monitoring System

貯水タンク水位監視機器（組み込みC++ / RTOS / センサー制御 / タスク間通信 / HAL・OSAL / 異常検知 / PC との USB 通信）。

現在、`docs/` 配下にアイデアサマリー（`docs/ideas/idea-summary.md`）、要件定義書（`docs/specs/requirements-definition.md`）、基本設計書（`docs/specs/basic-design.md`）、USB インターフェース仕様書（`docs/specs/interfaces/pc-tool-usb.md`）を作成しています。詳細設計・実装・テストは未着手です。

### 今後の拡張予定（Computer Vision）

今後の拡張事例として、Computer Vision 分野（OpenCV・Eigen を用いたステレオカメラキャリブレーションなど）への適用を予定しています。

## Roadmap / 開発ロードマップ

### Core Harness

- [x] GitHub Copilot 向け Instructions の追加
- [x] Skills・Agents の追加
- [x] コードレビューループの定義
- [x] テストループの定義
- [x] C++・Python 向け Dev Container の追加
- [x] ファイル編集後の自動チェック
- [ ] 開発プロセス全体の動作検証
- [ ] 要求・設計・テスト間のトレーサビリティ強化
- [ ] 汎用 C++ 向け共通基盤の整備
- [ ] CI/CD による品質チェック

### Embedded Systems

- [x] 組み込み向け設計・テストテンプレート
- [x] RTOS・マイコン設定項目の追加
- [x] 実機操作に関する承認ルール
- [ ] RTOS を使用したリファレンス実装
- [ ] HAL / OSAL 設計の検証
- [ ] クロスコンパイル環境の整備
- [ ] 実機・シミュレータでの検証
- [ ] メモリ使用量・リアルタイム性能評価

### Computer Vision（今後の拡張予定）

- [ ] OpenCV・Eigen 開発環境の整備
- [ ] ステレオカメラキャリブレーションアプリへの適用
- [ ] 数値演算・画像処理のテスト規約と評価

## Limitations / 制約事項

本ハーネスはソフトウェア開発プロセスを支援するためのものであり、AI による生成物の正当性、セキュリティ、機能安全、規格への準拠を保証しません。

- AI が生成したコードや設計書は、人間による確認が必要です。
- 実機への書き込みや操作は、人間の承認を得て実行します。必要に応じてツールの権限制御やフックによる強制を併用します。
- PC 上でのテスト結果のみで、実機のリアルタイム性や安全性を保証できません。
- 実施していない検証は確認済みとして扱いません。
- 安全規格への準拠には、別途適切な検証と評価が必要です。

## Blog / 技術ブログ

開発過程や技術的な知見は、以下のブログで公開しています。

**Beginner Note**

https://beginner-note.tech/

主なテーマは以下のとおりです。

- AI-driven Development
- Harness Engineering
- Modern C++
- Embedded Systems
- Software Testing

## Acknowledgements / 謝辞

本プロジェクトは Noriyuki TAKEI 氏による `cc-project-template` をフォークし、C++ アプリケーション向けに独自の拡張を加えたものです。

### Original Repository

https://github.com/noriyukitakei/cc-project-template

### Reference Book

| 項目       | 内容                                         |
| ---------- | -------------------------------------------- |
| 書名       | ハーネス＆ループで自走するAI駆動開発         |
| 出版社     | 技術評論社                                   |
| 出版年     | 2026年                                       |
| ISBN       | 978-4-297-16043-2                            |
| 書籍ページ | https://gihyo.jp/book/2026/978-4-297-16043-2 |

フォーク元のプロジェクトテンプレートについては書籍の第5章で解説されています。

有益な開発手法とプロジェクトテンプレートを公開していただいた原著者に感謝します。

本プロジェクトは原著者、技術評論社、GitHub、Microsoft、Anthropic の公式プロジェクトではありません。

### Third-party Skills

日本語の技術文書の推敲に以下のAgent Skillを利用しています。

- [yomiyasu](https://github.com/nanaism/yomiyasu)
  - Author: nanaism
  - License: MIT License
  - Location: `.agents/skills/yomiyasu/`

各ライセンスの詳細は、Skillディレクトリ内の
LICENSEおよびUNICODE-LICENSE.txtを参照してください。

## License / ライセンス

本プロジェクトは MIT License のもとで公開しています。

フォーク元の著作権表示は以下のとおりです。

```text
Copyright (c) 2026 Noriyuki TAKEI
```

詳細は [LICENSE](./LICENSE) を参照してください。

## Contributing / コントリビューション

不具合報告、改善提案、機能追加の提案を歓迎します。

- [Issues](https://github.com/beginnernote-evan/cpp-ai-harness/issues)
- [Pull Requests](https://github.com/beginnernote-evan/cpp-ai-harness/pulls)

本プロジェクトに関する問い合わせは、GitHub Issues をご利用ください。
