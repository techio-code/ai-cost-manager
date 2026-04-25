# AI Tool Cost Manager

**あなたのAI費用、全部見えてる？**

複数のAIツール（ChatGPT、Claude、Midjourneyなど）の月額費用を一覧化・診断する無料ツールです。

## 公開URL

https://techio-code.github.io/ai-cost-manager/

## 機能

- ツール登録（ツール名・月額・カテゴリ・使用頻度・メモ）
- ダッシュボード（月額合計・年額換算・1日あたりコスト・ツール数）
- カテゴリ別内訳バー（LLM / 画像生成 / 動画・音声 / コーディング / 生産性）
- 無駄診断（「ほぼ未使用」ツールの合計を無駄認定・解約節約額を表示）
- プリセット登録（ChatGPT Plus / Claude Pro / Midjourney / Notion AI / GitHub Copilot）
- 編集・削除
- localStorage永続化（ブラウザを閉じてもデータ保持）
- シェア画像生成（Canvas API・1200×630px）
- X投稿文ワンクリックコピー
- 月額3万円超え警告バナー

## ローカル起動

サーバーレス構成のため、index.htmlをブラウザで直接開くだけで動作します。

```
apps/ai-cost-manager/index.html をブラウザにドラッグ＆ドロップ
```

または VS Code の Live Server 拡張でも確認できます。

## ファイル構成

```
apps/ai-cost-manager/
├── index.html     # メインアプリ（全機能1ファイル）
├── ogp.png        # OGP画像（デザイナー作成・後日追加）
├── REQUIREMENTS.md
├── SPEC.md
└── README.md
```

## 技術スタック

- HTML / CSS / JavaScript（フレームワークなし）
- Google Fonts: Noto Sans JP
- Canvas API（シェア画像生成）
- localStorage（データ永続化）

## 作者

チームてちお / [@techio_code](https://x.com/techio_code)
