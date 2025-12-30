# チャット欄リアルタイム翻訳([没入型翻訳](https://chromewebstore.google.com/detail/immersive-translate-trans/bpoadfkcbjbfhfodiogcnhhhpibjhbnh?hl=ja))
Twitchのコメント欄をリアルタイムで翻訳してくれる拡張機能。初期設定はMicrosoft翻訳。ほかにも選択肢はあるが、Microsoft翻訳かGoogle翻訳でないと、
視聴者の多い配信ではスピードが追い付かない


# 配信音声翻訳([Speech Translator](https://chromewebstore.google.com/detail/speech-translator/jodfjmaiakpnmeddgpeflpafebmlhppn?hl=ja))
配信の音声を翻訳することができる拡張機能。正確にはPCに流れる音声を翻訳する。
speach translatorを入れたら設定を開き、INSTRUCTIONから各環境に合わせた初期設定を実施
<img width="962" height="873" alt="image" src="https://github.com/user-attachments/assets/707920a5-0141-42d4-b94c-2543f4abb483" />


# おまけ 隠しライトモード([stylus](https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne?hl=ja&utm_source=))
stylusを入れることでWebページのCSS（スタイルシート）を拡張機能で上書きすることができる。
https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne?hl=ja&utm_source=

speach translatorはtwitchがダークモード状態だと、字幕背景が透過できないため、stylusというを用いてtwitchのスタイルシートを上書き。
外見はダークモード状態だがspeach translatorにはライトモードと識別されるように設定。

拡張機能の管理からスタイルの新規作成
以下のように記載
<img width="795" height="375" alt="image" src="https://github.com/user-attachments/assets/22aecc2e-877c-4b4a-9836-09ada16f686a" />
> @-moz-document domain("twitch.tv") {
>   /* Speech Translatorがライトと認識 */
>   html, body {
>     color-scheme: light !important;
>   }
>   
>   /* ダークUIは完全維持 */
>   :root {
>     color-scheme: dark !important;
>   }
>   
>   /* チャット背景透過用 */
>   .chat-scrollable-area {
>     background: rgba(0,0,0,0.8) !important;
>   }
> }
> @-moz-document domain("twitch.tv") {
> /* Speech Translatorがライトと認識 */
> HTML、本文 {
> カラースキーム:ライト!重要;
>   }

> /* ダークUIは完全維持 */
> :根{
> カラースキーム:暗い!重要;
>   }

> /* チャット背景透過用 */
> .chat-scrollable-area {
> 背景:RGBA(0,0,0,0.8) !重要;
>   }
> }

字幕背景が透過される
<img width="845" height="197" alt="image" src="https://github.com/user-attachments/assets/cb37cd16-d399-4f10-ba62-7e6468102c44" />
<img width="816" height="179" alt="image" src="https://github.com/user-attachments/assets/473e7552-40b0-4982-8b92-4514f05bca16" />


