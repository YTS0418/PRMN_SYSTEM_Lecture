# 06. アプリと DB を Compose で動かす

[📖 Docker の目次](./00_はじめに.md#目次) ｜ [🏠 全体の目次](../README.md#目次)

[← 前へ：05 Dockerfile とイメージ作成](05_Dockerfileとイメージ作成.md) ｜ [次へ：07 チーム開発での使い方 →](07_チーム開発での使い方.md)

## この章のゴール
- `compose.yaml` に、アプリ（`app`）のサービスを加えられる
- コンテナの中から DB へは、`localhost` ではなく**サービス名**で接続すると説明できる
- `application.properties` の値を、**環境変数で上書き**できる
- DB の起動を待ってから、アプリを起動できる（`healthcheck`）

## 目次

1. [全体像](#1-全体像)
2. [app サービスを加える](#2-app-サービスを加える)
3. [設定を環境変数で上書きする](#3-設定を環境変数で上書きする)
4. [DB の起動を待つ](#4-db-の起動を待つ)
5. [起動して確かめる](#5-起動して確かめる)
6. [アプリだけ作り直す](#6-アプリだけ作り直す)
7. [まとめ](#7-まとめ)
8. [よくあるミス](#8-よくあるミス)

---

## 1. 全体像

### この章でやること

[04 章](04_Docker_Compose入門.md)では DB と pgAdmin を、[05 章](05_Dockerfileとイメージ作成.md)ではアプリのイメージを用意しました。この章では、**アプリも Compose に加えて、DB とつないで一緒に動かします**。順番は次のとおりです。

1. アプリ用の設定ファイル `compose.app.yaml` を用意する（2 節）
2. アプリの**接続先**を、コンテナ用に切り替える（3 節）
3. **DB の準備ができてから**アプリが起動するようにする（4 節）
4. 起動して、データが返ってくることを確かめる（5 節）

### 準備

この章のアプリは、成績管理システムの表（学生、科目、履修）を使います。04 章の練習用の表では動かないので、**サンプルリポジトリの `docker/` フォルダ**を使います（clone の手順は、サンプルの [`docker/README.md`](https://github.com/YTS0418/PRMN_SYSTEM_Sample/tree/main/docker)）。

```
PRMN_SYSTEM_Sample/
├── docker/                 ← コマンドはここで実行する
│   ├── compose.yaml        （db と pgadmin）
│   ├── compose.app.yaml    （app を足す）
│   └── .env                （.env.example をコピーして自分で作る）
├── database/db/            （初期データの SQL）
└── architecture/step3-spring/
    ├── Dockerfile          （05 章の Dockerfile）
    ├── pom.xml
    └── src/
```

> [!WARNING]
> 04 章の練習用のコンテナが動いていると、ポートが重なります。先に、練習用のフォルダで `docker compose down` を実行してください。

アプリは、ブラウザなどから受け取った依頼に答える **Web API** です。「学生 1 の成績一覧をください」と URL で頼むと、DB からデータを読んで、**JSON**（データを文字で表す形式）で返します。

### つながり方

```mermaid
flowchart LR
    user["ブラウザ / curl<br>（自分のパソコン）"] -->|"localhost:8080"| app
    subgraph compose["Compose のネットワーク"]
        app["app<br>Spring Boot<br>:8080"] -->|"db:5432"| db[("db<br>PostgreSQL")]
        pga["pgadmin"] -->|"db:5432"| db
    end
```

Compose は、起動するときに**専用のネットワーク**を作り、サービスをすべてそこにつなぎます。このネットワークの中では、**サービス名がそのまま相手の名前**（ホスト名）になります。社内の内線電話で、番号を知らなくても「経理課」と呼べばつながるようなものです。`db` という名前を、Compose がそのコンテナの住所に変換してくれます。

### `localhost` は「自分自身」

ここが、いちばんつまずきやすい点です。**`localhost` は、「それを使っている本人」を指します**。コンテナは、1 つ 1 つが独立したコンピュータのように扱われます。

| 誰が `localhost:5432` と言うか | 指している場所 | DB に届くか |
|---|---|---|
| 自分のパソコン（IDE のアプリや psql） | 自分のパソコン。`ports:` で `db` につながっている | **届く** |
| `app` コンテナ | `app` コンテナ自身。中に DB は無い | **届かない** |
| `db` コンテナ | `db` コンテナ自身 | 届く（自分が DB だから） |

そのため、アプリのコードは変えずに、**接続先の設定だけ**を変えます。

| アプリの動かし方 | 接続先 |
|---|---|
| IDE で動かしたアプリ → Compose の DB | `jdbc:postgresql://localhost:5432/grades_db` |
| **コンテナの**アプリ → Compose の DB | `jdbc:postgresql://db:5432/grades_db` |

この文字列は、`jdbc:postgresql://ホスト名:ポート/データベース名` という形です（**JDBC** は、Java から DB を使うための共通の仕組みです）。違うのは、ホスト名の部分だけです。

## 2. app サービスを加える

サンプルでは、アプリの設定を、`compose.yaml` とは別の `compose.app.yaml` に分けています。理由は、**使う場面が 2 通りある**からです。

- アプリを IDE で開発するとき：DB と pgAdmin だけ欲しい → `compose.yaml` だけを使う
- 全部コンテナで動かすとき：アプリも欲しい → `compose.yaml` に `compose.app.yaml` を**重ねて**使う

`compose.app.yaml`：

```yaml
services:
  app:
    build: ../architecture/step3-spring
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/grades_db
      SPRING_DATASOURCE_USERNAME: postgres
      DB_PASSWORD: ${POSTGRES_PASSWORD:?.env に POSTGRES_PASSWORD を設定してください}
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      db:
        condition: service_healthy
```

| 部分 | 意味 |
|---|---|
| `build: ../architecture/step3-spring` | イメージを、このフォルダの Dockerfile から作る（[05 章](05_Dockerfileとイメージ作成.md)）。`image:` の代わりに書く |
| `services:` の `app:` | `app` という名前のサービスを足す |
| `environment:` | アプリに渡す**環境変数**（プログラムに外から渡す、名前の付いた値）。詳しくは[3 節](#3-設定を環境変数で上書きする) |
| `ports:` | `127.0.0.1:8080:8080`。このパソコンのブラウザなどから、アプリに接続できるようにする |
| `depends_on` | `db` が**健康**になるまで、起動を待つ（[4 節](#4-db-の起動を待つ)） |

2 つのファイルを重ねて起動します。

```bash
docker compose -f compose.yaml -f compose.app.yaml up -d --build
```

| 部分 | 意味 |
|---|---|
| `-f ファイル名` | 使う Compose ファイルを指定する（指定しないと `compose.yaml` だけ） |
| `up -d` | まとめて起動し、バックグラウンドで動かす |
| `--build` | 起動の前に、イメージを作り直す |

`image:` と `build:` の違いは、イメージの手に入れ方です。`image:` は**できあがったイメージを取ってくる**指定、`build:` は**指定したフォルダの `Dockerfile` から自分で作る**指定です。

### 重ねるとどうなるか

`-f` を複数並べると、**後ろのファイルの内容が、前のファイルに足されて** 1 つの設定になります。イメージとしては、次のようになります（要点だけ）。

```yaml
services:
  db:          # compose.yaml から
    image: postgres:18
  pgadmin:     # compose.yaml から
    image: dpage/pgadmin4:latest
  app:         # compose.app.yaml から足された
    build: ../architecture/step3-spring
```

実際の合成結果は、`docker compose -f compose.yaml -f compose.app.yaml config` で確認できます（**`.env` のパスワードも表示される**ので、画面を共有しているときは注意してください）。

> [!TIP]
> 毎回 `-f` を 2 つ打つのは面倒です。`.env` に `COMPOSE_FILE=compose.yaml:compose.app.yaml` と書くと、`docker compose up -d --build` だけで、2 つが合成されます（Windows では区切りが `;` です）。

## 3. 設定を環境変数で上書きする

Spring Boot のアプリは、接続先などの設定を、`application.properties` というファイルに書きます（サンプルでは `src/main/resources/` にあります。詳しくは[4 層アーキテクチャ編 07 章](../4層アーキテクチャ/07_Spring_Bootで書き直す.md#4-設定ファイル)）。中身は次のとおりです。

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/grades_db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
```

1 行目の接続先が `localhost` なので、このままコンテナで動かすと DB に届きません。3 行目の `${DB_PASSWORD}` は、「**環境変数 `DB_PASSWORD` の値をここに入れる**」という書き方です。

ファイルを書き換える必要はありません。Spring Boot には、**環境変数で、設定ファイルの値を上書きできる**決まりがあります。プロパティ名を、**大文字にして、`.` を `_` に変える**と、その名前の環境変数が優先されます。

| `application.properties` | 環境変数 |
|---|---|
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD`（このアプリでは、下の注記のとおり `DB_PASSWORD` で渡す） |
| `server.port` | `SERVER_PORT` |

これで、**同じ jar**（同じイメージ）のまま、IDE では `localhost`、Compose では `db` と、**環境ごとに接続先を切り替えられます**。設定を変えるたびに、イメージを作り直す必要はありません。

```mermaid
flowchart LR
    jar["同じ jar"]
    jar -->|"IDE で実行<br>上書きなし"| a["接続先は<br>localhost:5432"]
    jar -->|"Compose で実行<br>SPRING_DATASOURCE_URL を指定"| b["接続先は<br>db:5432"]
```

値の流れは、次のとおりです。`.env` に書いたパスワードが、`db` と `app` の両方に渡るので、一致します。

```mermaid
flowchart LR
    env[".env<br>POSTGRES_PASSWORD"] -->|"POSTGRES_PASSWORD"| db["db コンテナ<br>（このパスワードで DB を作る）"]
    env -->|"DB_PASSWORD"| app["app コンテナ<br>（このパスワードで接続する）"]
```

> [!NOTE]
> **このアプリは、パスワードを `DB_PASSWORD` で受け取ります**。`application.properties` が `${DB_PASSWORD}` と書いていて、アプリの起動処理も、最初に環境変数 `DB_PASSWORD` があるかを確かめるためです（無いと、`環境変数 DB_PASSWORD が設定されていません` と表示して、起動せずに終わります）。そのため、`compose.app.yaml` では、`SPRING_DATASOURCE_PASSWORD` ではなく **`DB_PASSWORD`** にパスワードを入れます。値は、`.env` の `POSTGRES_PASSWORD` と同じです。

> [!NOTE]
> 上書きの優先順位や、書き方の詳細は、[Spring Boot Docs「Externalized Configuration」](https://docs.spring.io/spring-boot/reference/features/external-config.html)にあります（閲覧日：2026-11-19）。

> [!CAUTION]
> **セキュリティの視点**：パスワードは、**イメージの中にも、`compose.yaml` にも書きません**。`.env` から `${POSTGRES_PASSWORD}` で渡します（[04 章 6 節](04_Docker_Compose入門.md#6-パスワードを-env-に分ける)）。`docker inspect` や、環境変数の一覧には、値が見えるので、**コンテナに入れる人を限る**ことも大切です（[08 章](08_本番デプロイの考え方.md#3-秘密情報の扱い)）。

## 4. DB の起動を待つ

「`app` は `db` の後に起動する」と書くだけなら、`depends_on` で足ります。しかし、`depends_on` だけでは、`db` の**コンテナが起動した**ことしか待ちません。PostgreSQL が**接続を受け付けるまで**には、さらに数秒かかります（初回は、表の作成も行うので、もっとかかります）。

| 順 | `db` の中 | 何も工夫しない場合の `app` |
|---|---|---|
| 1 | コンテナが起動する | コンテナが起動する |
| 2 | PostgreSQL が準備中 | 接続しようとする → **拒否される** |
| 3 | 接続を受け付け始める | すでに失敗して終了している |

そこで、`db` に **ヘルスチェック**（定期的に「使える状態か」を調べる仕組み）を付けます。サンプルの `compose.yaml` には、最初から書いてあります。「`pg_isready` が成功したら、健康」と定義します。

`compose.yaml` の `db` に追加：

```yaml
  db:
    image: postgres:18
    # ...（省略）
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d grades_db"]
      interval: 5s
      timeout: 3s
      retries: 10
```

| 部分 | 意味 |
|---|---|
| `test` | 健康かを調べるコマンド。成功すれば健康 |
| `CMD-SHELL` | 後ろの文字列を、コンテナの中のシェル（コマンドを実行する仕組み）で実行する指定 |
| `pg_isready -U postgres -d grades_db` | PostgreSQL に付属する、「接続を受け付けられるか」を調べるツール |
| `interval: 5s` | 5 秒ごとに調べる |
| `timeout: 3s` | 3 秒で返事が無ければ、その回は失敗 |
| `retries: 10` | 10 回続けて失敗したら、不健康（unhealthy）とする |

`app` の `depends_on` で `condition: service_healthy` と書くと、**`db` が健康になってから、`app` が起動**します。状態は、`starting`（確認中）→ `healthy`（健康）と変わります。

```mermaid
sequenceDiagram
    participant C as Compose
    participant D as db
    participant A as app
    C->>D: 起動
    loop 5 秒ごと
        C->>D: pg_isready
        D-->>C: まだ（starting）
    end
    D-->>C: OK（healthy）
    C->>A: 起動
    A->>D: 接続
```

## 5. 起動して確かめる

`docker/` フォルダで、まず `.env` を作ります（作成済みなら不要です）。コピーしたら、エディタで開いて、`POSTGRES_PASSWORD` と `PGADMIN_PASSWORD` に自分で決めた値を入れます。

```bash
cp .env.example .env     # Windows の PowerShell なら Copy-Item .env.example .env
```

起動して、状態を見ます。初回は、ライブラリのダウンロードとビルドがあるので、数分かかります。

```bash
docker compose -f compose.yaml -f compose.app.yaml up -d --build
docker compose -f compose.yaml -f compose.app.yaml ps
```

`STATUS` が、`db` は `healthy`、`app` は `running`（`Up`）になれば成功です。アプリのログを見ます。

```bash
docker compose -f compose.yaml -f compose.app.yaml logs -f app
```

> [!WARNING]
> `ps`、`logs`、`down` などにも、**起動したときと同じ `-f` が必要**です。付けないと、`compose.yaml` だけを見るので、`no such service: app` になります。毎回打つのが面倒なら、[2 節](#2-app-サービスを加える)の TIP の `COMPOSE_FILE` を使います。

ログの終わりのほうに、`Started 成績管理アプリ in ... seconds` と出れば、起動しています（`Ctrl + C` でログの表示を止めても、アプリは動いたままです）。[4 層アーキテクチャ編 07 章 10 節](../4層アーキテクチャ/07_Spring_Bootで書き直す.md#10-動かして確かめる)の `curl` で、確かめます。

```bash
curl http://localhost:8080/students/1/transcript
```

> [!WARNING]
> **Windows の PowerShell では、`curl.exe` と打ちます**。PowerShell の `curl` は、本物の curl ではなく、`Invoke-WebRequest` の別名です。`curl` のままだと、日本語が文字化けしたり、`StatusCode` などの一覧が表示されたりします。Git Bash や macOS では、`curl` のままで動きます。
>
> ```powershell
> curl.exe http://localhost:8080/students/1/transcript
> ```

`curl` は、URL にアクセスして、返ってきた内容を表示するコマンドです。ブラウザで同じ URL を開いても確認できます。

学生 1 の成績一覧（JSON）が返れば、**コンテナのアプリが、コンテナの DB にアクセスできています**。

```json
{"studentName":"Taro","lines":[{"courseTitle":"プログラミング基礎","credits":2,"academicYear":2024,"score":80,"passed":true},{"courseTitle":"データベース","credits":2,"academicYear":2025,"score":72,"passed":true},{"courseTitle":"線形代数","credits":4,"academicYear":2024,"score":55,"passed":false}],"average":69.0}
```

> [!NOTE]
> このアプリには、`GET /students`（学生の一覧）はありません。ブラウザや `curl` で `/students` だけを開くと、`405 Method Not Allowed` になります。使える URL は、4 層アーキテクチャ編 07 章 10 節にあります。

### うまくいかないとき

上から順に確認すると、原因を絞れます。

| 順 | 確認すること | コマンド | 問題があるときに見る場所 |
|---|---|---|---|
| 1 | 3 つとも動いているか | `ps`（`-a` を付けると停止中も表示） | `app` が `Exited` なら 2 へ |
| 2 | アプリは何と言っているか | `logs app` | `Caused by:` の行、日本語のエラー |
| 3 | DB は健康か | `ps` の `db` の `STATUS` | `logs db` |
| 4 | 設定は思ったとおりか | `config` | 接続先が `db` か、`.env` の値が入っているか |

コマンドは、どれも `docker compose -f compose.yaml -f compose.app.yaml` の後ろに続けます。症状ごとの対処は、[8 節](#8-よくあるミス)にあります。

<!-- 📷 SS: ../images/docker/desktop/dkr-06-01-compose-app.png -->
> 📷 **スクショ指定：`dkr-06-01-compose-app.png`**
> - 画面：Docker Desktop の「Containers」画面で、`db`（healthy）、`pgadmin`、`app` の 3 つが動いている状態
> - 強調：3 つのサービス名と、`db` の healthy の表示を赤枠で囲む

## 6. アプリだけ作り直す

jar はイメージの中に入っているので、コードを書き換えただけでは、動いているアプリは変わりません。**イメージを作り直す**必要があります。コードを直したあと、**`app` だけ**作り直して起動し直すには、サービス名を付けます。DB は、そのまま動き続けます。

```bash
docker compose -f compose.yaml -f compose.app.yaml up -d --build app
```

> [!TIP]
> 開発中に何度もコードを直すときは、毎回イメージを作り直すと遅くなります。**DB だけ Compose、アプリは IDE で動かす**やり方が便利です（[07 章](07_チーム開発での使い方.md#1-2-つの使い方)）。

## 7. まとめ

| やったこと | 書いた場所 | 理由 |
|---|---|---|
| `app` サービスを足した | `compose.app.yaml` の `build:` | 自分のアプリのイメージを作って動かす |
| 接続先を `db` にした | `SPRING_DATASOURCE_URL` | コンテナの `localhost` は、そのコンテナ自身 |
| パスワードを渡した | `DB_PASSWORD: ${POSTGRES_PASSWORD}` | イメージやファイルに書かず、`.env` から渡す |
| アプリをパソコンに公開した | `ports:` の `127.0.0.1:8080:8080` | このパソコンのブラウザから使う |
| DB の準備を待つようにした | `healthcheck` と `condition: service_healthy` | 起動しただけの DB には、まだ接続できない |

## 8. よくあるミス

| ミス | 原因・対処 |
|---|---|
| `Connection refused`（アプリのログ） | 接続先が `localhost` のまま。`SPRING_DATASOURCE_URL` を、`db` を指すようにする |
| `password authentication failed` | `.env` の `POSTGRES_PASSWORD` が、**DB の初回作成時**と違う。ボリュームのデータは、最初のパスワードで作られている。`down -v` で作り直す |
| `UnknownHostException: db` | `app` と `db` が、**別の Compose プロジェクト**にいる。2 つの `compose` ファイルを、**同じコマンドで**重ねて起動する |
| 環境変数を変えたのに、反映されない | `up -d` を、もう一度実行する（設定が変わったコンテナだけ、作り直される）。イメージの中身を変えたときは `--build` を付ける |
| `app` が `db` より先に起動して失敗する | `healthcheck` と `condition: service_healthy` が無い |
| 8080 番ポートが使用中 | IDE で動かしたアプリが、まだ動いている。停止する |
| `no such service: app` | `-f compose.yaml -f compose.app.yaml` を付け忘れた（`ps`・`logs`・`down` にも必要） |
| `環境変数 DB_PASSWORD が設定されていません`（`app` のログ） | `compose.app.yaml` で、パスワードを `DB_PASSWORD` で渡していない（`SPRING_DATASOURCE_PASSWORD` だけでは足りない）。[3 節](#3-設定を環境変数で上書きする)の注記を見る |
| `405 Method Not Allowed` | URL が違う。`/students` ではなく `/students/1/transcript` を使う |
| PowerShell で、日本語が文字化けする / `StatusCode` の一覧が出る | `curl` ではなく **`curl.exe`** を使う（[5 節](#5-起動して確かめる)） |
| `compose.app.yaml` の変更が `compose.yaml` と食い違う | `docker compose -f compose.yaml -f compose.app.yaml config` で、**合成した結果**を確認する |

---

[← 前へ：05 Dockerfile とイメージ作成](05_Dockerfileとイメージ作成.md) ｜ [次へ：07 チーム開発での使い方 →](07_チーム開発での使い方.md)

[📖 Docker の目次](./00_はじめに.md#目次) ｜ [🏠 全体の目次](../README.md#目次)
