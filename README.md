# 救命士国家試験 問題集アプリ

## 構成

- `index.html`: アプリ本体
- `data/questions.json`: 問題データ
- `data/questions.js`: ダブルクリック起動時の予備読み込み用データ
- `images/`: 別冊・画像問題の画像

## 問題追加・修正

1. `index.html` を開きます。
2. 管理画面で問題を追加・編集します。
3. `JSON出力` で `questions.json` を保存します。
4. 出力したJSONを `data/questions.json` と置き換えると、次回からそのデータが初期データになります。

## 画像の指定

画像は `images/` に置き、問題データの `images` に配列で指定します。

```json
"images": ["images/a_appendix-3.png"]
```

## 未完成問題

未抽出・画像のみ・要確認の問題は `needs_review: true` にします。
正解が未登録の場合は `correct: []` にします。この場合、学習画面では採点対象外になります。

## 注意

GitHub Pagesでは `data/questions.json` を自動で読み込みます。
ダブルクリックで開いた場合、ブラウザによっては `data/questions.json` の直接読み込みが制限されるため、同じ内容の `data/questions.js` を予備として読み込みます。
