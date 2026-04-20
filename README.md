# Header / Footer Commonization（JavaScript）

## ■ 概要

JavaScriptを用いて、Webサイトのヘッダー・フッターを共通化する仕組みを実装したサンプルです。
外部HTMLを動的に読み込みページへ挿入することで、複数ページにおけるレイアウトの再利用性と保守性の向上を実現します。

---

## ■ 背景・課題

・複数ページで同一のヘッダー・フッターを管理する必要があった。
・各ページごとに個別に実装されていたため、全ページの修正に時間がかかっていた。
・修正漏れによる表示崩れや不整合が発生していた。

---

## ■ 解決方法

ヘッダー・フッターを外部HTMLとして分離し、JavaScriptの`fetch`を用いて非同期で読み込み、DOMへ挿入することで共通化を実現しました。

---

## ■ 実装内容

・ヘッダー・フッターの外部ファイル化
・`fetch`による非同期データ取得
・`Promise.all`による並列処理
・`insertAdjacentHTML`によるDOM操作
・エラーハンドリングの実装

---

## ■ コード

```javascript id="core-js"
var HEADER_URL = 'header.html';
var FOOTER_URL = 'footer.html';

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
    document.body.insertAdjacentHTML('afterbegin', headerHtml);
    document.body.insertAdjacentHTML('beforeend', footerHtml);
  })
  .catch(function(e) {
    console.error('header/footer load failed', e);
  });
}

document.addEventListener('DOMContentLoaded', main);
```

---

## ■ 工夫した点

・非同期処理を利用し、複数ファイルの読み込みを効率化
・エラー時のログ出力によりデバッグ性を向上
・共通化により修正箇所を1箇所に集約し保守性を向上

---

## ■ 想定される効果

・レイアウト修正の工数削減
・人的ミスの防止
・コードの再利用性向上

---

## ■ 補足（実務での応用）

実務においても、複数ページで共通レイアウトを扱う際に同様の考え方を応用可能です。
特に更新頻度の高い要素の管理効率向上に有効です。

---

## ■ 今後の改善案

・async/awaitによる可読性向上
・ローディング表示の追加
・キャッシュ制御の導入

---
