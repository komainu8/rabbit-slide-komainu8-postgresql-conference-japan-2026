# Redmine検索ベンチマークガイド

Redmine 7.0.3上で、キーワード検索（PGroonga）とセマンティック検索（PGroonga / pgvector）を比較するための検証環境です。

- 検証環境: `benchmark-redmine/`（Podman Compose。Redmine 7.0.3 + PostgreSQL 18 + PGroonga 4.1.0 + pgvector 0.8.7）
- 検証データ: `benchmark/redmine_dataset/`
- 検索クエリー一覧: `benchmark/search-queries.md`

前提条件: ホストに `podman` と `podman compose` がインストールされていること。以下のコマンドは、特に記載がない限り `benchmark-redmine/` ディレクトリで実行します。

```bash
cd benchmark-redmine
chmod +x scripts/*.sh
```

## 0. 埋め込みモデルの用意（セマンティック検索を使う場合必須）

**セマンティック検索で使う埋め込みモデル（Embeddingモデル）本体はこのリポジトリには含まれていません。各自で用意してください。** PGroongaのlanguage-modelプラグインはインストール済みですが、モデルファイルなしでは埋め込みを生成できません。キーワード検索のみの場合はこの手順は不要です。

1. Hugging Faceなどの配布元から、埋め込みモデルのGGUFファイルをダウンロードします。本ベンチマークでは `Qwen3-Embedding-8B` の `Q4_K_M` 量子化ファイル（`Qwen3-Embedding-8B-Q4_K_M.gguf`）を使用します。
2. ファイルを `benchmark-redmine/models/groonga/language_models/` に配置します。このディレクトリはPostgreSQLコンテナの `/usr/share/groonga/language_models` にマウントされ、PGroongaがここからモデルを読み込みます。

```bash
# 配置後、起動時にコンテナ側から見えていることを確認する
podman compose exec postgres ls -l /usr/share/groonga/language_models
```

3. Redmineの「Full Text Search」プラグイン設定の「使用するモデル」に、配置したファイル名（拡張子を除いた `Qwen3-Embedding-8B-Q4_K_M` など）を設定します。

モデルを差し替えた場合は、埋め込みを再生成してください（→ [4. 自分のデータに差し替える方法](#4-自分のデータに差し替える方法) の手順3）。比較検証では、すべての方式で同じモデルを使用してください。

## 1. ベンチマークの実行方法（コンテナ起動からWebブラウザーでのアクセスまで）

### 1.1 起動

初回起動・更新時は次のスクリプトを使います。イメージのビルド、PostgreSQL起動、ヘルスチェック待ち、`CREATE EXTENSION pgroonga` / `CREATE EXTENSION vector`、Redmine起動までを順に実行します。

```bash
./scripts/up.sh
```

2回目以降で拡張の作成済み・再ビルド不要な場合は `podman compose up -d` でも起動できます。

### 1.2 検証用チケットの登録

`benchmark/redmine_dataset/documents.csv` の120件を、Redmineの専用プロジェクトへ登録します。初回は日本語の初期データも自動的にロードされます。

```bash
./scripts/import_test_data.sh
```

件名に `[BENCH-0001]` のような固定IDを付与して登録します。再実行しても重複登録されません（詳細は後述）。

### 1.3 検索インデックスの同期

Full Text Searchプラグインにチケットを反映します。同期対象がなくなるまで実行を繰り返します。

```bash
./scripts/synchronize_fts.sh
```

### 1.4 同義語辞書の登録（キーワード検索で同義語展開を使う場合）

`benchmark/redmine_dataset/synonyms.csv` をクエリー展開一覧として登録します。

```bash
./scripts/import_synonym.sh
```

### 1.5 セマンティック検索の有効化と埋め込みインデックス作成

セマンティック検索を使う場合のみ行います。

1. Webブラウザーで http://127.0.0.1:3000 にアクセスし、管理者アカウントでログインします（Redmine公式イメージの初期値は `admin` / `admin`、初回ログイン時にパスワード変更を求められます）。
2. 「管理」→「プラグイン」→「Full Text Search」→「設定」で「セマンティックサーチを有効化」をオンにし、「使用するモデル」に [0. 埋め込みモデルの用意](#0-埋め込みモデルの用意セマンティック検索を使う場合必須) で配置したモデル名を設定します。
3. 検索バックエンド（PGroonga / pgvector）を設定します（→ [2. PGroongaとpgvectorの切り替え方法](#2-pgroongaとpgvectorの切り替え方法)）。
4. 選択したバックエンドのインデックスを作成します。

```bash
# PGroongaの場合
./scripts/create-pgroonga-semantic-index.sh

# pgvectorの場合
./scripts/create-pgvector-index.sh
```

### 1.6 Webブラウザーで検索する

1. http://127.0.0.1:3000 を開きます。
2. 右上の検索ボックスにクエリーを入力します（例: `さーばー`、`接続できない`。検証クエリーは `benchmark/search-queries.md` 参照）。
3. キーワード検索とセマンティック検索を切り替えて結果を比較します（→ [3. 意味検索とキーワード検索の切り替え方法](#3-意味検索とキーワード検索の切り替え方法)）。

### 1.7 状態確認とログ

```bash
podman compose ps               # コンテナの状態
podman compose logs -f redmine  # Redmineのログ
podman compose logs -f postgres # PostgreSQLのログ
```

PostgreSQLで拡張が有効か確認するには:

```bash
podman compose exec postgres psql -U redmine -d redmine \
  -c "SELECT extname, extversion FROM pg_extension WHERE extname IN ('pgroonga', 'vector');"
```

SQLの実行ログを確認する補助スクリプトもあります。

```bash
./scripts/display-pgroonga-log.sh  # PGroongaのクエリーログ
./scripts/display-pgvector-log.sh  # pgvector検索のEXPLAINログ（auto_explain）
```

## 2. PGroongaとpgvectorの切り替え方法

セマンティック検索のバックエンドは、Redmineの管理画面から切り替えます。

1. 「管理」→「プラグイン」→「Full Text Search: pgvector backend」→「設定」を開きます。
2. 「セマンティック検索エンジン」を `PGroonga` または `pgvector` に選択して保存します。
3. 検索画面で「セマンティックに検索」を有効にしたときに、ここで選んだバックエンドが使われます。

`pgvector` に切り替える前に、pgvector用の埋め込みとHNSWインデックスを作成しておきます（Full Text Searchの同期を先に済ませておいてください）。

```bash
./scripts/synchronize_fts.sh
./scripts/create-pgvector-index.sh
```

pgvector側の状態確認:

```bash
# 埋め込み件数
podman compose exec postgres psql -U redmine -d redmine \
  -c "SELECT COUNT(*) FROM fts_target_pgvector_embeddings;"

# HNSWインデックス
podman compose exec postgres psql -U redmine -d redmine \
  -c "SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'fts_target_pgvector_embeddings';"
```

比較時の注意点:

- 同じ検索クエリー・同じ本文・同じEmbeddingモデルで比較してください。
- pgvectorはHNSWによる近似検索です。検証データが数十件程度だと、プランナーが逐次スキャンを選び、結果・速度差がほとんど出ないことがあります。
- pgvectorバックエンドが検索するのはRedmineのチケットのみです（Wiki・添付ファイル等は対象外）。

## 3. 意味検索とキーワード検索の切り替え方法

- マスター設定: 「管理」→「プラグイン」→「Full Text Search」→「設定」の「セマンティックサーチを有効化」。「セマンティックサーチを有効化」を設定すると、検索画面でセマンティック検索を選べるようになります。
- 検索のたびの切り替え: 検索画面の「セマンティックに検索」チェックボックスで行います。
  - チェック**なし**: キーワード検索。PGroongaによる全文検索で、登録済みの同義語辞書（クエリー展開）が適用されます。
  - チェック**あり**: セマンティック検索。「セマンティック検索エンジン」で設定したPGroongaまたはpgvectorが使われます。
- 同じクエリーでチェックあり・なしを比較するのが基本的な検証手順です。

## 4. 自分のデータに差し替える方法

### 4.1 チケット本文（documents.csv）

`benchmark/redmine_dataset/documents.csv` を自分のデータに差し替えます。必須列は次のとおりです。

| 列 | 説明 |
|---|---|
| `id` | 1以上の整数。CSV内で重複不可。チケット件名の `[BENCH-<id>]` マーカーに使用 |
| `subject` | チケットの件名。空にできません |
| `description` | チケットの説明（検索対象の本文）。空にできません |

`category` 列などはデータセット管理用のメタデータであり、チケットにはコピーされません。

CSVを差し替えた後は、登録から検索までを再実行します。

```bash
# 1. チケットを再登録（既存は[BENCH-id]で更新、CSVから消えた管理対象IDのみ削除）
./scripts/import_test_data.sh

# 2. 検索インデックスを再同期
./scripts/synchronize_fts.sh

# 3. セマンティック検索を使う場合のみ: 埋め込みを再生成（変更のあった文書だけ対象）
./scripts/create-pgroonga-semantic-index.sh   # PGroongaの場合
./scripts/create-pgvector-index.sh            # pgvectorの場合
```

注意:

- `documents.csv` はComposeでRedmineコンテナへバインドマウントされています。ホスト側でファイルを作り直した場合、コンテナ側に反映されないことがあるため、そのときは `podman compose up -d --force-recreate redmine` でコンテナを作り直してください。
- 差し替え前のデータセット固有の評価用ファイル（`queries.csv`・`relevance.csv`）はRedmineへは登録せず、検索結果を採点するために使うものです。自分のデータに合わせるか、書き換えて使ってください。

### 4.2 同義語辞書（synonyms.csv）

`benchmark/redmine_dataset/synonyms.csv` を「展開元,展開先」のCSV行として編集し、再読み込みします。同義語の対応は双方向にしたい場合は両方向の行を記載します（例: `スマホ,スマートフォン` と `スマートフォン,スマホ`）。

```bash
./scripts/import_synonym.sh
```

管理画面の「クエリー展開一覧」から個別に追加・削除もできます。

## 5. 終了方法

```bash
cd benchmark-redmine
podman compose stop
```

コンテナが停止するだけで、PostgreSQLのデータとRedmineのファイル（名前付きボリューム `postgres_data`、`redmine_files`）は保持されます。再開は `podman compose up -d` または `./scripts/up.sh` を実行してください。

停止を誤って避けるための注意: `podman compose down -v` はデータボリュームも削除します（→ 次項）。

## 6. 環境を完全に削除する方法

コンテナ・ネットワーク・名前付きボリューム（DBデータ、添付ファイル）まで含めて削除します。**復元できないため、必要なら事前にバックアップしてください。**

```bash
cd benchmark-redmine

# コンテナ・ネットワーク・ボリュームを削除
podman compose down -v

# ローカルビルドしたイメージも削除
podman compose down -v --rmi local
# （上記で残る場合）
podman rmi localhost/redmine:7.0.3-full-text-search \
         localhost/redmine-postgres:18-pgroonga-pgvector
```

補足:

- pgvectorプラグインが作る `fts_target_pgvector_embeddings` テーブルはPostgreSQLボリューム内にあるため、`down -v` で一緒に削除されます。
- 埋め込みモデル本体（`benchmark-redmine/models/groonga/language_models/*.gguf`）は各自で配置したファイルであり、上記コマンドでは削除されません。不要なら手動で削除してください。
- 検証データ自体（`benchmark/redmine_dataset/` のCSV）も削除したい場合のみ手動で削除してください。
