# space-soundboard

DWA防災情報センターのXスペース配信で使うツールです。

## 中身

| ファイル | 内容 |
| --- | --- |
| `index.html` | 音声ボード。台本のセリフ、相槌・リアクション、効果音・BGMをボタンで鳴らします。スマホ向けです |
| `prompter.html` | 音声追従プロンプター。原稿を読み上げると、読んでいる文に色が付き、自動でスクロールします。パソコンのChromeかEdgeで使います |

GitHub Pages を有効にすると、次のURLで開けます。

- 音声ボード：`https://mkms0822-ops.github.io/space-soundboard/`
- プロンプター：`https://mkms0822-ops.github.io/space-soundboard/prompter.html`

## プロンプターの使い方

1. パソコンのChromeかEdgeで `prompter.html` を開きます
2. 「聞き取り開始」を押して、マイクを許可します
3. 原稿を読むと、読んでいる文に黄色い色が付きます
4. ずれたら読みたい文をクリック。キーボードの ↓ で次の文、↑ で前の文に移れます
5. 別のスペースで使うときは「原稿を差し替え」に台本を貼り付けます（`#` で始まる行は見出し、`［` で始まる行は進行メモ）

音声認識にはブラウザの機能を使うため、声はGoogleなどのサーバーに送られ、ネット接続が必要です。

## クレジット

- 音声ボードの声：VOICEVOX:春日部つむぎ（[利用規約](https://tsumugi-official.studio.site/rule)）
- 効果音・BGM：このツール用に作ったオリジナルです
