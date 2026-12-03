# 03. Maven でビルドする

[📖 開発環境・品質の目次](./00_はじめに.md#目次) ｜ [🏠 全体の目次](../README.md#目次)

[← 前へ：02 開発環境をそろえる](02_開発環境をそろえる.md) ｜ [次へ：04 単体テストを書く →](04_単体テストを書く.md)

## この章のゴール
- **ビルドツール**が何をしてくれるのかを説明できる
- `pom.xml` の主な部分を読める
- `compile`・`test`・`package` の違いと順番を説明できる
- IntelliJ IDEA の Maven の画面と、`./mvnw` のコマンドの対応が分かる
- `-DskipTests` を使ってよい場面を判断できる

## 目次

1. [ビルドツールとは](#1-ビルドツールとは)
2. [Maven Wrapper](#2-maven-wrapper)
3. [`pom.xml` を読む](#3-pomxml-を読む)
4. [ビルドの流れ](#4-ビルドの流れ)
5. [IntelliJ IDEA とコマンドの対応](#5-intellij-idea-とコマンドの対応)
6. [テストを飛ばす指定](#6-テストを飛ばす指定)
7. [エラーの読み方](#7-エラーの読み方)
8. [よくあるミス](#8-よくあるミス)

---

## 1. ビルドツールとは

ソースコードから、動くアプリを作る作業を**ビルド**といいます。ビルドには、コンパイル、ライブラリの用意、テスト、`jar` ファイルの作成などがあります。これを手作業ではなく、**決まった手順で自動で行う**のが、**ビルドツール**です。サンプルは **Maven** を使います。

| Maven がすること | 手作業の場合 |
|---|---|
| ライブラリをダウンロードする | 1 つずつ探して、置く。バージョンが人によってずれる |
| 正しい順番でビルドする | コマンドを覚えて、順に実行する |
| テストを実行する | テストを 1 つずつ実行する |
| `jar` にまとめる | ファイルを集めてまとめる |

Maven の設定は `pom.xml` に書きます。Git に載っているので、**全員のパソコンと CI で、同じ手順になります**。

## 2. Maven Wrapper

サンプルのフォルダには、`mvnw`（Windows は `mvnw.cmd`）があります。これは **Maven Wrapper** で、**決まったバージョンの Maven を、自動で用意して実行する**仕組みです。

| コマンド | 使う Maven |
|---|---|
| `mvn test` | 自分のパソコンに入れた Maven（バージョンは人による） |
| `./mvnw test` | **プロジェクトが指定したバージョン**（`.mvn/wrapper/maven-wrapper.properties`） |

この資料では `./mvnw` を使います。Maven を自分で入れる必要はありません。Windows では次のように読み替えます。

| 環境 | コマンド |
|---|---|
| macOS / Linux / Git Bash | `./mvnw test` |
| Windows コマンドプロンプト | `mvnw.cmd test` |
| Windows PowerShell | `.\mvnw.cmd test` |

> [!NOTE]
> 初回は、Maven とライブラリをダウンロードするので、時間がかかります。2 回目からは、手元に保存されたもの（`~/.m2/`）を使います。

## 3. `pom.xml` を読む

サンプルの [`pom.xml`](https://github.com/YTS0418/PRMN_SYSTEM_Sample/blob/main/architecture/step3-spring/pom.xml) は、大きく次の部分でできています。

| 部分 | 書いてあること |
|---|---|
| `<parent>` | 土台にする設定。**Spring Boot のバージョン**を指定する |
| `<groupId>`、`<artifactId>`、`<version>` | このプロジェクトの名前とバージョン |
| `<properties>` | 設定値。`java.version` など |
| `<dependencies>` | 使うライブラリ（**依存関係**） |
| `<build>` の `<plugins>` | ビルドの作業を追加・調整する部品（**プラグイン**） |

### 依存関係

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

`<version>` がないのは、`<parent>` の Spring Boot が、**組み合わせて動くバージョン**を決めているためです。Spring Boot 4.1.2 の場合、テストに使うライブラリは次のバージョンになります。

| ライブラリ | 役割 | バージョン |
|---|---|---|
| **JUnit**（Jupiter） | テストを書いて実行する | 6.0.3 |
| **AssertJ** | 結果の確認を、読みやすく書く | 3.27.7 |
| **Mockito** | テスト用の偽の部品を作る | 5.23.0 |
| **Testcontainers** | テスト用にコンテナを起動する | 2.0.5 |

JUnit、AssertJ、Mockito は、`spring-boot-starter-test` を 1 つ指定すると、まとめて入ります。

`<scope>` は、**そのライブラリをいつ使うか**の指定です。

| scope | 使うとき |
|---|---|
| （指定なし） | コンパイル、実行、テストのすべて |
| `runtime` | 実行とテスト（例：PostgreSQL の JDBC ドライバ） |
| `test` | **テストだけ**。できあがる `jar` には入らない |

実際に入っているライブラリは、次のコマンドで確認できます。

```bash
./mvnw dependency:tree
```

### テストの設定

サンプルの `pom.xml` には、テストのための設定が 2 つあります。

| 設定 | 理由 |
|---|---|
| `maven-surefire-plugin` の `<include>**/*テスト.java</include>` | テストを実行するプラグインは、初期設定では `〜Test` などの英語の名前を探す。**日本語の「〜テスト」を見つけるため**に指定する |
| `maven-dependency-plugin` と `<argLine>` の `-javaagent:…` | Mockito を、起動時に Java へ読み込ませる設定。新しい JDK で出る警告を防ぐ（Mockito の公式の手順） |

> [!CAUTION]
> `include` の指定がないと、`〜テスト` のクラスは**実行されないまま、ビルドが成功**します。テストを追加したら、実行結果の `Tests run:` の件数が増えたことを確認してください。

## 4. ビルドの流れ

Maven のビルドは、**決まった順番の段階**（ライフサイクル）でできています。ある段階を指定すると、**その前の段階も、順に実行されます**。

```mermaid
flowchart LR
    c["compile<br>コンパイル"] --> t["test<br>テストを実行"] --> p["package<br>jar を作る"] --> v["verify<br>追加の確認"] --> i["install<br>手元の保管場所に入れる"]
```

| コマンド | すること | 使う場面 |
|---|---|---|
| `./mvnw compile` | `src/main` をコンパイルする | コンパイルエラーの確認 |
| `./mvnw test` | コンパイルして、**テストを実行**する | コードを直したあと、PR の前 |
| `./mvnw package` | テストのあと、`jar` を作る | 配布するファイルを作る |
| `./mvnw clean` | `target/` を消す | 古いビルド結果を消したい |
| `./mvnw clean test` | 消してから、テストする | 結果がおかしいとき |

ビルドの結果は、`target/` に作られます。`package` でできる `jar` は、`target/grades-0.0.1-SNAPSHOT.jar` です。

テストが 1 件でも失敗すると、ビルドはそこで止まり、`jar` は作られません。**壊れたものを、次の段階に進めない**仕組みです。

> [!NOTE]
> `spring-boot:run`（アプリの起動）は、この段階の名前ではなく、**プラグインの機能**を直接呼ぶ指定です（`プラグイン名:機能名` の形）。

## 5. IntelliJ IDEA とコマンドの対応

IntelliJ IDEA の右側の **Maven** ツールウィンドウから、同じ操作ができます。

| やりたいこと | IntelliJ IDEA | コマンド |
|---|---|---|
| コンパイル | Maven → Lifecycle → **compile** をダブルクリック | `./mvnw compile` |
| テスト | Maven → Lifecycle → **test** | `./mvnw test` |
| `jar` を作る | Maven → Lifecycle → **package** | `./mvnw package` |
| ライブラリを確認 | Maven → Dependencies を開く | `./mvnw dependency:tree` |
| `pom.xml` の変更を反映 | Maven ツールウィンドウの**再読み込み**ボタン | （毎回読み込むので不要） |

<!-- 📷 SS: ../images/quality/intellij/ij-03-01-maven-window.png -->
> 📷 **スクショ指定：`ij-03-01-maven-window.png`**
> - 画面：Maven ツールウィンドウで Lifecycle を開いた状態
> - 強調：① test　② 再読み込みボタン

> [!IMPORTANT]
> IntelliJ IDEA の ▶ ボタンでの実行は、初期設定では、**Maven を使わず IntelliJ IDEA 自身の仕組み**で行います。ふだんは ▶ が便利ですが、**PR を出す前には `./mvnw test` を実行**してください。CI が実行するのは、こちらです。

ターミナルは、IntelliJ IDEA の中のターミナル（`Alt + F12`、Mac は `⌥ + F12`）が使えます。

## 6. テストを飛ばす指定

| 指定 | テストのコンパイル | テストの実行 |
|---|---|---|
| `./mvnw package` | する | する |
| `./mvnw package -DskipTests` | する | **しない** |
| `./mvnw package -Dmaven.test.skip=true` | **しない** | **しない** |

Maven ツールウィンドウの **Skip Tests**（稲妻の形の切り替えボタン）も、テストを飛ばします。押したままになっていないか、注意してください。

サンプルの [Dockerfile](../Docker/05_Dockerfileとイメージ作成.md) は、`./mvnw -DskipTests package` を使っています。これは「テストをしなくてよい」という意味では**ありません**。

- イメージを作る作業の中では、Testcontainers が使う Docker を、そのままでは利用できません
- テストは、**イメージを作る前に、別の場所（手元と CI）で実行する**という役割分担です（[09 章](09_CIで自動チェックする.md)）

| 場面 | `-DskipTests` |
|---|---|
| Dockerfile の中のビルド（テストは CI で実行する） | 使ってよい |
| 起動を急いで確認する（あとでテストする） | 使ってもよい |
| **テストが失敗するので、飛ばして先に進む** | **使わない**。原因を調べる（[05 章](05_デバッガで原因を調べる.md)） |

## 7. エラーの読み方

Maven の出力は長いので、**どこを見るか**を知っておきます。

| 見る場所 | 分かること |
|---|---|
| `BUILD SUCCESS` / `BUILD FAILURE` | 成功か失敗か |
| **最初に出る** `[ERROR]` | 原因。あとに続く行は、その結果や案内のことが多い |
| `COMPILATION ERROR` のあとの行 | ファイル名、行番号、コンパイルエラーの内容 |
| `Tests run: …, Failures: …, Errors: …` | テストの件数と結果（[04 章](04_単体テストを書く.md)） |
| `Could not resolve dependencies` | ライブラリを取得できない。名前の間違いや、ネットワークを確認する |

> [!TIP]
> 出力の一番下だけを見ると、`[Help 1]` などの案内しか見えないことがあります。**上にさかのぼって、最初の `[ERROR]`** を探してください。

## 8. よくあるミス

| ミス | 原因・対処 |
|---|---|
| `Permission denied: ./mvnw` | 実行の権限がない。`chmod +x mvnw` で付ける |
| `pom.xml` がないと言われる | 実行する場所が違う。`cd architecture/step3-spring` してから実行する |
| ライブラリを足したのに、IDE で赤いまま | Maven ツールウィンドウで再読み込みする |
| ライブラリのバージョンを、むやみに指定する | Spring Boot が管理するものは、指定しない。組み合わせが崩れることがある |
| テストを書いたのに、`Tests run: 0` になる | クラス名が `〜テスト` か、`include` の指定があるかを確認する |
| Skip Tests を押したままにする | テストが実行されていないのに、成功したように見える |

---

[← 前へ：02 開発環境をそろえる](02_開発環境をそろえる.md) ｜ [次へ：04 単体テストを書く →](04_単体テストを書く.md)

[📖 開発環境・品質の目次](./00_はじめに.md#目次) ｜ [🏠 全体の目次](../README.md#目次)
