---
title: 'ボーナス：開発コンテナ'
teaching: 25
exercises: 20
---

:::::::::::::::::::::::::::::::::::::: questions

- 各コンピュータにインストールせずに、プロジェクトの全員に同じツールを提供するにはどうすればよいですか？
- AI エージェントがコンピュータ上でアクセスできる範囲を制限するにはどうすればよいですか？
- 開発コンテナ、コンテナイメージ、`Dockerfile` とは何ですか？

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- 開発コンテナとは何か、AI エージェントと作業するときになぜ役立つのかを説明する
- VS Code で開発コンテナの設定を作成し、Claude Code を追加する
- Claude Code を使って、プロジェクトに必要なソフトウェアをインストールする `Dockerfile` を書かせ、それをレビューする
- 開発コンテナでプロジェクトを開き直し、`Dockerfile` を変更したあとにリビルドする
- 開発コンテナが何を保護し、何を保護しないかを説明する

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### このエピソードはオプションです

このエピソードは、半日のワークショップには含まれていません。
時間があれば最後に取り組むか、後で自分で取り組んでください。
メインのセットアップに含まれていない **Docker** が必要です。下の[Docker のインストール](#install-docker)を参照してください。

このエピソードでは、VS Code からコンテナを使うために必要なことだけを紹介します。
本格的な入門としては、Carpentries のレッスン
[Reproducible Computational Environments Using Containers](https://carpentries-incubator.github.io/docker-introduction/)
を参照してください。

::::::::::::::::::::::::::::::::::::::::::::::::

## なぜコンテナを使うのか？

ここまでは、Claude Code はあなたのコンピュータ上で直接作業してきました。
そこには 2 つの問題があります。

1. **「私のコンピュータでは動くのに」問題。** プロジェクトには追加のプログラムが必要で、しかも適切なバージョンが必要かもしれません。
   共同作業者はそれぞれそれらをインストールしなければならず、結果としてコンピュータごとに少しずつ環境が違ってしまいます。
   エージェントにも同じ問題があります。エージェントは、自分が動いている場所にインストールされているプログラムしか使えません。
2. **エージェントはプロジェクト以外にもアクセスできます。** エージェントがコマンドを実行するとき、それはあなたのユーザーアカウントで実行されるので、間違ったコマンドがホームフォルダのどこにあるファイルでも、原理的には読んだり変更したりできてしまいます。

**コンテナ**は、この両方に役立ちます。
コンテナは、あなた自身のコンピュータの中で動く、軽量で独立したコンピュータのようなものです。
独自のオペレーティングシステム（通常は Linux）と独自のプログラムを持ち、あなたが共有することを選んだフォルダだけを見ることができます。

知っておくべき 3 つの用語があります。

- **`Dockerfile`** は、コンテナを構築するためのレシピが書かれたテキストファイルです。どのオペレーティングシステムから始めて、どのプログラムをインストールするかが書かれています。
- **イメージ**は、`Dockerfile` をビルドして得られるもので、すぐに使える、保存された環境です。
- **コンテナ**は、イメージの実行中のコピーです。いつでも捨てて、新しいものを始められます。

**開発コンテナ**（"development container"）は、VS Code があなたのプロジェクトを開くコンテナです。
VS Code のウィンドウは以前と同じように見えますが、ターミナル、拡張機能、Claude Code はすべてコンテナの*内側*で動きます。
その構築方法の指示は、プロジェクト内の `.devcontainer` というフォルダにあるので、git で追跡され、プロジェクトに関わるすべての人と共有されます。

## Docker のインストール {#install-docker}

コンテナを構築して実行するには、コンテナエンジンが必要です。
VS Code が公式にサポートしているのは **Docker** です。

- **Windows と macOS：** [Docker Desktop](https://www.docker.com/products/docker-desktop/) をインストールします。
  Windows では、Docker Desktop は WSL 2 を使います。インストーラーが提案したら受け入れてください。
- **Linux：** お使いのディストリビューション向けに [Docker Engine](https://docs.docker.com/engine/install/) をインストールします。

先に進む前に Docker を起動してください。
そのあと、ターミナルで次を実行して、動作することを確認します。

```bash
docker run --rm hello-world
```

`Hello from Docker!` で始まるメッセージが表示されるはずです。

::::::::::::::::::::::::::::::::::::: callout

### Docker Desktop のライセンス

Docker Desktop は、個人利用、教育、非商用のオープンソースプロジェクト、小規模な企業では無料です。
より大きな組織では、有料のサブスクリプションが必要です。
該当する場合は、どのコンテナツールを使うべきか、IT 部門に尋ねてください。
Podman のような代替ツールも開発コンテナで動作することがありますが、VS Code は公式にはサポートしていません。

::::::::::::::::::::::::::::::::::::::::::::::::

次に、VS Code に **Dev Containers** 拡張機能をインストールします。
Extensions ビューで **Dev Containers** を検索し、発行元が **Microsoft** であることを確認します（拡張機能 ID は `ms-vscode-remote.remote-containers` です）。

## クリーンな状態から始める

変更の前にはいつもそうするように、`field-notes` プロジェクトのソース管理ビューに、コミットされていない変更がないことを確認してください。

## 設定を作成する

開発コンテナは、`.devcontainer` というフォルダにある `devcontainer.json` というファイルで記述されます。
自分で書く必要はありません。VS Code がテンプレートから作成できます。

1. コマンドパレットを開き、**Dev Containers: Add Dev Container Configuration Files...** を実行します。
2. 設定がプロジェクトに保存され、コミットできるように、**Add configuration to workspace** を選びます。
3. `ubuntu` と入力し、`devcontainers` が公開している **Ubuntu** テンプレートを選びます。
4. Ubuntu のバージョンは、既定のままにします。
5. VS Code は、コンテナ用のすぐに使えるアドオンである**フィーチャー（features）**の長い一覧を表示します。
   何も選ばずに **OK** をクリックします。
6. オプションのファイルも何も選ばずに、もう一度 **OK** をクリックします。

![Ubuntu テンプレートを選ぶ。](fig/devcontainer-wizard-template.png){alt='Add Dev Container Configuration Files メニューのスクリーンショット。検索ボックスに "ubuntu" と入力されている。結果の "Ubuntu, devcontainers: A simple Ubuntu container with Git and other common utilities installed" がオレンジで囲まれている。'}

::::::::::::::::::::::::::::::::::::: caution

### フィーチャーは拡張機能に似ています

フィーチャーは誰でも公開でき、似た名前のものが多数あります。
一覧で "claude" を検索すると、異なる発行元の "Claude Code" フィーチャーが 10 個以上見つかります。
拡張機能と同じように、信頼できる発行元のフィーチャーだけを追加してください。

::::::::::::::::::::::::::::::::::::::::::::::::

VS Code は `.devcontainer/devcontainer.json` を作成して開きます。
ファイルの大部分は、追加できるオプションを説明するコメント（`//` で始まる行）です。
重要なのは次の 2 行です。

- `"name"`：VS Code がコンテナに表示する名前（`Ubuntu`）。
- `"image"`：出発点となる、すぐに使える**イメージ**。Microsoft の `devcontainers/base` イメージには、git と、`vscode` という名前の普通のユーザーアカウントが含まれています。コロンの後ろの部分は、Ubuntu のバージョンを選ぶ**タグ**です。

## コンテナに Claude Code を追加する

自分のコンピュータにインストールした拡張機能は、自動的にはコンテナの中では動かないので、Claude Code もそこにインストールするよう VS Code に伝える必要があります。

1. Extensions ビューを開き、**Claude Code for VS Code** を見つけます（前のエピソードでインストールしたものです）。
2. 右クリックして **Add to devcontainer.json** を選びます。
3. `devcontainer.json` を保存します。

![拡張機能を右クリックして、開発コンテナの設定に追加する。](fig/devcontainer-add-extension.png){alt='Anthropic による Claude Code for VS Code が表示された Extensions ビューのスクリーンショット。右クリックメニューが開いており、項目 "Add to devcontainer.json" がオレンジで囲まれている。その隣のエディタには、新しい devcontainer.json が開いている。'}

VS Code は、`anthropic.claude-code` を列挙した `"customizations"` セクションを追加します。
新しいファイルを、`Add dev container configuration` のようなメッセージを付けてコミットします。

## Dockerfile でプロジェクトのソフトウェアをインストールする

私たちのプロジェクトは、CSV ファイルといくつかの Markdown ノートです。
そのために便利なツールが [csvkit](https://csvkit.readthedocs.io/) で、`csvstat`（各列の要約統計量）や `csvlook`（CSV ファイルを表として表示する）など、CSV ファイルを扱うコマンドのセットです。
それ用の、信頼できるすぐに使えるフィーチャーはありませんし、実際の研究プロジェクトでは、いずれにしてもそのプロジェクト独自のソフトウェアの組み合わせが必要になるのが普通です。
それをインストールする標準的な方法は **`Dockerfile`** です。イメージから始めて、プロジェクトが必要とするプログラムを追加するレシピです。

これはエージェントに向いた仕事です。
Claude Code が **Manual** モードであることを確認して、次のように依頼します。

```text
Add a Dockerfile to .devcontainer that installs csvkit, and make devcontainer.json use it.
```

Claude は `.devcontainer` 内のファイルを**機密性のあるもの**として扱います。コンピュータ上で何が実行されるかを制御するからです。
そのため、通常は確認しないモードでも、各ファイルを書き込む前に確認を求めます。
承認する前に、提案された各変更を読んでください。

![Claude は Dockerfile を作成する前に確認を求め、機密性のあるファイルであると警告している（オレンジ）。提案されたファイルがエディタに表示されている（青）。](fig/devcontainer-claude-dockerfile.png){alt='VS Code のスクリーンショット。エディタには、青で囲まれた、提案された新しい Dockerfile が表示されている。FROM mcr.microsoft.com/devcontainers/base:resolute、コメント、csvkit をインストールする RUN apt-get コマンド。オレンジで囲まれた Claude Code パネルでは、Claude が "Allow write to Dockerfile?" と尋ね、"This is a sensitive file." という警告と、Yes、Yes allow all edits and deletes this session、No、Tell Claude what to do instead の選択肢が表示されている。'}

![続いて Claude は、devcontainer.json の "image" の行を、Dockerfile を使う "build" セクションに置き換えることを提案する（青）。](fig/devcontainer-claude-json.png){alt='devcontainer.json の差分のスクリーンショット。青で囲まれた部分で、コメントと "image": "mcr.microsoft.com/devcontainers/base:resolute" の行が削除され、"build": { "dockerfile": "Dockerfile" } の行が追加されている。オレンジで囲まれた Claude Code パネルは "Make this edit to devcontainer.json?" と尋ね、"This is a sensitive file." と警告している。'}

::::::::::::::::::::::::::::::::::::: checklist

### 承認する前に確認すること

- `Dockerfile` が、`devcontainer.json` で使っていたのと同じイメージを `FROM` で指定して始まっている。
- csvkit をインストールしており、頼んでいないものは何もインストールしていない。
- `devcontainer.json` では、`"image"` の行（とそのコメント）だけが `"build"` セクションに置き換えられている。Claude Code 拡張機能は引き続き列挙されている。
- どちらのファイルにも、API キー、パスワード、その他の秘密情報が含まれていない。

::::::::::::::::::::::::::::::::::::::::::::::::

結果は次のようになるはずです。
コメントや細部は異なる場合があります。

```dockerfile
FROM mcr.microsoft.com/devcontainers/base:resolute

# Install csvkit for working with CSV data
RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends csvkit \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

1 行ずつ見てみましょう。

- `FROM` は、出発点となるイメージを指定します。テンプレートが使っていたものと同じです。
- `RUN` は、イメージのビルド中にコマンドを実行します。`apt-get` は Ubuntu のパッケージマネージャーです。
  このコマンドは、パッケージの一覧を更新し、何も質問されないように（`DEBIAN_FRONTEND=noninteractive`、`-y`）`csvkit` をインストールし、イメージが小さく保たれるように、ダウンロードしたファイルを削除します。
  行末の `\` は、コマンドが次の行に続くことを表します。

`devcontainer.json` の `"build"` セクションは、ビルド済みのイメージを直接使う代わりに、同じフォルダにある `Dockerfile` からイメージをビルドするよう VS Code に伝えます。

::::::::::::::::::::::::::::::::::::: spoiler

### バックアップ：コピー＆ペースト

Claude のバージョンが上の説明と違っていたり、次のステップでコンテナがビルドできなかったりした場合は、変更を却下するか元に戻して、代わりにこれらのファイルを使ってください。

`.devcontainer/Dockerfile`:

```dockerfile
FROM mcr.microsoft.com/devcontainers/base:resolute

# Install csvkit for working with CSV data
RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends csvkit \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

`.devcontainer/devcontainer.json`:

```json
{
  "name": "Ubuntu",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "customizations": {
    "vscode": {
      "extensions": ["anthropic.claude-code"]
    }
  }
}
```

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: caution

### `.devcontainer` に秘密情報を入れない

`.devcontainer` フォルダはプロジェクトの一部で、コミットされて共有されるので、`Dockerfile` や `devcontainer.json` に API キーやパスワードを決して書かないでください。

::::::::::::::::::::::::::::::::::::::::::::::::

誰が何をしたかを記録したメッセージ、例えば
`Install csvkit with a Dockerfile (written by Claude Code, reviewed by me)`
を付けて、両方のファイルをコミットします。

## コンテナでプロジェクトを開き直す

コマンドパレットを開き、**Dev Containers: Reopen in Container** を実行します。
VS Code は `.devcontainer` フォルダに気づくので、通知でもこれを提案することがあります。

![VS Code が開発コンテナの設定に気づき、コンテナでフォルダを開き直すことを提案する。](fig/devcontainer-reopen.png){alt='.devcontainer フォルダを含む field-notes フォルダを開いた VS Code のスクリーンショット。右下の通知には "Folder contains a Dev Container configuration file. Reopen folder to develop in a container" と表示され、Reopen in Container ボタンがオレンジで囲まれ、Don’t Show Again ボタンもある。'}

初回は数分かかります。
Docker がベースイメージをダウンロードし、`Dockerfile` のステップを実行し、VS Code がそのサーバーと Claude Code 拡張機能をコンテナにインストールします。
様子を見たい場合は、通知の **show log** をクリックしてください。
イメージは保存されるので、次回からははるかに速く起動します。
これは `Dockerfile` の本当のテストでもあります。ステップが失敗した場合は、ログにどのステップかが表示されます。

準備ができると、ウィンドウの左下隅のインジケーターに **Dev Container: Ubuntu**（その後に Docker 環境の名前が続きます）と表示されます。
Explorer には以前と同じファイルが表示されます。
あなたのコンピュータ上のプロジェクトフォルダは、コンテナにコピーされたのではなく**共有**されているので、コンテナ内で行った変更は、実際のファイルと git に反映されます。

ターミナルを開き（**View > Terminal**）、次を試してください。

```bash
whoami
csvlook observations.csv | head
```

`whoami` は、コンテナ内のユーザーである `vscode` を表示します。
自分のコンピュータに csvkit をインストールしたことがないのに、`csvlook` は動きます。

![コンテナの中で作業しているところ。インジケーター（オレンジ）は VS Code の接続先を示し、ターミナル（青）はコンテナ内でコマンドを実行し、Claude Code は Manual モード（緑）になっている。](fig/devcontainer-terminal.png){alt='開発コンテナに接続した VS Code のスクリーンショット。左下のインジケーターはオレンジで囲まれ、"Dev Container: Ubuntu @ desktop-linux" と表示されている。青で囲まれたターミナルでは、コマンド whoami が vscode を表示し、csvlook observations.csv がデータの最初の数行を表として表示している。右側の Claude Code パネルでは、モードボタンが Manual と表示され、緑で囲まれている。'}

## コンテナの中で Claude Code に接続する {#connect-claude-code-inside-the-container}

コンテナ内の Claude Code は、あなたのコンピュータにある `~/.claude/settings.json` を見られないので、もう一度 API キーが必要です。
コンテナのターミナルで、次を実行します。

```bash
code ~/.claude/settings.json
```

これで、コンテナの*内側*に、新しい空の設定ファイルが開きます。
[Claude Code のセットアップ](claude-code-setup.md#connect-claude-code-to-the-api-key)と同じ内容を、ワークショップ用のキーとともに貼り付けて保存します。
そのあと、コマンドパレットから **Developer: Reload Window** を実行します。

![ターミナルからコンテナ内の Claude Code の設定ファイルを開く（オレンジ）と、API キーを与える行（青）。](fig/devcontainer-settings.png){alt='VS Code のスクリーンショット。オレンジで囲まれたターミナルで、コマンド code ~/.claude/settings.json が実行されている。上のエディタには settings.json が表示され、青で囲まれた行 "apiKeyHelper": "echo sk-ant-PASTE-YOUR-WORKSHOP-KEY-HERE" がある。'}

Claude Code パネルを開きます。
以前と同じように、Claude Code はフォルダを信頼するかどうかを尋ねます。
**Manual** モードになっていることを確認してください。

この設定ファイルはプロジェクトフォルダではなくコンテナの中にあるので、コミットできません。
また、コンテナを**リビルド**すると破棄されるため、リビルドのあとはこのステップを繰り返す必要があります。

::::::::::::::::::::::::::::::::::::: challenge

## エージェントに新しいツールを使わせる

Claude に次のように依頼します。

```text
Use csvstat to summarise observations.csv. Which column has missing values?
Don't change any files.
```

Claude が実行しようとするコマンドを見て、許可する前に読んでください。
Claude は `csvstat` を使いましたか？
その答えは、あなたがデータについて知っていることと一致していますか？

:::::::::::::::::::::::: solution

Claude は、`csvstat observations.csv` のようなコマンドの実行を求めるはずです。
csvstat は、各列について、データ型、欠損値があるかどうか、最も多い値を報告します。
前のエピソードですでに変更していない限り、`count` 列には欠損値が 1 つあります（"too far to count" だった Canada Goose の行です）。
また、1 つの個体数が `two` と書かれているため、csvstat は `count` を数値ではなく**テキスト**として報告します。
数えているのは本物のプログラムである `csvstat` なので、その数字は、ファイルを読んだエージェントの推測よりも信頼できます。

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## ツールを追加してリビルドする

プロジェクトに別のプログラムが必要になったら、それを `Dockerfile` に追加して、コンテナを**リビルド**します。
プロジェクトのほかのメンバーも、次にリビルドしたときに同じプログラムを手に入れられます。

::::::::::::::::::::::::::::::::::::: challenge

## pandoc を追加する

[Pandoc](https://pandoc.org/) は、Markdown から HTML など、文書の形式を変換します。

1. pandoc もインストールするよう Claude に頼みます。例えば、`Also install pandoc in the Dockerfile.` です。
   承認する前に変更をレビューしてください。
2. コマンドパレットから **Dev Containers: Rebuild Container** を実行します。
3. リビルドすると新しいコンテナになるので、[コンテナの中で Claude Code に接続する](#connect-claude-code-inside-the-container)と同じように、もう一度 Claude Code に API キーを与えます。
4. ターミナルで、`pandoc --version` が動くことを確認します。
5. pandoc で `notes.md` を `notes.html` に変換するよう Claude に頼みます。コマンドをレビューしてから、結果をエディタで開きます。
6. `Dockerfile` の変更を、わかりやすいメッセージを付けてコミットします。`notes.html` もコミットすべきでしょうか？

:::::::::::::::::::::::: solution

`apt-get install` の行に pandoc が含まれるようになっているはずです。

```dockerfile
    && apt-get install -y --no-install-recommends csvkit pandoc \
```

リビルドのあと、`pandoc --version` はバージョン番号を表示します。
Claude は、`pandoc notes.md -o notes.html` のようなコマンドを提案するはずです。

`notes.html` をコミットするかどうかは判断が分かれます。
`notes.md` からいつでも再生成できるので、多くのプロジェクトは、このような生成ファイルを git に含めません。
どちらの場合でも、`Dockerfile` の変更は別にコミットして、pandoc がいつ、なぜ追加されたかが履歴からわかるようにしましょう。

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## 自分の研究で使う

同じ手順は、どんなプロジェクトにも使えます。

1. **Dev Containers: Add Dev Container Configuration Files...** を実行し、設定に Claude Code を追加します。
2. *あなたの*プロジェクトが必要とするものをインストールする `Dockerfile` を書くよう、Claude に頼みます。
   ソフトウェアと、重要な場合はバージョンを具体的に指定してください。例えば「R 4.5 と tidyverse および sf パッケージ」、「Python 3.13 と pandas および GDAL のコマンドラインツール」などです。
3. 変更をレビューし、リビルドして、コンテナのターミナルでソフトウェアが動くことを確認します。
4. `.devcontainer` をコミットします。プロジェクトを開いた共同作業者は同じ環境を手に入れ、エージェントも同じ環境を使います。

依存するものの一覧が増えるにつれて、`Dockerfile` はあなたの解析が必要とするものの正確な記録になり、ほかの人があなたの結果を再現するのにも役立ちます。

## コンテナが保護するもの、しないもの

開発コンテナは、エージェントと作業するときの**追加の**安全層として役に立ちますが、完全なものではありません。

| コンテナの中で、エージェントは… | |
|---|---|
| ホームフォルダ、ほかのプロジェクト、`field-notes` の外にあるファイルを見る**ことはできません** | ✅ |
| コンテナにインストールされていない、あなたのコンピュータ上のプログラムを使う**ことはできません** | ✅ |
| プロジェクトフォルダが共有されているので、そのフォルダ内のファイルを変更したり削除したり**できてしまいます** | ⚠️ 元に戻すボタンは引き続き git です |
| インターネットを使う**ことができます** | ⚠️ |
| 設定にある API キーを含め、コンテナ内のほかのものは何でも読む**ことができます** | ⚠️ |

ですから、作業サイクル（コミット、プロンプト、レビュー、検証、コミット）に従い続け、秘密情報や制限のあるデータをプロジェクトにもコンテナにも入れないようにしてください。

::::::::::::::::::::::::::::::::::::: callout

### さらに先へ

- Anthropic は、
  [Claude Code のリファレンス用開発コンテナ](https://code.claude.com/docs/en/devcontainer)
  を公開しています。コンテナがアクセスできるウェブサイトを制限する**ファイアウォール**が追加されています。
  許可の確認を減らしてエージェントに作業させたい経験者向けです。
- コンテナをリビルドしても Claude Code の設定を保持するには、Anthropic の開発コンテナのドキュメントに書かれているように、Docker の**ボリューム**に保存します。
- 開発コンテナはクラウドでも使えます。GitHub Codespaces は、同じ `.devcontainer` フォルダからコンテナをビルドできます。
- イメージ、`Dockerfile`、研究でのコンテナの使い方についてさらに学ぶには、
  [Reproducible Computational Environments Using Containers](https://carpentries-incubator.github.io/docker-introduction/)
  に取り組んでください。特にエピソード
  [Creating Your Own Container Images](https://carpentries-incubator.github.io/docker-introduction/creating-container-images.html)
  がお勧めです。

::::::::::::::::::::::::::::::::::::::::::::::::

## コンテナから出る

自分のコンピュータでの作業に戻るには、左下隅のインジケーターをクリックして **Reopen Folder Locally** を選びます。
ファイルは、最初からあなたの実際のファイルだったので、変わりません。
コンテナ内のプログラム（csvkit、pandoc）は、再びコンテナを開くまで使えなくなります。

::::::::::::::::::::::::::::::::::::: keypoints

- 開発コンテナは、`.devcontainer` 内のファイルで定義された、隔離された Linux 環境で、プロジェクトのツールとエージェントを実行します。
- VS Code は、テンプレートから `devcontainer.json` を作成でき、Extensions ビューから拡張機能を追加できます。
- `Dockerfile` は、プロジェクトのソフトウェアのレシピです。エージェントに書かせることもできますが、レビューし、コンテナをリビルドしてテストしましょう。
- `.devcontainer` をコミットして、共同作業者が同じ環境を手に入れられるようにしましょう。ただし、秘密情報は決して入れないでください。
- コンテナはエージェントがアクセスできる範囲を制限しますが、プロジェクトのファイルは変更できてしまうので、git を使い続けましょう。

::::::::::::::::::::::::::::::::::::::::::::::::
