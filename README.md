# Header / Footer Commonization（JavaScript）

## ■ 概要

JavaScriptを用いて、Webサイトのヘッダー・フッターを共通化する仕組みのサンプルです。
外部HTMLを動的に読み込み、DOMへ挿入することで、複数ページにおけるレイアウトの再利用性と保守性を向上させます。

---

## ■ 背景・課題

複数ページに同一のヘッダー・フッターを持つWebサイトでは、以下の課題がありました。

* 各ページごとに修正が必要で工数がかかる
* 修正漏れによる表示不整合が発生する
* コードの重複により保守性が低下する

---

## ■ 解決方法

ヘッダー・フッターを外部HTMLとして分離し、JavaScriptの`fetch`を用いて非同期で取得、DOMへ挿入することで共通化を実現しました。

また、SSIやテンプレートエンジンなどのサーバーサイド技術を使用せず、フロントエンドのみで完結する構成としています。

---

## ■ ディレクトリ構成

```id="dir001"
project/
├── index.html
├── about.html
├── common/
│   ├── fragments/
│   │   ├── header.html
│   │   └── footer.html
│   └── js/
│       └── main.js
```

---

## ■ 動作イメージ

1. ページ読み込み時に `header.html` と `footer.html` を取得
2. headerは `<body>` の先頭に挿入
3. footerは `<body>` の末尾に挿入

---

## ■ 使用方法

### ① HTMLにスクリプトを記述

```html id="html001"
<body>
  <main>
    コンテンツ
  </main>

  <!-- JS読み込み -->
  <script src="common/js/main.js"></script>
</body>
```

---

### ② JavaScript（main.js）

```javascript id="js001"
var HEADER_URL = '/common/fragments/header.html';
var FOOTER_URL = '/common/fragments/footer.html';

function main() {
  Promise.all([
    fetch(HEADER_URL).then(function(r) {
      if (!r.ok) throw new Error('header load failed');
      return r.text();
    }),
    fetch(FOOTER_URL).then(function(r) {
      if (!r.ok) throw new Error('footer load failed');
      return r.text();
    })
  ])
  .then(function([headerHtml, footerHtml]) {
    // bodyの先頭にheaderを挿入
    document.body.insertAdjacentHTML('afterbegin', headerHtml);

    // bodyの末尾にfooterを挿入
    document.body.insertAdjacentHTML('beforeend', footerHtml);
  })
  .catch(function(e) {
    console.error('header/footer load failed', e);
  });
}

document.addEventListener('DOMContentLoaded', main);
```

---

## ■ 特徴

* サーバー設定不要（SSI不要）
* 静的サイトでも利用可能
* コードの重複を削減
* 保守性の向上

---

## ■ エラーハンドリング

読み込みに失敗した場合、コンソールにエラーを出力します。

```javascript id="err001"
console.error('header/footer load failed', e);
```

---

## ■ 注意点

* `file://` で開くローカル環境では `fetch` が制限される場合があります
  → Live Serverなどのローカルサーバーを使用してください
* パスは環境に応じて適宜調整してください

---

## ■ 工夫した点

* `Promise.all`を用いた並列処理により、読み込み効率を向上
* エラーハンドリングを実装し、デバッグ性を向上
* 共通化により修正箇所を1箇所に集約

---

## ■ 効果

* レイアウト修正工数の削減
* 修正漏れの防止
* 再利用性・保守性の向上

---
