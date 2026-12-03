# 開発環境・ビルド・配布

Godot 本番の開発環境、C++ライブラリ、実行用データ、配布用ビルド、検証の手順。

- 起動の概要：[README](../../README.md#起動)
- 生成と配布の構成：[設計書 15章](../architecture.md#15-ビルドと配布)

## 1. 開発環境

### 1.1 構成

- エンジン：Godot 4.7.2・Forward Plus
- C++（GDExtension）：ランの状態、戦闘処理
- Godot：制作画面、入力、資源読み込み、表示、UI
- プロジェクト：[speed/project.godot](../../speed/project.godot)（`speed/` にクローンした場合は `speed/speed/project.godot`）
- 依存の正：[cpp/dependencies.json](../../cpp/dependencies.json)
  - Godot 4.7.2、API 4.7、export template `4.7.2.stable`、SCons 4.11.1、単精度
  - SDKの完全コミット・APIハッシュ・SConsの版の不一致でビルド停止

### 1.2 手元ビルドに必要なもの

| OS | 必要なもの |
|---|---|
| macOS | Python 3、Xcode Command Line Tools |
| Windows | Python 3、Visual Studio（C++によるデスクトップ開発） |

- 固定版のSDKとSCons：初回ビルドで自動取得
- SDK・中間ファイル・共有キャッシュの置き場（全 worktree で共有）
  - macOS：`~/.cache/speed-build`
  - Windows：`%LOCALAPPDATA%\speed-build`

### 1.3 macOS での起動

- 描画付き：フォーカスを奪わない `godot-bg`
- `--headless`：`godot`

```bash
godot-bg --editor --path speed
```

## 2. C++ライブラリ

### 2.1 状態表示

ツールバー右側に表示。

| 表示 | 状態 | 対応 |
|---|---|---|
| `C++: 最新` | ソースと一致 | なし |
| `C++: 取得中` | CIのライブラリを取得中 | 完了待ち |
| `C++: 再起動で反映` | 取得完了。ゲームは新しいライブラリで動作 | エディター内の機能にも反映するなら Godot を再起動 |
| `C++: ビルドが必要` | 同じソースのライブラリが未公開 | **ビルド** を押す |

### 2.2 自動取得

- `main` のC++：統合後に GitHub Actions がビルドし、Godot が自動取得
- クローン直後の初回：拡張の読み込みエラーが出るが、取得完了後は起動可

### 2.3 手元ビルド

- C++を編集したらツールバーの **ビルド**
- ビルドは別プロセス。実行中もエディターを使用可
- ログ：下部パネルの **C++ビルド**
- 古いライブラリのまま起動すると **このまま起動**／**ビルド** の確認

Godot を使わない場合：

```bash
python3 tools/build/dev_build.py status
```

```bash
python3 tools/build/dev_build.py build
```

### 2.4 公開前のCI確認

1. [Actions「開発用ライブラリ」](https://github.com/Tomatoguy1029/speed/actions/workflows/runtime-library.yml)を手動実行
2. **Use workflow from** に `main`、`ref` に確認対象のブランチまたは完全コミットSHA
3. Macの両CPUとWindowsをビルドし、Actions の Artifacts へ保存（Release の公開・上書き・削除はなし）

```bash
gh workflow run runtime-library.yml --ref main -f ref=<完全コミット>
```

## 3. 実行用データ

### 3.1 生成

- F5などの実行前に、変更分だけ自動生成
- 初回：エディターを開いたあと裏で生成。進み具合はツールバー。生成中のF5は完了後に起動
- 起動条件：`.content/run/` に戦闘バイナリ・索引・表示用資源表がそろうこと
- 生成失敗時：Godot の出力を確認。古い生成物のまま進めない
- エディターの実行前・CLI・export で共通の生成入口

CLI（import → 共通生成の順）：

```bash
godot --headless --editor --import --path speed
```

```bash
godot --headless --path speed --script res://tools/content/build_all.gd -- --force
```

### 3.2 Git 管理外の生成物

- `.godot/`
- `.content/`
- 拡張の共有ライブラリ

## 4. 配布用ビルド

### 4.1 GitHub Actions

1. [Actions「C++配布確認」](https://github.com/Tomatoguy1029/speed/actions/workflows/cpp-runtime.yml)の **Run workflow** を開き、**Use workflow from** で `main`
2. `ref` に `main`（版の固定は完全コミットSHA）、`platform` に `all`（片方だけなら `windows`／`macos`）
3. **Run workflow**
4. 成功後、**Summary → Artifacts** から `speed-windows-<run_id>`・`speed-macos-<run_id>` を取得
   - `-logs-` 付き：確認ログ
   - Windows：ZIP を一式展開
   - Mac：中の `Speed.zip`

CLI：

```bash
gh workflow run cpp-runtime.yml --ref main -f ref=main -f platform=all
```

### 4.2 手元ビルド

Mac の例。`<ソース外の新しい作業先>` と `--templates`（`version.txt` を持つ 4.7.2 の export template フォルダ）は置き換え。

```bash
python3 tools/build/build_run.py --sdk ~/.cache/speed-build/sdk/godot-cpp-e103d348c4b2 --scons ~/.cache/speed-build/scons-4.11.1/bin/scons --platform macos --package-dir <ソース外の新しい作業先> --godot godot --templates /path/to/4.7.2.stable
```

- 処理：arm64・x86_64 拡張の universal 化 → 独立コピーで import・共通生成・export・配布構成の確認
- Windows：`--platform windows`
- import・共通生成は headless、シェーダー事前変換を使う export は描画付き
- Mac の export：Godot 本体を直接使用。PATH に `godot-bg` があれば補助に使用
- 配布物：`export/` の成果物
- `package.json`：ソースのコミット、成果物のSHA-256、確認範囲

### 4.3 確認の指定

| 指定 | 確認内容 |
|---|---|
| `--verify` | 保存先を `verification/` に隔離した確認用パッケージで、最小ランと拡張欠落時の拒否 |
| `--verify-final` | 隔離した保存先で、通常出撃 → 自然な終了 → 結果保存 → 戻る |
| `--rendered` | 描画付きの確認（Mac、`--verify`／`--verify-final` と併用） |
| `--verify-loading --verify-final --rendered` | 出撃準備・初期装備・交換・取消の計測（Mac） |

### 4.4 審査版

- 作り方：Actions の `edition` に `review`、または手元の配布コマンドに `--review`
- 内容：専用セーブとカスタム設定
- 開発中の確認：Godot に `-- --review-mode`

署名・公証の範囲：[設計書 15章](../architecture.md#15-ビルドと配布)

## 5. 検証

検査の範囲：[AGENTS.md](../../AGENTS.md#検証)

### 5.1 一時作業場所

検証・生成・撮影用。置き場はユーザーキャッシュの `work/`。

```bash
python3 tools/dev/workspace.py create <名前> --with-generated
```

- `--with-generated`：ライブラリ・実行用データ・import キャッシュも複製
- 削除：`python3 tools/dev/workspace.py remove <パス>`
- 消し忘れ：次の `create`・`clean` で自動削除
  - 対象：7日を過ぎたもの、合計20GBを超えた分の古いもの
  - 除外：使用中のもの、未コミットの変更・未 push のコミットがあるもの

### 5.2 検査の入口

| 対象 | 入口 |
|---|---|
| C++の人数・出現 | `res://tests/runtime/run_population.tscn` |
| 制作・生成・UI・配布 | `speed/tests/` の各対象 |

### 5.3 性能計測

- 入口：`res://tools/profiling/profile_run.tscn`
- 実行場所：生成済みのラン定義がある一時作業場所
- 準備：`SaveManager.SAVE_PATH` と `SETTINGS_PATH` をその中へ隔離し、`godot-bg` で起動
- 出力：条件の未成立と性能未達を区別

| 指定 | 内容 |
|---|---|
| `--time` | 開始ラン秒 |
| `--seconds` | 計測区間（60秒以上） |
| `--revision` | 確認したコミットID |
| `--out` | 結果の保存先 |
