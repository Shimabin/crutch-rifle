# 松葉杖ライフル

松葉杖が銃になった少年が、看護師や医者の大群から逃げて病院を脱出するブラウザゲーム。
5階の病室から、1階の門まで逃げきれ！

## 遊びかた

- スマホ：左下のスティックで移動、右下の「撃つ」「ジャンプ」
- PC：WASDで移動（矢印キーでもOK）、Jでジャンプ、スペースで撃つ
- 右上の ⌂ ボタンでタイトルにもどる

## ファイル

| ファイル | 内容 |
| --- | --- |
| `index.html` | ゲーム本体（three.js を CDN から読み込み） |
| `title.mp4` | タイトル画面のプレイ動画 |
| `howto.jpg` | 遊びかた画面の画像 |
| `*.mp3` | 効果音・BGM（index.html と同じ場所に置く） |
| （別ファイル）`worker.js` | ランキング用の Cloudflare Worker（GitHub には置かない） |

## GitHub Pages での公開

1. このフォルダの中身をリポジトリのルートに置いてプッシュ（リポジトリ名の例：`crutch-rifle`）
2. Settings → Pages → Branch を `main` / `(root)` にして保存
3. `https://shimabin.github.io/crutch-rifle/` のようなURLで遊べる

## ランキングの設定（Cloudflare Workers）

`RANK_URL` が空のあいだは、ランキングのボタンや登録欄は出ません（自己ベストだけ記録されます）。

1. Cloudflare のダッシュボード → **Storage & Databases → KV** →「Create」で名前空間を作る（名前は `crutch-rank` など何でもよい）
2. **Workers & Pages** →「Create」→「Create Worker」→ 名前を付けて（例：`crutch-rank`）Deploy
3. できた Worker の「Edit code」を開き、中身を全部消して `worker.js` を貼り付けて Deploy
4. Worker の **Settings → Bindings** →「Add」→「KV namespace」で、
   - Variable name：`RANK`
   - KV namespace：1 で作ったもの
   を選んで保存
5. Worker の URL（例：`https://crutch-rank.xxxx.workers.dev`）をコピー
6. `index.html` の `const RANK_URL = '';` の `''` の中にその URL を入れて、GitHub にプッシュし直す

動作確認：ブラウザで `https://crutch-rank.xxxx.workers.dev/top?by=time` を開いて `[]` と出れば OK。

### ランキングの決まり

- **⏱ タイム**：脱出できたときだけ登録。速い順（同じなら倒した数が多い順）
- **💥 倒した数**：捕まったときも登録できる。多い順
- どちらも上位20人を表示（保存は200件まで）
- 60秒より速いタイム、3000人を超える倒した数は不正とみなしてはじく（`worker.js` の `MIN_TIME`・`MAX_KNOCK` で変更できる）
- 同じ人からの送信は1分に1回まで
- 動作確認：`/top?by=time` と `/top?by=knock` を開いて `[]` と出ればOK
- ランキングを消したいときは、KV の `top_time`・`top_knock` というキーを削除する

## 音源

効果音・BGMは各配布元の利用規約に従って使用しています。
