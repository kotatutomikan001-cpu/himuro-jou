# 風雲！氷室城

氷室うつろを題材にしたミニゲーム集です。
公開URL: https://kotatutomikan001-cpu.github.io/himuro-jou/

## 構成

```
himuro-jou/
├── index.html                  … 大元タイトル画面＋ゲーム選択メニュー
├── title.jpg                   … 大元タイトル画像（index.htmlが表示）
├── ogp.jpg                     … X共有用OGP画像（1200×630）
└── games/
    └── hoshi-no-kitsune/
        └── index.html          … 1作目『星のきつね（仮）』
```

- 直下の `index.html` がタイトル画面（`title.jpg`）を表示し、
  タップ／クリック／Enterキー／ゲームパッドのA・STARTで
  ゲーム選択メニューに進みます。
- 各ゲームは `games/<ゲーム名>/index.html` に置きます。
  URLは `https://kotatutomikan001-cpu.github.io/himuro-jou/games/<ゲーム名>/` になります。
- ゲーム側から大元へ戻るリンクは `../../` を指します。

## ゲームの追加手順

1. `games/` の下に新しいフォルダを作り、ゲームの `index.html` を置く
   （例: `games/new-game/index.html`）。
2. 直下 `index.html` のスクリプト冒頭にある `GAMES` 配列に1行足す。

   ```js
   { name: "あたらしいゲーム", desc: "せつめい文", url: "games/new-game/" },
   ```

   まだ公開しない枠は `{ name: "？？？", desc: "つぎのゲームは まだ ひみつ…", locked: true }`
   のままにしておくと、選んでも進めない「？？？」表示になります。
3. ゲーム側のOGPは、直下の `ogp.jpg` を絶対URLで指すか、
   ゲーム専用の画像をそのフォルダに置いて指し替える。
4. ゲームのタイトル画面・クリア画面などに
   `<a href="../../">◀ 氷室城へもどる</a>` の戻るリンクを付ける。

## push時の置き方

このフォルダの中身をそのままリポジトリ（himuro-jou）の直下に置きます。
直下にあった旧 `index.html`（星のきつね単体）は
`games/hoshi-no-kitsune/index.html` へ移る形になるので、
直下の `index.html` は大元タイトル画面のものに差し替えてください。
`title.jpg` と `ogp.jpg` もリポジトリ直下に置きます。

(C) 1987 HIROPON-SOFT / SHACHI
