# Yukemuri Sketch Judge｜湯けむり落書き審査

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

30秒で落書きか一言。AI審査員が「伝わりやすさ・独創性・湯けむり町らしさ」で採点し、
審査員コメントとランク、スクリーンショット映えする結果カードを返すブラウザゲームです。

Built for Pollinations Quest [#23939](https://github.com/pollinations/pollinations/issues/23939)
"A game the AI judges: words or doodles" ($3 Quest balance).

## 遊び方 / How to play

1. 今日のお題を確認する（日付で決まるので毎日変わります。例:「温泉宿の新しいマスコット」）。
2. 「スタート」を押して30秒以内に、canvasに落書きするか、一言キャッチコピーを入力する。
3. 「審査してもらう」を押すと、3項目の採点・合計・ランク（S/A/B/C/D/湯）と審査員コメントが出ます。
4. 結果カード（1080×1350 PNG）を保存したり、結果テキストをコピーして共有できます。

## Pollinations の使い方 / How Pollinations is used

- **唯一のbackendは Pollinations です。** ゲーム自体は `index.html` 単体の静的アプリで、
  サーバー側コードはありません。
- **Pollinations Pay**: 公式 drop-in コンポーネント
  [`<polli-connect>`](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md)
  （`@pollinations/ui`）でプレイヤーが自分の Pollinations アカウントを接続し、
  **自分の残高**から支払います。予算上限は $1、キー有効期限は7日に設定しています。
  App Key（`pk_`）は任意のため未設定です。付けると同意画面にアプリ名が出て
  developer earnings の対象になります（公開URL確定後に
  [enter.pollinations.ai](https://enter.pollinations.ai) → App → Create で発行し、
  `app-key="pk_..."` 属性と Redirect URI を追加してください）。
- **審査API**: `POST https://gen.pollinations.ai/v1/chat/completions`
  （OpenAI互換 Chat Completions）に、接続で得たユーザー認可キー（`sk_`）を
  `Authorization: Bearer` で送ります。落書きモードでは canvas 画像を
  `image_url` の data URI として渡す vision 審査、一言モードでは text 審査です。
  応答は JSON（`clarity` / `originality` / `yukemuri` / `comment`）で受け取ります。
- **モデル**: デフォルトは `openai/gpt-5.4-nano`（画像入力対応、`paid_only: false` のため
  **Quest credit でデフォルト体験が完結**します）。任意で
  `anthropic/claude-sonnet-5.6`（paid-only）を特別審査員として選べます。
- **フォールバック**: 未接続・API失敗時はローカル審査員が
  線の量・描画範囲・色数・言葉の特徴から採点するので、キーなしでも最後まで遊べます。

## 技術 / Tech

- 静的HTML 1ファイル（CSS/JSインライン、ビルド不要）。外部依存は
  Pollinations Pay の drop-in スクリプトのみ。
- canvas描画（Pointer Events、色・太さ・戻す・全消し）、30秒タイマー、
  日替わりお題（日付シード）、結果カードPNG生成、履歴は `localStorage` に最大30件。
- ローカル確認: `python3 -m http.server` などで配信するか、`index.html` を直接開く。
  （Pollinations Pay の接続は公開URL上での利用を想定しています。）

## クエスト #23939 対応 / Quest fit

- AIがプレイヤーの描いたもの・書いたものを審査し、理由（コメント）を言うゲーム ✔
- Pollinations モデル基盤、ブラウザ完結、Pollinations が唯一の backend ✔
- プレイヤーがサインインして自分の残高で支払う（Pollinations Pay）✔
- デフォルト体験は Quest credit で動作し、paid-only モデルは任意 ✔
- 提出時は app submission form の Quest 欄に `#23939` を入れてください。
