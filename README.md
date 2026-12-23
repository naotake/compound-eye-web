# compound-eye-web

ブラウザで遊べる音の試作（まほろばと、compound-eye-camera プロジェクトの試作）を公開する場所です。

公開ページ: https://naotake.github.io/compound-eye-web/

## 試作一覧

- [Mahoroba](https://naotake.github.io/compound-eye-web/mahoroba/) — 8つの循環が重なった所で音が鳴るアンビエント楽器
- [Studio (Tone.js版)](https://naotake.github.io/compound-eye-web/studio/) — 画像の特徴量から音を生成するスタジオ
- [Karplus-Strong v1](https://naotake.github.io/compound-eye-web/studio/karplus_strong_v1.html) — 弦モデル音源の初期試作
- [Camera Sound (Pure Data / WebPD版・最新)](https://naotake.github.io/compound-eye-web/pd-camera/) — カメラ映像から Pure Data パッチ（WebPD/wasm）で音を生成、カメラ許可が必要

## 構成

- `index.html` — 入口ページ
- `mahoroba/` — まほろばのブラウザ版。別の非公開リポジトリで組み立てた1枚のページなので、ここでは直接直さない
- `studio/` — Tone.js 版の試作一式（`index.html`, `features.js`, `generators.js`, `melody.js`, `scope.js`, `karplus_strong_v1.html`）

本体プロジェクトのリポジトリは非公開です。
