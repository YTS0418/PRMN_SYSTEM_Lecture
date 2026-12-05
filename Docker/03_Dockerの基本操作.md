# 03. Docker の基本操作

[📖 Docker の目次](./00_はじめに.md#目次) ｜ [🏠 全体の目次](../README.md#目次)

[← 前へ：02 Docker 導入](02_Docker導入.md) ｜ [次へ：04 Docker Compose 入門 →](04_Docker_Compose入門.md)

## この章のゴール
- `docker run` で PostgreSQL のコンテナを起動し、`psql` で接続できる
- コンテナの一覧・停止・削除・ログの確認ができる
- ポートの公開と、環境変数の渡し方を説明できる
- **ボリューム**を**マウント**して、コンテナを消してもデータを残せる

## 目次

1. [PostgreSQL を起動する](#1-postgresql-を起動する)
2. [コンテナを操作する](#2-コンテナを操作する)
3. [コンテナの中で psql を使う](#3-コンテナの中で-psql-を使う)
4. [ポートを公開する](#4-ポートを公開する)
5. [ボリュームをマウントしてデータを残す](#5-ボリュームをマウントしてデータを残す)
6. [コマンド一覧](#6-コマンド一覧)
7. [よくあるミス](#7-よくあるミス)

---

## 1. PostgreSQL を起動する

**PostgreSQL**（ポストグレスキューエル）は、データを表の形で保存する**データベース**のソフトです。パソコンにインストールしなくても、次の 1 行で、コンテナとして動かせます。長いので、部品に分けて読み解きます。

```bash
docker run --name grades-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=grades_db -p 127.0.0.1:5432:5432 -d postgres:18
```

| 部分 | 意味 |
|---|---|
| `docker run` | イメージからコンテナを作って起動する |
| `--name grades-pg` | コンテナに名前を付ける（省略すると、ランダムな名前になる） |
| `-e POSTGRES_PASSWORD=postgres` | **環境変数**を渡す。`postgres` ユーザーのパスワードになる（**必須**） |
| `-e POSTGRES_DB=grades_db` | 起動時に、このデータベースを作る |
| `-p 127.0.0.1:5432:5432` | コンテナのポートに、**このパソコンからだけ**接続できるようにする（[4 節](#4-ポートを公開する)） |
| `-d` | **バックグラウンド**で動かす（ターミナルを占有しない） |
| `postgres:18` | 使うイメージ（名前:タグ） |

初回は、イメージの取得（pull）が行われます。`Pulling from library/postgres` のように表示されるので、終わるまで待ちます。

> [!NOTE]
> PostgreSQL のイメージの設定項目（環境変数など）は、[Docker Hub の postgres のページ](https://hub.docker.com/_/postgres)にまとまっています（閲覧日：2026-11-19）。

## 2. コンテナを操作する

```bash
docker ps
```

**動いている**コンテナの一覧です。`STATUS` が `Up` なら動いています。停止中も含めて見るときは `docker ps -a` です。

```bash
docker logs grades-pg
```

コンテナのログを見ます。`database system is ready to accept connections` と出れば、起動できています。`-f` を付けると、新しいログを流し続けます（終了は `Ctrl + C`）。

```bash
docker stop grades-pg     # 停止
docker start grades-pg    # 再開
docker rm grades-pg       # 削除（先に停止が必要）
```

> [!WARNING]
> `docker rm` で**コンテナを消すと、中のデータも消えます**（[5 節](#5-ボリュームをマウントしてデータを残す)のボリュームを使っていない場合）。`docker stop` では消えません。

イメージの一覧と削除は、次のとおりです。

```bash
docker images             # 手元のイメージの一覧
docker rmi postgres:18    # イメージの削除（それを使うコンテナが無いとき）
```

<!-- 📷 SS: ../images/docker/desktop/dkr-03-01-docker-ps.png -->
> 📷 **スクショ指定：`dkr-03-01-docker-ps.png`**
> - 画面：ターミナルで `docker ps` を実行し、`grades-pg` が `Up` で表示された状態
> - 強調：`grades-pg` の行（IMAGE、STATUS、PORTS）を赤枠で囲む

## 3. コンテナの中で psql を使う

### psql とは

データベースは、画面を持たず、裏で動き続けるソフトです。中のデータを見たり変えたりするには、**接続して命令を送る道具**が要ります。その代表が **psql**（ピーエスキューエル）です。psql は PostgreSQL に付属するツールで、**ターミナルで SQL（データベースへの命令を書く言語）を打ち込む**と、結果が文字で返ってきます。

`postgres` のイメージには、データベース本体と一緒に psql も入っています。そのため、**パソコンに何もインストールしていなくても**、コンテナの中の psql を使えます。

### 接続する

`docker exec` は、**動いているコンテナの中**でコマンドを実行する命令です。これで、コンテナの中の psql を起動します。

```bash
docker exec -it grades-pg psql -U postgres -d grades_db
```

| 部分 | 意味 |
|---|---|
| `docker exec` | 動いているコンテナの中でコマンドを実行する |
| `-it` | キーボード入力を受け付ける（対話モード）。`psql` のように入力が必要なときに付ける |
| `grades-pg` | 対象のコンテナ名 |
| `psql` | コンテナの中で実行するコマンド |
| `-U postgres` | **ユーザー名** `postgres` で接続する |
| `-d grades_db` | **データベース** `grades_db` に接続する |

`grades_db=#` と表示されれば、接続できています。ここからは、ターミナルではなく psql に命令を打ちます。試してみましょう。

```sql
SELECT version();
```

PostgreSQL のバージョンが 1 行表示されます。**SQL の文は、最後に `;` を付けます**（付け忘れると、続きの入力を待つ状態になります。`;` だけを打って Enter を押せば実行されます）。

`\` で始まるものは、SQL ではなく psql 専用の命令です（`;` は不要です）。

| 命令 | 内容 |
|---|---|
| `\dt` | テーブル（表）の一覧 |
| `\d テーブル名` | テーブルの列の一覧 |
| `\q` | psql を終了する |

`\q` で終了すると、ターミナルに戻ります。終了するのは psql だけで、**コンテナは動いたまま**です。

> [!TIP]
> パソコンに psql や pgAdmin（ブラウザや画面で操作する道具）が入っていれば、`localhost:5432` にも接続できます。ユーザー名は `postgres`、パスワードは `-e` で指定したものです。psql と pgAdmin の使い方をもっと知りたいときは、[データベース編 07 章](../データベース/07_PostgreSQL環境構築.md)にあります。

### SQL ファイルを流し込む

SQL をファイルにまとめておくと、何度でも同じ操作ができます。作業用のフォルダに、`schema.sql` というファイルを作り、次の内容を書きます。

```sql
CREATE TABLE memos (
    id   SERIAL PRIMARY KEY,
    body TEXT NOT NULL
);

INSERT INTO memos (body) VALUES ('Docker の練習');
```

`memos` という表を作り、1 行を追加する SQL です。そのフォルダで、次を実行します。

```bash
docker exec -i grades-pg psql -U postgres -d grades_db < schema.sql
```

`CREATE TABLE` と `INSERT 0 1` が表示されれば成功です。確認します。

```bash
docker exec grades-pg psql -U postgres -d grades_db -c "SELECT * FROM memos;"
```

`-c` は、psql に対話させず、指定した SQL を 1 回だけ実行させる指定です。`Docker の練習` の行が表示されます。

> [!NOTE]
> `-i` だけ（`-t` なし）にするのは、ファイルの内容を**入力として渡す**ためです。`<` は「右のファイルの中身を、左のコマンドに入力する」という意味です。PowerShell では `<` が使えないので、`Get-Content -Encoding UTF8 schema.sql | docker exec -i grades-pg psql -U postgres -d grades_db` と書きます（日本語が文字化けするときは、先に `$OutputEncoding = [System.Text.Encoding]::UTF8` を実行します）。

## 4. ポートを公開する

コンテナの中は、**パソコンとは別のネットワーク**です。そのままでは、パソコンから接続できません。`-p` で、**パソコン側のポート**と**コンテナ側のポート**をつなぎます。

**ポート**は、1 台のコンピュータの中で、どのソフトあての通信かを区別する**番号**です。建物の「部屋番号」にあたります。PostgreSQL は、ふつう 5432 番で待っています。

```
-p 127.0.0.1:5432:5432
   └ パソコン側のアドレス:ポート : コンテナ側のポート
```

```mermaid
flowchart LR
    subgraph PC["自分のパソコン"]
        client["psql / pgAdmin / アプリ"] -->|"localhost:5432"| port["127.0.0.1:5432"]
    end
    port ==>|"-p でつなぐ"| ct["コンテナ内の PostgreSQL<br>ポート 5432"]
```

### なぜ 127.0.0.1 を付けるのか

コンピュータには、通信の入口がいくつかあります。Wi-Fi につなぐ入口、有線の入口、そして**自分自身にだけつながる入口**です。

- **`127.0.0.1`** は、「**このパソコン自身**」を指す特別な住所（IP アドレス）です。ここあての通信は、パソコンの外に出ません
- **`localhost`** は、その住所に付いた名前です（ふつうは `127.0.0.1` と同じ意味です）

`-p` の左側に住所を書くと、**その入口でだけ**待ち受けます。書かないと、**すべての入口**（`0.0.0.0` と表示されます）で待ち受けます。

| 書き方 | 接続できる人 |
|---|---|
| `-p 127.0.0.1:5432:5432` | **このパソコンだけ** |
| `-p 5432:5432` | このパソコンに加えて、**同じネットワークにいるほかの人** |

```mermaid
flowchart LR
    me["自分のパソコンのアプリ"] -->|"127.0.0.1:5432 ○"| db[("DB コンテナ")]
    other["同じ Wi-Fi の<br>ほかのパソコン"] -.->|"127.0.0.1 を付けると届かない ×"| db
```

たとえば、大学やカフェの Wi-Fi には、知らない人も接続しています。`127.0.0.1:` を付けないと、条件によっては、その人たちがあなたの DB に接続を試せます。学習用の DB は、**自分のパソコンから使えれば足りる**ので、`127.0.0.1` に限定します。

### ポート番号を変える

すでに別の PostgreSQL が 5432 番を使っているときは、パソコン側だけ変えます（`-p 127.0.0.1:5433:5432`）。接続するときは `localhost:5433` を使います。

> [!CAUTION]
> **セキュリティの視点**：`-p 5432:5432` のように `127.0.0.1:` を**付けない**と、同じネットワークにあるほかのコンピュータからも接続できる状態になります。簡単なパスワードの DB が外から見える状態は、自動で探し回るプログラムに見つかり、データを盗まれたり消されたりするおそれがあります。Docker 公式のドキュメントも、ポートの公開は既定では安全でないと注意しています（[Docker Docs「Port publishing and mapping」](https://docs.docker.com/engine/network/port-publishing/)、閲覧日：2026-11-19）。**学習では必ず `127.0.0.1:` を付けてください。**

## 5. ボリュームをマウントしてデータを残す

コンテナを削除すると、中のデータは消えます。DB のデータを残すには、データを**コンテナの外**に置きます。そのための仕組みが、**ボリューム**と**マウント**です。

| 言葉 | 意味 |
|---|---|
| **ボリューム** | コンテナの外に作られる、Docker が管理する保存場所 |
| **マウント** | 外の保存場所を、コンテナの中の**あるフォルダとして使えるように取り付ける**こと |

USB メモリをパソコンに差すと、フォルダのように読み書きできます。パソコンが壊れても、USB メモリの中身は残ります。ボリュームのマウントも、これに似ています。

[1 節](#1-postgresql-を起動する)のコンテナが残っている場合は、先に `docker rm -f grades-pg` で削除してから、次を実行します。

```bash
docker run --name grades-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=grades_db -p 127.0.0.1:5432:5432 -v grades-pgdata:/var/lib/postgresql -d postgres:18
```

増えたのは `-v grades-pgdata:/var/lib/postgresql` だけです。`-v` は、マウントを指定します。

```
-v grades-pgdata:/var/lib/postgresql
   └ ボリューム名 : コンテナの中のマウント先
```

「`grades-pgdata` という名前のボリュームを、コンテナの `/var/lib/postgresql` にマウントする」という意味です。ボリュームが無ければ、自動で作られます。`/var/lib/postgresql` は、PostgreSQL がデータを書き込むフォルダです。

```mermaid
flowchart LR
    subgraph ct["コンテナ（消すと中身は消える）"]
        pg["PostgreSQL"]
    end
    vol[("ボリューム<br>grades-pgdata<br>（コンテナを消しても残る）")]
    pg <-->|"/var/lib/postgresql に<br>マウント"| vol
```

PostgreSQL は、自分のフォルダに書いているつもりですが、実際の書き込み先はコンテナの外のボリュームです。

### 残ることを確かめる

データを書いてから、コンテナを削除し、同じコマンドでもう一度作ります。**前のデータがそのまま見えます**。

```bash
docker exec grades-pg psql -U postgres -d grades_db -c "CREATE TABLE test (name TEXT);"
docker rm -f grades-pg        # -f は、動いたままでも削除する
docker run --name grades-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=grades_db -p 127.0.0.1:5432:5432 -v grades-pgdata:/var/lib/postgresql -d postgres:18
docker exec grades-pg psql -U postgres -d grades_db -c "\dt"
```

最後の命令で、`test` の表が表示されれば、データが残っています。作り直した直後は、PostgreSQL の起動に数秒かかるので、接続エラーになったら少し待って、もう一度実行します。

### ボリュームの確認と削除

```bash
docker volume ls                    # ボリュームの一覧
docker volume rm grades-pgdata      # 削除（中のデータも消える。使っているコンテナを先に削除する）
```

> [!WARNING]
> **PostgreSQL 17 以前**のイメージでは、マウント先が `/var/lib/postgresql/data` でした。**18 から `/var/lib/postgresql` に変わりました**（データの置き場所が、バージョンごとのフォルダになったため）。古い記事の `-v ...:/var/lib/postgresql/data` をそのまま `postgres:18` で使うと、データが残らなかったり、起動に失敗したりすることがあります（[Docker Hub「postgres」](https://hub.docker.com/_/postgres)、閲覧日：2026-11-19）。また、17 以前のデータが入ったボリュームを 18 で開くことはできません。**ボリューム名も、バージョンごとに分けて**おくと安全です。

### もう 1 つのマウント：バインドマウント

マウントには、ボリュームのほかに、**パソコンのフォルダやファイルを、そのままコンテナに取り付ける**方法もあります。これを**バインドマウント**と呼びます。

| | ボリュームのマウント | バインドマウント |
|---|---|---|
| 実体の場所 | Docker が管理する場所 | 自分で選んだ、パソコンのフォルダ・ファイル |
| 書き方の例 | `-v grades-pgdata:/var/lib/postgresql` | `-v ./db:/docker-entrypoint-initdb.d` |
| 左側の見分け方 | **名前**だけ | `./` や `/` で始まる**パス** |
| 向く用途 | DB のデータの保存 | 自分で書いた SQL や設定ファイルを渡す |

バインドマウントは、[04 章](04_Docker_Compose入門.md#4-初期データを自動で入れる)で、初期データの SQL を渡すときに使います。

## 6. コマンド一覧

| コマンド | 内容 |
|---|---|
| `docker run` | イメージからコンテナを作って起動する |
| `docker ps` / `docker ps -a` | 動いている / すべてのコンテナの一覧 |
| `docker logs コンテナ名` | ログを見る（`-f` で追いかける） |
| `docker exec -it コンテナ名 コマンド` | 動いているコンテナの中でコマンドを実行する |
| `docker stop` / `start` / `restart` | 停止 / 開始 / 再起動 |
| `docker rm コンテナ名` | コンテナを削除（`-f` で強制） |
| `docker images` / `docker rmi` | イメージの一覧 / 削除 |
| `docker pull イメージ名:タグ` | イメージを取得する |
| `docker volume ls` / `rm` | ボリュームの一覧 / 削除 |
| `docker --help`、`docker run --help` | ヘルプ |

## 7. よくあるミス

| ミス | 原因・対処 |
|---|---|
| `Conflict. The container name "/grades-pg" is already in use` | 同じ名前のコンテナがすでにある。`docker rm grades-pg` で消すか、`docker start grades-pg` で再開する |
| `port is already allocated`、`address already in use` | パソコン側の 5432 番が使用中。パソコンに入れた PostgreSQL が動いているか、別のコンテナが使っている。`-p 127.0.0.1:5433:5432` のように変える |
| コンテナがすぐ終了する（`docker ps` に出ない） | `docker logs コンテナ名` で原因を見る。`POSTGRES_PASSWORD` の付け忘れが多い |
| 環境変数 `POSTGRES_PASSWORD` を変えたのにパスワードが変わらない | ボリュームに**すでにデータがある**と、初回起動時の設定は使われない。ボリュームを消して作り直す（データも消える） |
| `docker rm` したらデータが消えた | ボリュームを使っていなかった。[5 節](#5-ボリュームをマウントしてデータを残す)のとおり `-v` を付ける |
| `docker exec` で `the input device is not a TTY` | Git Bash の端末（MinTTY）では、対話モードが使えないことがある。`winpty docker exec -it ...` を試すか、PowerShell / コマンドプロンプトで実行する |
| `docker exec` で `No such container` | コンテナが停止している。`docker ps -a` で確認して `docker start` する |

---

[← 前へ：02 Docker 導入](02_Docker導入.md) ｜ [次へ：04 Docker Compose 入門 →](04_Docker_Compose入門.md)

[📖 Docker の目次](./00_はじめに.md#目次) ｜ [🏠 全体の目次](../README.md#目次)
