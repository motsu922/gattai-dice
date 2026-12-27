# ASTRO BREEDER（試作）

ドット絵の生き物を合体させて育て、ダイス2個の出目で技が決まるオートバトルで戦う、スマホ縦持ち向けのブラウザゲームの試作です。

## 遊び方

公開版：https://astro-breeder.web.app/（Firebase Hosting）


`index.html` をブラウザで開くと遊べます。インストールは要りません。セーブはブラウザ（localStorage）に保存されます。

## 主な要素

- ダイス2個の出目で、敵も味方も技と装備が発動する同時ターンのバトル
- 2体を合体させて子を作る（残す技を選べる、突然変異・先祖返りあり、家系図）
- 技は「条件・範囲・効果・代償」のパーツでできている
- ほかのプレイヤーの星の探索（持ち主の相棒が必ず出る）と、系統ごとの狩り場
- メモリーチップで捕獲（出目の合計が目標以上なら成功）
- ショップ、装備、星の飾り、系統図鑑

## Firebase（セーブのクラウド保存と、ほかのプレイヤーの星）

`index.html` の `const FB_CONFIG=null;` に、Firebase のウェブアプリの firebaseConfig を入れると動きます。入れていないあいだは、今までどおりその端末だけで動きます。

1. Firebase で新しいプロジェクトを作る
2. Authentication で「匿名」を有効にする
3. Firestore Database を作り、ルールに `firestore.rules` の中身を貼る
4. ウェブアプリを追加して、firebaseConfig を `FB_CONFIG` に入れる

Claude のページの中では外部への通信が止められているので、Firebase につながるのは GitHub Pages などで公開したこのファイルです。

## Firebase Hosting への公開

main に変更が入ると、GitHub Actions が Firebase Hosting のサイト astro-breeder に自動で公開します（`.github/workflows/firebase-hosting.yml`）。リポジトリの Secrets に `FIREBASE_SERVICE_ACCOUNT`（サービスアカウントの鍵の JSON）が入っていないあいだは、公開をとばします。

## 注意

試作版です。数値はすべて仮です。見た目はすべてコードで描いています。
