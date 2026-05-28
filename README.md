# メールテンプレ・ビルダー

- **スラグ**: 65-email-template-builder
- **カテゴリ**: J:communication / バケット: practical
- **スコア**: F10 N7 V9 FUN6 R1 = 8.8

## 機能要旨
7 種のメール雛形（お礼 / お詫び / 依頼 / 問合せ / 退職 / 出席 / お見舞い）から、宛名・自分の名前・件名キーワードを差込んで完成文を生成。クリップボードコピー対応、自作テンプレを localStorage に保存可能。

## 使い方
1. テンプレ種別を選択
2. 「宛名」「自分の名前」「件名キーワード」を入力
3. 「プレビュー生成」で完成文を表示
4. 「コピー」ボタンでクリップボードに転送（成功時チェックマーク pop）
5. 「カスタム保存」で完成文を任意名で保存・再読込可

## localStorage キー
- `email-template-builder:custom`
- `email-template-builder:lastUsed`

## ビジュアル要件
- 配色: zinc-900 / emerald-400（落ち着いたビジネス感）
- 背景: 斜めグラデーション（zinc-900 → emerald-300）
- アニメ: コピー成功時のチェックマーク pop（scale + rotate）

## a11y
- 全 input/select/button/textarea に `aria-label`
- ステータス領域は `aria-live="polite"`
- textarea は readonly でスクリーンリーダー可読

## 外部依存
- Tailwind CDN のみ（Clipboard API はブラウザ標準）

## 起動方法
`index.html` をブラウザで開く（オフライン動作可・クリップボードコピーは https / localhost 推奨）
