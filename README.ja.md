# AANS · サーバーとクラウドリソースの命名規則

**0.3 · 作業草案** · ASTER × AXIOMA Naming Standard

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · 日本語 · [ドキュメントサイト](https://aka-gid.github.io/AANS/ja/)

AANS のラベルは、台帳上でサーバーの用途を示します。既存のホスト名とプラットフォームのインスタンス ID も併せて記録します。このリポジトリにはドキュメントのみを掲載しています。例はすべて架空です。

## 名前の構成

`series-primary[-secondary]-nn`

`caelis-or-sy-07` の ASTER 系列は `caelis`、番号は `07` です。最初の AXIOMA コードで主な機能を示します。必要に応じて 2 番目のコードで用途を補足します。

| 役割の順序 | リソース |
| --- | --- |
| `or-sy` (`compute education`) | 授業で計算に使う仮想マシン |
| `sy-or` (`education compute`) | 計算環境を備えた授業用プラットフォーム |

同じ管理範囲と系列では、環境やリソース種別を問わず、`01` から `99` までの各番号を一度だけ割り当てます。管理範囲が `lab` の場合、このマシンの論理キーは `lab-caelis-07` です。役割が変わってもキーは変わりません。

[コードと項目](docs/ja/reference.md) · [採番と変更履歴](docs/ja/people.md) · [開発環境と本番環境の命名例](docs/ja/examples.md)

## 一覧の共有

```text
lab dev vm
caelis compute education 01-03,07
```

先頭行は管理範囲、環境、リソース種別を示します。次の行は同じ役割の仮想マシン 4 台を表します。番号は `01`、`02`、`03`、`07` です。範囲を展開するときに欠番は埋めません。

AI への入力トークン数を比較するときは、書式の説明も含めて数えます。単発の質問では通常の表のほうが少ないトークンで済む場合があります。

[AI 用プロンプト](docs/ja/ai.md) · [回答の確認](docs/ja/ai.md#回答の確認) · [書式別のトークン数](docs/ja/comparison.md) · [問題を報告](https://github.com/AKA-GID/AANS/issues)
