# 翻訳ポリシー

## 概要

このディレクトリは、EveryonesLLM の英語コンテンツ（`_en.ipynb`）を日本語に翻訳した成果物（`_ja.ipynb`）を管理するためのポリシー文書です。

## 用語統一

| 英語 | 日本語訳 | 備考 |
|------|----------|------|
| tutorial | チュートリアル | "実験" とは訳さない |
| Chapter | Chapter | そのまま使用（翻訳しない） |
| Section | Section | そのまま使用（翻訳しない） |
| TODO: | TODO: | プレフィックスは翻訳しない |
| instance | インスタンス | カタカナ表記 |
| method | メソッド | カタカナ表記 |
| function | 関数 / function | 文脈によって使い分け |
| batch size | バッチサイズ | カタカナ表記 |
| loss | 損失 / loss | 文脈によって使い分け |
| training | 学習 / トレーニング | 文脈によって使い分け |
| tokens per second | tokens per second | そのまま使用 |
| checkpoint | チェックポイント | カタカナ表記 |
| dataset | データセット | カタカナ表記 |

## 翻訳しない表現

- コードブロック内のすべての識別子・関数名・定数名・変数名
- URL・リンク先テキスト
- PR番号・issue番号・GitHub ユーザー名
- ライセンス文（LICENSE セクション）
- base64 エンコードされた画像データ
- コンソール出力・話者ラベル（例: `GLOUCESTER:`, `All:` など）
- マークダウン内のコードフェンス（` ```python ``` `）内のコード本体

## 文体

- 敬体（です・ます調）を使う
- 明るく、親しみやすく、カジュアルなトーン
- 短く簡潔な文を心がける
- 技術用語はそのまま使うか、初出時に括弧で英語を添える

## フォーマット規則

- 数式は `$...$`（インライン）または `$$...$$`（ブロック）でColabフォーマットに従う
- 強調テキスト（`**bold**`）の範囲を崩さない
- `<label><input type="checkbox">` などのHTMLタグはそのまま保持する
- `Mark as Done` / `mark as done` はそのまま保持する

## ファイル命名規則

- 英語版: `Everyones_nanoGPT_colab_ChapterXX_todo_en.ipynb`
- 日本語版: `Everyones_nanoGPT_colab_ChapterXX_todo_ja.ipynb`
- 配置: `notebooks/todo/` および `notebooks/answer/`

## 翻訳ソース

- 日本語ノートブックは `origin/ja` ブランチから取得
- Colab リンクは `neipia271828/EveryonesLLM/blob/main/` を参照するよう更新済み
