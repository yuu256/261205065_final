# 261205065_final

[![CI](https://github.com/yu256/261205065_final/actions/workflows/ci.yml/badge.svg)](https://github.com/yu256/261205065_final/actions/workflows/ci.yml)

外部 Web API（Open-Meteo）から天気情報を取得・表示しつつ、`git commit` のように外部エディタ（日本語入力対応）でメモ・ログを残し、保存時点の天気・気温とあわせて SQLite に記録できる TUI アプリです。

---

## 機能スコープ

### Phase 1（MVP）
- **天気表示（Open-Meteo）**: 現在の天気・気温、時間別の気温推移スパークライン、日別の最高/最低気温を表示
- **地点設定**: 都市名検索（Open-Meteo Geocoding API）で緯度経度を取得し、SQLite に保存・切り替え
- **メモ / ログ管理（SQLite）**: 1日複数件・タイムスタンプ付きのコミット型で作成 / 一覧閲覧 / 詳細表示 / 編集 / 削除
- **天気スナップショット自動記録**: メモ保存時の地点・気温・天気コードをメモとあわせて記録
- **外部エディタ連携**: 日本語入力に対応するため、`edit` クレート経由で外部エディタを起動して本文を入力

### Phase 2（拡張・後回し）
- **`[2] Feeds` ペイン**: 地震情報や Hacker News などの外部フィード取得・表示を追加

---

## 画面イメージ

```text
+-------------------------------+-------------------------------+
| [1] Weather (Open-Meteo)      | [2] Feeds (Phase 2: 後で実装) |
|  名古屋: 12.4℃ 晴れ           |  ・[震度3] 〇〇県沖 ...        |
|  気温推移: ▁▂▃▅▇▆▄▂           |  ・Show HN: ...               |
+-------------------------------+-------------------------------+
| [3] Daily Memo / Log (SQLite)                                 |
|  2026-12-08 20:15 [晴れ 12.4℃] : 課題の設計を完了した          |
|  2026-12-07 18:40 [曇り 10.1℃] : APIの選定を実施               |
+---------------------------------------------------------------+
| [j/k]移動 [Tab]ペイン切替 [n]新規 [Enter]詳細 [e]編集 [d]削除 [l]地点 [r]更新 [q]終了 |
+---------------------------------------------------------------+
```

---

## ディレクトリ・モジュール構成

| パス | 役割 |
| :--- | :--- |
| `src/main.rs` | エントリポイント（エラー/ログ初期化、CLI 引数パース、`App` 起動） |
| `src/app.rs` | メインループ、`Mode` 管理、イベント → `Action` 変換、外部エディタ復帰制御 |
| `src/action.rs` | コンポーネント間・非同期処理とやり取りする `Action` enum 定義 |
| `src/tui.rs` | ターミナル制御（raw mode / alternate screen）と非同期イベントストリーム |
| `src/components.rs` | `Component` トレイト定義 |
| `src/components/home.rs` | メイン画面のレイアウトと各ペイン描画・入力ハンドリング |
| `src/api.rs` | Open-Meteo（Forecast / Geocoding）クライアント |
| `src/db.rs` | SQLite（`rusqlite`）スキーマ初期化・CRUD・キャッシュ永続化 |
| `src/editor.rs` | 外部エディタ起動と `git commit` 風テンプレートのパース |
| `src/config.rs` | 設定ファイル（`.config/config.json5`）・データディレクトリ解決 |
| `src/cli.rs` | `clap` による `--tick-rate` / `--frame-rate`・バージョン表示 |
| `src/errors.rs` / `src/logging.rs` | パニックフックとログファイル出力 |

---

## データ設計（SQLite）

保存先は `config::get_data_dir()` 配下（例: `app.db`）。

1. **`locations`（地点設定）**
   - `id` (INTEGER PRIMARY KEY)
   - `name` (TEXT NOT NULL) — 表示名（例: `名古屋`）
   - `latitude` (REAL NOT NULL)
   - `longitude` (REAL NOT NULL)
   - `is_active` (INTEGER NOT NULL DEFAULT 0) — 現在選択中の地点フラグ
2. **`memos`（メモ / ログ本体：1日複数件のコミット型）**
   - `id` (INTEGER PRIMARY KEY)
   - `created_at` (TEXT NOT NULL) — ISO 8601 日時
   - `updated_at` (TEXT NOT NULL)
   - `title` (TEXT NOT NULL) — 入力の1行目
   - `body` (TEXT NOT NULL) — 全文
   - `location_name` (TEXT) — 保存時点の地点名（スナップショット）
   - `temperature` (REAL) — 保存時点の気温（スナップショット）
   - `weather_code` (INTEGER) — 保存時点の WMO 天気コード（スナップショット）
   - 地点変更後も過去の記録が壊れないよう、外部キーではなく値をそのままコピーして保持する。
3. **`weather_cache`（天気キャッシュ）**
   - `id` (INTEGER PRIMARY KEY)
   - `fetched_at` (TEXT NOT NULL)
   - `location_name` (TEXT NOT NULL)
   - `current_temp` (REAL NOT NULL)
   - `weather_code` (INTEGER NOT NULL)
   - `hourly_json` (TEXT NOT NULL) — グラフ用の時間別気温 JSON
   - `daily_json` (TEXT NOT NULL) — 日別最高/最低気温 JSON

---

## 外部 API 設計（Open-Meteo）

- **Forecast API** (`/v1/forecast`)
  - クエリ例: `latitude=...&longitude=...&current=temperature_2m,weather_code&hourly=temperature_2m&daily=temperature_2m_max,temperature_2m_min&timezone=Asia%2FTokyo`
  - 取得した `weather_code`（WMO コード）は表示用の日本語ラベル（晴れ / 曇り / 雨 / 雪など）へ変換する。
  - `timezone=Asia%2FTokyo`（または `auto`）を指定し、UTC との9時間ズレを防ぐ。
- **Geocoding API** (`https://geocoding-api.open-meteo.com/v1/search`)
  - クエリ例: `name=<都市名>&count=5&language=ja`
  - 候補から選択した都市の `name`, `latitude`, `longitude` を `locations` に保存する。
- **取得タイミングとフォールバック**
  - 起動時 / 定期実行（15〜30分間隔の専用タイマー）/ `r` 手動更新 / メモ保存時。
  - ネットワーク呼び出しは `tokio::spawn` で非同期実行し、完了後に `Action` で UI へ反映する。
  - メモ保存時に API がタイムアウト・失敗した場合は、直近キャッシュを利用するか天気カラムを `NULL` として **メモ保存を優先** する。

---

## 外部エディタ連携（`git commit` 風）

TUI の描画と外部エディタの標準入出力が競合しないよう、`src/app.rs` のメインループでサスペンドと同様にターミナル制御を一時解放して起動する。

1. `tui.exit()` で raw mode / alternate screen を解除
2. `editor.rs` でテンプレート付き一時ファイルを `edit` クレートに渡して編集完了を待機
   ```text

   # 1行目が一覧のタイトル、2行目以降が本文になります
   # '#' で始まる行は無視されます。空のまま保存すると作成・編集を中止します
   # 記録される天気: 名古屋 12.4℃ 晴れ
   ```
3. `tui.enter()` と `tui.terminal.clear()` で TUI を復帰
4. `#` 行を除外した本文が空でなければ `Action` 経由で SQLite へ保存

---

## キーバインド予定

`.config/config.json5` で `Action` と紐付けて管理する（実装に合わせて `src/action.rs` と同時に追加）。

| キー | 動作 |
| :--- | :--- |
| `j` / `k`（または `↓` / `↑`） | 一覧のカーソル移動 |
| `Tab` | ペイン切替 |
| `n` | 新規メモ作成（外部エディタ起動） |
| `Enter` | 選択中メモの詳細表示 |
| `e` | 選択中メモの編集（外部エディタ起動） |
| `d` | 選択中メモの削除（確認付き） |
| `l` | 地点検索・変更（都市名入力） |
| `r` | 天気情報の再取得 |
| `?` | ヘルプ表示 |
| `q` / `Ctrl-c` / `Ctrl-d` | 終了 |

---

## 開発メモ・ビルド

- ローカルディレクトリ（`.config` / `.data`）を使う場合は direnv 等で `.envrc` を読み込む（`FINAL_CONFIG`, `FINAL_DATA`, `FINAL_LOG_LEVEL`）。
- 気温スパークライン（`ratatui::widgets::Sparkline`）は `u64` のみを受け付けるため、氷点下や小数を扱う際は最小値オフセット + 10倍スケーリング等で非負整数に変換する。
- ビルド・テスト:
  ```sh
  cargo check
  cargo test
  cargo run
  ```
