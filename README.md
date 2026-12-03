# Starward

敵の大群に高速移動で立ち向かい、一気に吹き飛ばして圧倒する、宇宙が舞台の2D見下ろしサバイバーゲーム。開発名は SPEED。

[企画書](docs/treatment.md) ／ [ブラウザ版デモ](https://speed-nine-kappa.vercel.app/)

## 資料

### 企画・設定

| 文書 | 内容 |
|---|---|
| [企画書](docs/treatment.md) | ゲーム全体の要約 |
| [世界観とストーリー](docs/game/world.md) | 設定と元ネタ |
| [デザインとアートスタイル](docs/game/art-style.md) | 見た目の方針 |
| [グラフィック改善ポイント](docs/game/graphics-improvements.md) | UIのレイアウト・色・アニメーション・エフェクトの改善要件 |
| [ゲーム内文言](docs/game/text.md) | 名前・説明・UI文言の編集元と反映手順 |

### 仕様

| 文書 | 内容 |
|---|---|
| [仕様書](docs/spec.md) | 全ステージ共通のゲームの決まり |
| ステージ別仕様 | [ステージ1](docs/game/stages/stage-1.md)・[ステージ2](docs/game/stages/stage-2.md)・[ステージ3](docs/game/stages/stage-3.md)・[ステージ4](docs/game/stages/stage-4.md)・[ステージ5](docs/game/stages/stage-5.md) |
| ボス別仕様 | [いっかくじゅう座](docs/game/bosses/monoceros.md)・[ケンタウルス座](docs/game/bosses/centaurus.md)・[おおいぬ座](docs/game/bosses/canis-major.md)・[うみへび座](docs/game/bosses/hydra.md)・[りゅう座](docs/game/bosses/draco.md) |
| 項目の一覧 | [武器](docs/game/catalog/weapons.md)・[特性](docs/game/catalog/traits.md)・[敵](docs/game/catalog/enemies.md)・[共有アート素材](docs/game/catalog/art-assets.md) |

### 設計・制作

| 文書 | 内容 |
|---|---|
| [設計書](docs/architecture.md) | Godot と C++ での作り方 |
| [開発環境・ビルド・配布](docs/dev/build.md) | C++ライブラリ、実行用データの生成、配布用ビルド、検証 |
| [制作ツール一覧](docs/dev/tools/index.md) | Godot の制作ツールと操作 |
| [ステージ制作ガイド](docs/dev/stage-production.md) | ステージの制作・試遊・調整 |
| [AI向けの制作参照](docs/dev/stage-production-ai.md) | AIへの実装・記録分析の依頼 |
| [演出の試作の移植](docs/dev/fx-porting.md) | HTML試作の演出を本番で再現するための確認表 |

## リポジトリの構成

| パス | 内容 |
|---|---|
| `speed/` | Godot 本番プロジェクト。制作・入力・資源・表示・UI・保存 |
| `cpp/` | C++ランの状態・時計・乱数・戦闘・ボスと公開API |
| `tools/` | 生成・ビルド・配布・一時作業場所・文書チェック |
| `docs/` | 資料 |
| `demo/` | ブラウザ版の試作、新機能の実験場 |

## 開発環境

### 起動

1. Godot 4.7.2 で [speed/project.godot](speed/project.godot) を起動
2. ツールバー右側が `C++: 最新` になるまで待機（C++ライブラリと実行用データは自動取得・生成）
3. **F5 → ゲームスタート → ステージ選択**

- 全ステージの表示：ステージ選択の「デバッグ全開放」（エディターからの実行時）
- C++の手元ビルド、生成コマンド、配布用ビルド：[開発環境・ビルド・配布](docs/dev/build.md)

### 制作ツール

- 入口：メニューバーの **プロジェクト → ツール → SPEED**
- 一覧と操作：[制作ツール一覧](docs/dev/tools/index.md)

## ブラウザ版デモ

- 公開版：[speed-nine-kappa.vercel.app](https://speed-nine-kappa.vercel.app/)
- 操作と実験の進め方：[demo/README.md](demo/README.md)
- 公開：demo または公開設定の変更時に GitHub Actions で Vercel へデプロイ（`main` は公開版、ほかのブランチはプレビュー）

ローカル実行（Node.js、Python 3）：

```bash
node demo/build.js
```

```bash
python3 -m http.server 8766 --bind 127.0.0.1 --directory demo/dist
```

表示先：[127.0.0.1:8766](http://127.0.0.1:8766/)

## 作業の決まり

| 文書 | 内容 |
|---|---|
| [AGENTS.md](AGENTS.md) | 本番開発と共通の作業方針 |
| [文書の運用規定](docs/README.md) | 文書の置き場と書き方。文書を触る前に必読 |
| [一覧の運用ルール](docs/game/catalog/rules.md) | 武器・特性・敵の一覧の更新方法（本番・demo共通） |
| [demo/AGENTS.md](demo/AGENTS.md) | demo 向けの作業方針 |
