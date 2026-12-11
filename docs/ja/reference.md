# AANS 0.3 早見表

[トップ](../../README.ja.md) · [利用ガイド](people.md) · [AI 向けガイド](ai.md) · [比較結果とツールの予定](comparison.md)

[English](../reference.md) · [Русский](../reference.md) · [简体中文](../zh-CN/reference.md) · 日本語

## ASTER

系列は登録時に決めます。連想する用途は命名の参考です。実際の配置は台帳で確認します。

| 系列 | 用途の目安 |
| --- | --- |
| `aster` | 管理センター |
| `veyra` | ネットワークゲートウェイ |
| `caelis` | クラウド |
| `nerion` | 計算クラスター |
| `thalor` | ストレージ |
| `oryx` | 復旧用の基盤 |

## AXIOMA

名前にはコード、転送時には単語を使います。元素名はコードを覚えるための手がかりです。

| コード | 元素名 | 転送時の単語 | 意味 |
| --- | --- | --- | --- |
| `or` | Orvium | `compute` | 計算 |
| `va` | Valeron | `storage` | ストレージ |
| `ne` | Nexarium | `network` | ネットワーク |
| `ae` | Aetheron | `ai` | 人工知能 |
| `ke` | Kervium | `security` | セキュリティ |
| `sy` | Sylion | `education` | 教育 |
| `te` | Tervion | `testing` | テスト |
| `ar` | Archeon | `archive` | アーカイブ |
| `ve` | Vexion | `management` | 管理 |
| `el` | Elvarium | `monitoring` | 監視 |
| `so` | Solvium | `automation` | 自動化 |
| `ny` | Nyxeron | `research` | 実験・研究 |

`none` はパケットの補足欄だけで使えます。`thalor storage none 01` の名前は `thalor-va-01` です。

## コンテキスト

| 項目 | 値 |
| --- | --- |
| 管理範囲 | 半角英小文字 `a`～`z` のみ、1～24 文字 |
| 環境 | `dev` 開発、`test` テスト、`stage` ステージング、`prod` 本番、`lab` 実習・検証 |
| 種別 | `host` 物理サーバー、`vm` 仮想マシン、`ws` ワークステーション、`net` ネットワーク機器、`vol` ボリューム、`db` データベース、`svc` サービス、`cl` クラスター、`job` ジョブ |
| 番号 | `01`～`99` の 2 桁 |

項目の間には半角スペースを一つ入れます。英字は小文字で書き、1 行に 1 レコードを記載します。空行は入れません。出典とバージョンはパケットとは別に渡します。
