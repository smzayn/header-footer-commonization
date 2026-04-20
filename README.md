# Header / Footer Commonization（JavaScript）

## ■ 概要

JavaScriptを用いて、Webサイトのヘッダー・フッターを共通化する仕組みを実装したサンプルです。
外部HTMLを動的に読み込みページへ挿入することで、複数ページにおけるレイアウトの再利用性と保守性の向上を実現します。

---

## ■ 背景・課題

複数ページに同一のヘッダー・フッターを持つWebサイトでは、各HTMLを個別に修正する必要があり、以下の課題がありました。

・修正工数が増加する
・修正漏れによる不整合が発生する
・保守性が低下する

---

## ■ 解決方法

ヘッダー・フッターを外部HTMLとして分離し、JavaScriptの`fetch`を用いて非同期で読み込み、DOMへ挿入することで共通化を実現しました。

また、サーバーサイドのテンプレートエンジンを利用できない環境を想定し、フロントエンドのみで完結する構成としています。

---

## ■ 実装内容

・ヘッダー・フッターの外部ファイル化
・`fetch`による非同期データ取得
・`Promise.all`による並列処理
・`insertAdjacentHTML`によるDOM操作
・エラーハンドリングの実装

---

## ■ コード

```javascript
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

## ■ 使用方法

HTMLファイルに以下のスクリプトを記述することで、ヘッダー・フッターが自動的に読み込まれます。

```html
<script src="common/js/main.js"></script>
```

※ ローカル環境では`fetch`が制限される場合があるため、ローカルサーバー環境での実行を推奨します。

---

## ■ 工夫した点

・`Promise.all`を使用し、ヘッダー・フッターを並列で取得することで読み込み効率を向上
・エラー発生時にログ出力を行い、デバッグ性を向上
・共通化により修正箇所を1箇所に集約し、保守性を向上

---

## ■ 効果

・レイアウト修正の工数削減
・修正漏れの防止
・コードの再利用性向上

---
