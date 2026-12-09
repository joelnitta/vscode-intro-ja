---
title: セットアップ
---

以下の手順は、ワークショップの**前に**済ませてください。
所要時間は約 15 分です。
Claude Code 拡張機能のインストールや API キーの取得を事前に行う必要は**ありません**。
それらはレッスン中に一緒に行います。

## データセット

[サンプルプロジェクト (field-notes.zip)](data/field-notes.zip) をダウンロードし、デスクトップに解凍してください。
`field-notes` というフォルダができ、その中に `README.md`、`notes.md`、`observations.csv` の 3 つのファイルが入っているはずです。

## ソフトウェアのセットアップ

::::::::::::::::::::::::::::::::::::::: discussion

### 詳細

次の 2 つのプログラムが必要です。

- **Visual Studio Code**（VS Code）：無料のコードエディタ。バージョン 1.94 以降。
- **git**：バージョン管理システム。VS Code は、ソース管理ビューのために裏側で git を使います。

AI エージェントは Anthropic のサーバー上で動くため、ワークショップ中はインターネット接続も必要です。

:::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::: solution

### Windows

1. <https://code.visualstudio.com/> から VS Code のインストーラーをダウンロードして実行します。
   設定は既定のままで構いません。**"Add to PATH"** にチェックを入れることをお勧めします。
2. <https://git-scm.com/downloads/win> から **Git for Windows** をダウンロードしてインストールします。
   既定のオプションで問題ありません。これにより **Git Bash** もインストールされます。
3. git のインストール後、VS Code を再起動します。

:::::::::::::::::::::::::

:::::::::::::::: solution

### MacOS

1. <https://code.visualstudio.com/> から VS Code をダウンロードして解凍し、**Visual Studio Code** を **Applications** フォルダにドラッグします。
2. **Terminal** アプリを開き、`git --version` と入力します。
   git がインストールされていない場合、macOS が **Command Line Developer Tools** のインストールを提案します。
   **Install** をクリックしてください。

:::::::::::::::::::::::::

:::::::::::::::: solution

### Linux

1. お使いのディストリビューション向けの手順
   <https://code.visualstudio.com/docs/setup/linux> に従って VS Code をインストールします。
2. パッケージマネージャーで git をインストールします。
   例えば `sudo apt install git`（Debian/Ubuntu）や `sudo dnf install git`（Fedora）です。

:::::::::::::::::::::::::

## セットアップの確認

VS Code を開き、**View > Terminal** でターミナルを開いて、次のように入力します。

```bash
git --version
```

`git version 2.47.0` のような表示が出るはずです。
エラーが出た場合は、ワークショップの前に講師に連絡してください。

## オプション：ボーナスエピソード用の Docker

オプションのエピソード[ボーナス：開発コンテナ](../episodes/dev-containers.md)には **Docker** も必要です。
通常のワークショップには必要ありません。
このエピソードに取り組みたい場合は、[Docker Desktop](https://www.docker.com/products/docker-desktop/)（Windows、macOS）または [Docker Engine](https://docs.docker.com/engine/install/)（Linux）をインストールして起動し、`docker run --rm hello-world` が `Hello from Docker!` と表示することを確認してください。
