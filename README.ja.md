> **メインのページは[norika1207-lab/Briareus](https://github.com/norika1207-lab/Briareus/blob/main/README.ja.md)に移りました。** ここからのダウンロードも引き続き使えます。

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a></p>

<p align="center"><a href="https://briareus.argonixy.com/ja/"><img src="images/hero-ja.png" alt="Briareusは1台のMacで複数のClaudeアカウントを同時に開けます" width="100%"></a></p>

# Briareus：1台のMacで複数のClaudeアカウントを同時に使う

Claudeのアカウントを2つでも3つでも、それぞれ別のウインドウ、別のログインで同時に開けます。ログアウトは不要です。CodexとGrokも複数アカウントで使えます。

別のアカウントへ移るときは、Claude Codeのセッションをまとめて引き継げます。どのセッションが利用枠を使っているかも確認できます。

### [macOS版をダウンロード](https://github.com/norika1207-lab/briareus-claude-multi-account/releases/latest) · [ブラウザで試す](https://briareus.argonixy.com/ja/demo.html) · [公式サイト](https://briareus.argonixy.com/ja/)

7日間は無料で、ライセンスキーも不要です。その後は[US$19の買い切り](https://buy.polar.sh/polar_cl_XXM8cJcVojYN6kgirEtQOX2W1pFQzrQuhmPn40OdYCr)で、お持ちのすべてのMacで使えます。

> アプリは英語、日本語、繁体字中国語に対応し、macOSの言語に合わせて表示されます。下の画面は英語表示です。

## できること

| やりたいこと | Briareusなら |
|---|---|
| クライアントごとにClaudeアカウントを分けたい | クライアントのフォルダを1つのアカウントに固定し、別のアカウントからのClaude Codeの送信を事前に止め、毎月クライアント別のレポートを作る |
| 仕事用と個人用のClaudeを同時に開きたい | アカウントごとに別のウインドウ、別のログインで開く |
| アカウントを替えても作業を続けたい | Claude Codeのセッションを、子セッションとサイドバーのグループごと引き継ぐ |
| 別のMacで続きをしたい | 2台を一度ペアリングすれば、遅れているセッションは自動で追いつく |
| 使っていないのに利用枠が減る理由を知りたい | セッションごとの割合と、自分の指示か自動起動かを表示する |
| 1つのセッションで2アカウント分の枠を減らしたくない | Claude Codeの各セッションを、同時に1アカウントだけが使えるようにする |
| 自分で作った2つ目のClaudeをそのまま使いたい | 自動で見つけて引き継ぐ。ファイルの移動も再ログインも不要 |
| メモリとディスクの空きを増やしたい | アカウントごとのメモリとCPUを表示し、古いキャッシュや使い終わったワークツリーを片付ける |

## クライアントごとに1つのClaudeアカウント

<img src="images/clients.webp" alt="Briareusのクライアント画面：クライアント、Claudeアカウント、指示の数、作業時間、使用量" width="100%">

クライアントのフォルダと、使うアカウントを選びます。そこで別のアカウントから送ろうとすると、Briareusが送信前に止めます。月末には、日付、作業時間、作業内容をまとめたページをクライアントごとに書き出せます。対象は、このMacのClaude Codeです。

## 同じセッションで、2つのアカウントの枠を減らさない

<img src="images/guard-ja.png" alt="同じClaude Codeセッションが2つのアカウントの利用枠を消費しないように保護" width="100%">

セッションを別のアカウントへコピーしても、元のアカウントでは定期起動、バックグラウンド処理、ほかのセッションからのメッセージが動き続けることがあります。何も入力していないのに両方の枠が減ります。保護をオンにすると、もう一方は送信前に止まります。

## Claudeの利用枠を何が使っているか分かる

<img src="images/usage.webp" alt="アカウント別、セッション別のClaude使用量モニター" width="100%">

緑は自分の指示、赤は定期起動、黄色はバックグラウンド処理です。セッションが勝手に動き続けると警告が出ます。

## Claude Codeのセッションを別アカウントへ移す

<img src="images/sessions.webp" alt="Claude Codeのセッションをアカウント間で移動、共有" width="100%">

移す元のアカウントを選び、いくつかにチェックを入れるか、すべて選択して、移す先のアカウントの横にある「送る」を押します。両方に表示しておきたいときは「同期」を押します。進み具合はバーで表示されます。親子関係とサイドバーの並びはそのままです。移動後に結果を照合し、足りないものがあれば一覧で示します。

## すべてのアカウントを1か所で管理

<img src="images/accounts.webp" alt="1つのmacOSアプリで複数のClaude、Codex、Grokアカウントを管理" width="100%">

名前を付けて追加し、ログインするだけです。各アカウントにはメールアドレスと残り枠が表示されるので、どれを開けばよいか分かります。メニューバーでも、今週の残りを確認できます。

## アプリごとの対応

| | Claude | Codex | Grok |
|---|---|---|---|
| 複数アカウントを同時に開く | 対応 | 対応 | 対応 |
| アカウント間のセッション移動 | 対応 | 未対応 | 未対応 |
| 2台のMacでセッションを同期 | 対応 | 未対応 | 未対応 |
| 利用枠の保護 | 対応 | 未対応 | 未対応 |
| セッション別の使用量 | 対応 | 未対応 | 未対応 |

## インストール

1. [Releases](https://github.com/norika1207-lab/briareus-claude-multi-account/releases/latest)から`Briareus-1.1.0.dmg`をダウンロードします。
2. Briareusを「アプリケーション」へドラッグして開きます。試用は自動で始まります。
3. アカウントを追加して名前を付け、開いたウインドウでログインします。

[Homebrew](https://github.com/norika1207-lab/homebrew-tap)でもインストールできます。

```bash
brew install --cask norika1207-lab/tap/briareus
```

macOS 12以降に対応し、AppleシリコンとIntelの両方で動きます。Appleの公証を受けた署名済みアプリです。

## 解説記事

- [手動で1台のMacに2つのClaudeアカウントを開く](https://briareus.argonixy.com/ja/two-claude-accounts-on-one-mac.html)
- [Claude Codeのアカウント切り替え](https://briareus.argonixy.com/ja/claude-code-switch-account.html)
- [CLAUDE_CONFIG_DIRの使い方](https://briareus.argonixy.com/ja/claude-config-dir.html)
- [Claude Codeの履歴やセッションが消えたとき](https://briareus.argonixy.com/ja/claude-code-sessions-disappeared.html)
- [セッションを別のパソコンへ移す](https://briareus.argonixy.com/ja/claude-code-move-session-to-another-computer.html)
- [Claudeの利用枠が勝手に減る理由](https://briareus.argonixy.com/ja/session-charged-twice.html)
- [1台で複数のCodexアカウント](https://briareus.argonixy.com/ja/codex-multiple-accounts.html)
- [クライアント別のClaude Code作業時間](https://briareus.argonixy.com/ja/claude-code-time-tracking-per-client.html)
- [CC SwitchとBriareusの違い](https://briareus.argonixy.com/ja/cc-switch-vs-briareus.html)

## よくある質問

### 1台のMacで2つのClaudeアカウントに同時にログインできますか？

できます。アカウントごとに別のデータフォルダを使うため、両方ともログインしたままウインドウを開いておけます。今お使いのClaudeのログインには影響しません。

### Claude Codeに対応していますか？

Claudeデスクトップアプリ内のClaude Codeセッションに対応しています。

### Claudeの利用枠は増えますか？

増えません。各アカウントの上限はAnthropicが決めたとおりです。Briareusは何に使ったかを見えるようにし、同じ作業で二重に消費するのを防ぎます。

### パスワードや会話は送信されますか？

送信されません。ログインは公式アプリの中で行います。認証時に送るのは、ライセンスキーとそのMacの識別子だけです。

### 削除するには？

使用量の画面で保護をオフにしてから、アプリをゴミ箱に入れてください。公式アプリとセッションはそのまま残ります。

## このリポジトリについて

ダウンロード、紹介、[不具合の報告](https://github.com/norika1207-lab/briareus-claude-multi-account/issues)のためのページです。Briareusは商用ソフトウェアで、ソースコードは公開していません。

Briareusは独立したソフトウェアで、Anthropic、OpenAI、xAIとの提携、後援、承認の関係はありません。Claude、Codex、Grokは各社の商標です。各サービスの利用規約を守ってお使いください。画面はサンプルデータです。
