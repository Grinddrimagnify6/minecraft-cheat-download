# 導入

jar を置くだけです。パスワードも展開もありません。

## 前提

- Java 版 1.21.x
- Fabric Loader（0.16 以降）
- Fabric API
- Java 21

## 手順

1. `%appdata%\.minecraft\mods` を開く（無ければ作る）
2. 本ビルドの jar を置く
3. Fabric API の jar も置く
4. ランチャーで Fabric プロファイルを選ぶ

Forge プロファイルでは出てきません。

## キー

既定は `R`（Killaura）`F`（Fly）`X`（ESP）`Z`（Xray）`G`（Fullbright）。
`設定 → 操作` で変えられます。

## 症状別

| 症状 | 対処 |
|---|---|
| mod 一覧に出ない | Fabric プロファイル / Java 21 を確認 |
| 起動して落ちる | Fabric API を入れる。他の mod を外す |
| キーが効かない | 重複割り当てを確認 |

## 削除

`mods` から jar を消すだけです。
