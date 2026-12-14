# cpp-ai-harness

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![C++](https://img.shields.io/badge/C%2B%2B-17%2B-blue.svg)
![GitHub Copilot](https://img.shields.io/badge/GitHub-Copilot-black.svg)
![Status](https://img.shields.io/badge/Status-Under%20Development-orange.svg)

**AI-driven development harness for C++ applications, with a focus on computer vision and embedded systems.**

GitHub Copilotを使ったC++向けの開発ハーネスです。  
要件定義から実装、レビュー、テストまでをV字モデルに沿って進めるためのSkills、Agents、Hooksをまとめています。  

現在は組み込みソフトウェア向けに開発しており、今後は画像処理アプリケーションにも適用する予定です。

> 本プロジェクトは現在開発中です。組み込みC++向けのハーネスを中心に開発を進めており、今後はComputer Visionを含むC++アプリケーションへの対応を予定しています。

## Overview / 概要

AIによるコード生成だけでなく、ソフトウェア開発プロセス全体を支援するためのハーネスを構築します。

本プロジェクトでは、以下の方針を重視しています。

- V字モデルに基づいたソフトウェア開発
- 設計ドキュメントと実装の整合性
- 人間によるレビューと承認
- AIエージェントによるコードレビューとテスト
- 開発環境の再現性
- ソフトウェアの品質・性能・保守性
- 検証結果と未検証項目の明確な区別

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
flowchart TD
    A[アイデア検討] --> B[要件定義]
    B --> C[基本設計]
    C --> D[詳細設計]
    D --> E[実装・コードレビュー]
    E --> F[単体テスト]
    F --> G[結合テスト]
    G --> H[総合テスト]

    B -. 検証 .-> H
    C -. 検証 .-> G
    D -. 検証 .-> F
```

| 開発工程 | 対応するテスト |
| -------- | -------------- |
| 要件定義 | 総合テスト     |
| 基本設計 | 結合テスト     |
| 詳細設計 | 単体テスト     |

各工程では、人間による確認と承認を行います。

AIによる自動化と人間による意思決定を組み合わせることで、設計品質と開発効率の両立を目指します。

### Code Review Loop

以下の4つの観点から、専門エージェントによるコードレビューを行います。

- Correctness：正当性
- Security：セキュリティ
- Performance：性能
- Maintainability：保守性

レビュー結果に基づいてコードを修正し、再レビューを行います。自動修正の回数には上限を設け、解決できない問題は人間に判断を求めます。

### Test Loop

単体・結合・総合テストの仕様書を作成し、人間による承認後にテストコードを生成・実行します。

テスト失敗時は、原因を以下のように分類します。

| 分類 | 内容                 |
| ---- | -------------------- |
| T    | テスト側の問題       |
| I    | 実装側の不具合の疑い |
| E    | 開発・実行環境の問題 |

テスト側の問題のみを自動修正の対象とし、実装側や環境側の問題は人間に報告します。

テストを通すことだけを目的とした期待値の変更や、本番コードへのテスト専用処理の追加は行いません。

## Quick Start / クイックスタート

### 前提条件

- Visual Studio Code
- GitHub Copilot
- Git
- Docker（Dev Containerを使用する場合）
- VS Code Dev Containers拡張機能（Dev Containerを使用する場合）

### 1. リポジトリの取得

現在は開発ブランチで提供しています。

```bash
git clone -b feature/copilot-embedded https://github.com/beginnernote-evan/cpp-ai-harness.git

cd cpp-ai-harness
```

### 2. 開発環境の起動

VS Codeでリポジトリを開きます。

```bash
code .
```

Dev Containerを利用する場合は、VS Codeのコマンドパレットから以下を実行します。

```text
Dev Containers: Reopen in Container
```

コンテナ起動後、開発環境を確認します。

```bash
bash .devcontainer/verify.sh
```

### 3. ハーネスの設定

プロジェクト固有の設定を以下のファイルに記載します。

```text
.github/harness-config.yaml
```

現在の設定項目は以下のとおりです。

| 設定          | 内容                       |
| ------------- | -------------------------- |
| target        | RTOS・マイコン             |
| build         | コンパイラ・ビルドシステム |
| standards     | コーディング規約・安全規格 |
| hardware_test | 実機テスト・書き込み設定   |

未定の項目は `TBD` のまま開発を開始できます。

パスワードやアクセストークンなどの秘密情報は記載しないでください。

### 4. プロジェクトの初期化

Copilot ChatのAgentモードで以下のスキルを実行します。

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
│   └── tests/
│       ├── unit/
│       ├── integration/
│       └── system/
├── .clang-format
├── .gitignore
├── .mcp.json
├── CLAUDE.md
├── LICENSE
└── README.md
```

### Instructions

| ファイル                          | 役割                               |
| --------------------------------- | ---------------------------------- |
| `.github/copilot-instructions.md` | 開発工程・成果物の配置・共通ルール |
| `.github/harness-config.yaml`     | プロジェクト固有の設定             |

GitHub Copilot向けの工程順序と成果物の配置は、`.github/copilot-instructions.md` を正本とします。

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
| `googletest-conventions`  | GoogleTestの規約       |
| `pytest-conventions`      | pytestの規約           |

### Agents

`.github/agents/` に専門エージェントを配置しています。

| Agent                      | 役割                         |
| -------------------------- | ---------------------------- |
| `reviewer-correctness`     | 正当性のレビュー             |
| `reviewer-security`        | セキュリティのレビュー       |
| `reviewer-performance`     | 性能のレビュー               |
| `reviewer-maintainability` | 保守性のレビュー             |
| `testspec-writer`          | テスト仕様書の作成           |
| `test-to-code`             | テストコードの生成・修正     |
| `test-runner`              | テストの実行・失敗原因の分類 |

### Hooks

| ファイル                                    | 役割                        |
| ------------------------------------------- | --------------------------- |
| `.github/hooks/lint.json`                   | フックの設定                |
| `.github/hooks/scripts/lint_edited_file.py` | ファイル編集後のチェック    |
| `.github/hooks/tests/`                      | フック自体のテスト          |
| `.clang-format`                             | C++のコードフォーマット規約 |

## Development Environment / 開発環境

### AI Coding Tools

| ツール                  | 対応状況                                             |
| ----------------------- | ---------------------------------------------------- |
| GitHub Copilot          | 主な開発対象                                         |
| Claude Code             | フォーク元の設定を保持。改変後の環境での動作保証なし |
| その他のAI Coding Tools | 今後検討                                             |

### Development Tools

| ツール                  | 用途                    |
| ----------------------- | ----------------------- |
| C++17以上               | C++アプリケーション開発 |
| Python 3                | 開発支援ツール・フック  |
| CMake                   | ビルドシステム          |
| GoogleTest / GoogleMock | C++のテスト             |
| pytest                  | Pythonのテスト          |
| clang-format            | C++のコードフォーマット |
| clang-tidy              | C++の静的解析           |
| ruff                    | Pythonのコードチェック  |
| Docker / Dev Container  | 開発環境の再現性確保    |

現在のDev ContainerはPC上での開発・テストを対象としており、マイコン用のクロスコンパイラやOpenCVなどの用途固有の依存ライブラリは別途導入が必要です。

## Usage / 既存プロジェクトへの導入

別のC++プロジェクトで利用する場合は、以下のファイル・ディレクトリを同じ配置のままコピーします。

### 必須

```text
.github/copilot-instructions.md
.github/harness-config.yaml
.github/skills/
.github/agents/
```

Skillsは、各ディレクトリ内の `SKILL.md` とテンプレートをまとめてコピーしてください。

### 推奨

```text
.github/hooks/
.devcontainer/
.clang-format
```

既存プロジェクトの設定に合わせて調整してください。

また、本ハーネスのコピーまたは実質的な部分を再配布する場合は、元の著作権表示およびMIT Licenseの許諾文を保持してください。

コピー先に既存のライセンスがある場合は、`THIRD_PARTY_NOTICES.md` などに元のライセンス全文を記載する方法もあります。

なお、GitHub Copilotのみを利用する場合、以下のClaude Code向けファイルは原則不要です。

```text
.claude/
CLAUDE.md
.mcp.json
```

フックの重複登録に注意してください。

## Examples / 適用事例

ハーネスを実際のアプリケーション開発に適用し、開発プロセスと品質を検証します。

### Water Level Monitoring System

貯水タンク水位監視機器。

- 組み込みC++
- RTOS
- センサー制御
- タスク間通信
- HAL / OSAL
- 異常検知
- PCとの通信

現在、要件定義・基本設計を進めています。

設計ドキュメントは `docs/` を参照してください。

### Stereo Camera Calibration

ステレオカメラキャリブレーションアプリケーション。

今後、Computer Vision分野への適用事例として開発を予定しています。

想定する技術領域：

- Modern C++
- OpenCV
- Eigen
- Camera Calibration
- Stereo Vision
- Reprojection Error
- Numerical Accuracy
- Performance Evaluation

## Roadmap / 開発ロードマップ

### Core Harness

- [x] GitHub Copilot向けInstructionsの追加
- [x] Skills・Agentsの追加
- [x] コードレビューループの定義
- [x] テストループの定義
- [x] C++・Python向けDev Containerの追加
- [x] ファイル編集後の自動チェック
- [ ] 開発プロセス全体の動作検証
- [ ] 要求・設計・テスト間のトレーサビリティ強化
- [ ] 汎用C++向け共通基盤の整備
- [ ] CI/CDによる品質チェック

### Embedded Systems

- [x] 組み込み向け設計・テストテンプレート
- [x] RTOS・マイコン設定項目の追加
- [x] 実機操作に関する承認ルール
- [ ] RTOSを使用したリファレンス実装
- [ ] HAL / OSAL設計の検証
- [ ] クロスコンパイル環境の整備
- [ ] 実機・シミュレータでの検証
- [ ] メモリ使用量・リアルタイム性能評価

### Computer Vision

- [ ] OpenCV・Eigen開発環境
- [ ] ステレオカメラキャリブレーションアプリへの適用
- [ ] 数値演算・画像処理のテスト規約
- [ ] 画像データセットを用いた評価
- [ ] 精度・性能評価の自動化

## Limitations / 制約事項

本ハーネスは、ソフトウェア開発プロセスを支援するためのものです。

AIによる生成物の正当性、セキュリティ、機能安全、規格への準拠を保証するものではありません。

- AIが生成したコードや設計書は、人間による確認が必要です。
- 実機への書き込みや操作は、人間の承認を得て実行します。必要に応じてツールの権限制御やフックによる強制を併用します。
- PC上でのテスト結果のみで、実機のリアルタイム性や安全性を保証することはできません。
- 実施していない検証は、確認済みとして扱いません。
- 安全規格への準拠には、別途適切な検証と評価が必要です。

## Blog / 技術ブログ

本プロジェクトの開発過程や技術的な知見を、以下のブログで公開していく予定です。

**Beginner Note**

https://beginner-note.tech/

主なテーマ：

- AI-driven Development
- Harness Engineering
- Modern C++
- Software Architecture
- Design Patterns
- Embedded Systems
- Computer Vision
- Software Testing
- Performance Optimization

## Acknowledgements / 謝辞

本プロジェクトは、Noriyuki TAKEI氏による `cc-project-template` をフォークし、C++アプリケーション向けに独自の拡張を加えたものです。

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

フォーク元のプロジェクトテンプレートについては、書籍の第5章で解説されています。

有益な開発手法とプロジェクトテンプレートを公開していただいた原著者に感謝します。

本プロジェクトは、原著者、技術評論社、GitHub、Microsoft、Anthropicの公式プロジェクトではありません。

## License / ライセンス

本プロジェクトはMIT Licenseのもとで公開しています。

フォーク元の著作権表示：

```text
Copyright (c) 2026 Noriyuki TAKEI
```

詳細は [LICENSE](./LICENSE) を参照してください。

## Contributing / コントリビューション

不具合報告、改善提案、機能追加の提案を歓迎します。

- [Issues](https://github.com/beginnernote-evan/cpp-ai-harness/issues)
- [Pull Requests](https://github.com/beginnernote-evan/cpp-ai-harness/pulls)

本プロジェクトに関する問い合わせは、GitHub Issuesをご利用ください。
