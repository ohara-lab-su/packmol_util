# CHANGELOG

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/ohara-lab-su/packmol_util/blob/main/CHANGELOG.md)
[![ja](https://img.shields.io/badge/lang-ja-yellow.svg)](https://github.com/ohara-lab-su/packmol_util/blob/main/CHANGELOG.ja.md)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fpackmol_util-181717?logo=github)](https://github.com/ohara-lab-su/packmol_util/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/packmol_util/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/)

## v0.2.15 (2026-12-24)

- bugfix
  <!-- modified by K.NAKADA (kengo.nakada@gmail.com,kengo.nakada@mat.shimane-u.ac.jp) -->

## v0.2.14 (2026-12-22)

- Python ファイルを直接実行するときに、`python` で選ばれた Python を使う。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## v0.2.13 (2026-12-22)

- パッケージの `__version__` と `version.py` の `version()` で、
  インストールした配布物の版を取得できる。版番号は pyproject.toml で管理する。
  <!-- modified by Kengo NAKADA (kengo.nakada@gmail.com) -->

## 2026.12.18, v0.2.12

- 付属ファイルの配置コマンドと Li3PO4 の旧例で型注釈の遅延評価を外し、
  配置コマンドの引数と戻り値を `typing` の型で表しました。
  Python 3.10 以上という条件、既存ファイルの扱い、計算手順は変わりません。
- 配布版を GitHub タグに合わせました。PyPI の 0.2.10 から直接更新できます。

## 2026.11.01, v0.2.11

- README と公開文書に謝辞の案内を追加しました。
  このタグの配布設定は 0.2.10 のままで、PyPI に 0.2.11 はありません。

## 2026.10.31, v0.2.10

- 配布情報に文書とリポジトリへのリンクを追加し、サンプルの同梱対象から
  計算結果や生成した入力ファイルを除きました。

## 2026.10.29, v0.2.9

- `packmol_util install scripts` と `packmol_util install example` を追加しました。
  既存ファイルを上書きする場合だけ `--force` を指定します。

## 2026.10.28, v0.2.8

- Packmol 本体の導入手順と入力形式の説明をチュートリアルに追加しました。

## 2026.10.24, v0.2.7

- 日英のチュートリアル、設計解説、リファレンスを追加しました。

## 2026.10.19, v0.2.6

- 配布名を `packmol-util` に統一しました。import 名は `packmol_util` のままです。

## 2026.10.08, v0.2.5

- LICENSE 追加
 
## 2026.10.07, v0.2.4

- public 用に微調整

## 2026.07.06, v0.2.3

- Config 機能を追加
  - `config.py` を導入し、ライブラリ全体で設定情報を一元管理できるようにした
  - サンプルスクリプトから `config.yml` を利用できるようにした
  - `config.yml` を利用しない場合は、スクリプト内で設定値を直接指定できる構成とした

- 密度変換サンプルを追加
  - `make_number_density.py` を追加
    - 質量密度から数密度を計算するサンプル
    - `Packmol.number_density_from_mass_density()` を利用
  - `make_mass_density.py` を追加
    - 数密度から質量密度を計算するサンプル
    - `Packmol.mass_density_from_number_density()` を利用

- サンプルコード整理
  - 密度変換処理を既存ライブラリのメソッドを利用する構成へ変更
  - 密度変換式の重複実装を廃止
  - サンプルコードを簡潔化し、`config.yml` と直接指定の切り替えをコメントアウトのみで行えるよう整理

## 2026.06.29, v0.2.2

- FNC 出力機能を拡張
  - `builder.py` の `add_template()` に `fnc_output_constraint_types` オプションを追加
  - Packmol 用テンプレート形状は変更せず、RMC 用 `.fnc` に出力する constraint type のみ選択できるように改修
  - 従来は定義した全 FNC が出力されていたが、必要な constraint type のみ出力可能となった
  - デフォルト (`None`) は従来と同じ動作とし、既存コードとの互換性を維持

- Li3PO4 サンプルを更新
  - `make_Li3PO4.py` に `fnc_output_constraint_types` の利用例を追加
  - P–O のみを FNC とし、O–O を FNC から除外する設定例を追加
  - Packmol 初期構造はそのまま利用し、RMC 側のみ拘束条件を切り替える使用方法をコメントで説明

## 2026.06.07, v0.2.1

コメント・マニュアル調整

## 2026.06.07, v0.2.0

- builder 改修 / make 系をあわせて改修
  - `builder.py` 内の `add_template` メソッドの引数を `number` に再統一し、汎用的な複製個数指定のインターフェースとして固定
  - `make_FeSiB.py` および `make_Li3PO4.py` を改修し、利用側のデータ構造として単原子系・分子ユニット混在系を明確に峻別・整理
  - `builder.multiplier`（全体のスケール倍率）のプロパティを外部公開し、構成単位（ユニット）ごとの配置個数の自動計算・一元管理に対応
- README整備

## 2026.06.07, v0.1.0

- スクリプト側の複雑さの緩和のための Builder クラス作成

## 2026-06.07, v0.0.1

- 実用フェーズ
  - 主に PO4 ユニットの距離などの指定方法の改善

## 2026-06.06, v0.0.0

- テストフェーズ