# Home（入口）引き継ぎメモ（2026-12-25・バージョン 2026.12.25d）

公開する場所：https://kasashirina.github.io/home/
新しいチャットでは、このメモと **home-site.zip** を一緒に添付してください。

## はじめの準備（1回だけ）
1. GitHubで新しいリポジトリ `home`（Public）を作り、home-site フォルダの**中身**を全部アップロード。
2. Settings → Pages → Branch を `main` / `(root)` にして Save。
3. Google Cloud（Daysと同じクライアントID）の「承認済みのリダイレクト URI」に `https://kasashirina.github.io/home/` を足す（最後の / も必要）。
4. iPhoneのSafariで開いて「ホーム画面に追加」。

## 共通のしくみ（Claude向け）
- index.html 1ファイル。AIなし。ログインは Days/Shop/Cook と共通（localStorage `dg-tok`、自分が誰かは `ck-me`：w＝R、m＝U）。このアプリのキーは `hm-*`。
- 家族カレンダーに、2000-01-01 の「Days data」予定（shared `dk=1`、説明欄にJSON）として1件ずつ保存。`Eng` クラスが同期（syncToken、1分ごと）と送信待ちを受け持つ。知らない種類は無視する。

## Home のしくみ
- 書くのはお知らせの設定だけ（`push_w`・`push_m`・`notifycfg`）。ほかは読むだけ。今日とあしたの予定（くり返しもGoogleが展開）、`meal`・`recipe`（Cook）、`sitem`・`sx`（Shop）、`wish`・`bday`（Wish）、`growcfg`（Grow）、`todo`（Letter）、`trip`・`tpack`（Trip）、`cvac`（Care）、`htask`（House）、`shist`・`shset`（Shop の買った日と、かくす設定）。
- Memo・Closet・Lines はログインや保存場所が別なので、開くボタンだけ。
- Memory Maker のアドレスは `/memory-maker/` としている。ちがう名前で公開しているときは `APPS` の mm を直す。
- ボタンの並び・かくす・足したリンクは、端末ごと（`hm-set`）。
- manifest の scope を `/` にして、ほかのアプリも Home の中で開くようにしている（iPhone実機で要確認）。

## お知らせ（通知）のしくみ
- 送るのは Cloudflare Workers の「お知らせ係」（`Notify/worker.js`。5分ごとの Cron `*/5 * * * *`）。準備は `Notify/準備のしかた.html`。
- 秘密の値は `GOOGLE_KEY`（サービスアカウントのJSON）だけ。Cloudflare の Secret に入れる。**GitHubに入れない。** 送り主の鍵（VAPID）は、GOOGLE_KEY から毎回同じものを作るので、保管しない。GOOGLE_KEY を変えたら、Home で「アドレスを変える」→つなぎ直す。
- お知らせ係は、家族カレンダーを読むだけの権限でログインする。非公開の予定の中身を読むため、共有は「予定の変更権限」が必要。何も保存しない。
- `notifycfg`：url, key, sa。`push_w`/`push_m`：mail, subs `[{e,p,a,n,at}]`（端末ごとの届け先）, set `{種類:[オン,時刻]}`。
- 種類：today, meal, letter, care, house, trip, bday, grow, shop（初めはオフ）。文面は worker.js の `MAKE`。
- iPhone は、ホーム画面に追加した Home でだけ届く。`sw.js` は通知を出すだけで、ページは保存しない。

## 確認したこと・まだのこと
- 偽のGoogleを使い、Chromeで2人分の動きを確認ずみ。
- お知らせ係は、Cloudflare と同じ実行環境（workerd）で、暗号・署名・時刻・人ごとの内容を確認ずみ。
- **まだ**：Cloudflare での実際の送信、iPhone への到着、本物のGoogle、iPhone実機。


## 2026-12-25 デザイン変更（中間）
- index.html だけを新しいデザインに変えました。記録の形・つなぎ方は前と同じです。
- 前の index.html と zip は「デザイン変更前_20261225」にあります。
- アイコンは変えていません。

## 2026-12-26 GitHub に置いた（2026.12.26a）
- 元になるのは、これからは GitHub の `home`。Mac の古い index.html で上書きしない。
- まだ GitHub にないアプリ（cook・wish・letter・trip・care・play・house・lines）のボタンは外してある。置いたら、index.html の `for(const k of[...])delete APPS[k]` から名前を消す。cook を置くまで、ごはんの箱も出ない。
- お知らせ係のプログラムは、`notify`（Private）にある。

## 2026-12-27 配置の変更（バージョン 2026.12.27b）
- 変えたのは index.html だけ。色・線・アイコン・記録の形・つなぎ方は前と同じ。
- 並び：日付 → 今日とあしたの予定（1枚のカード）→ ごはん（Cook を置いたら出る）・買うもの → もうすぐ。
- アプリ：スマホ（899px以下）は画面の下に固定。並び順のはじめの5つ＋「すべて」。Mac は左に固定で全部。
- 予定の色は Days のラベルと同じ。だれの予定かも出す。あしたの予定は Soon から外した。
- Soon は5件まで。まだ置いていないアプリ（`APPS` から消しているもの）の行は、押せない表示にする。
- 同期のようすは日付の横。つながらない時だけ、日付の下に1行出す。
- 日をまたぐ予定は、2日目から時刻の代わりに「つづき」と出す。
