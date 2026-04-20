# Header / Footer Commonization（JavaScript）

## ■ 概要
JavaScriptを用いて、Webサイトのヘッダー・フッターを共通化する仕組みのサンプルです。  
外部HTMLを動的に読み込みページへ挿入することで、複数ページにおけるレイアウトの再利用性と保守性を向上させます。

---

## ■ 背景・課題
複数ページに同一のヘッダー・フッターを持つWebサイトでは、以下の課題がありました。

- 修正工数が増加する  
- 修正漏れによる不整合が発生する  
- 保守性が低下する  

---

## ■ 解決方法
ヘッダー・フッターを外部HTMLとして分離し、JavaScriptの`fetch`で非同期に読み込み、DOMへ挿入することで共通化を実現しました。  

サーバーサイド技術（SSI / テンプレートエンジン）を使わず、フロントエンドのみで完結する構成です。

---

## ■ ディレクトリ構成
```
project/
├── index.html
├── common/
│   ├── fragments/
│   │   ├── header.html
│   │   └── footer.html
│   └── js/
│       └── main.js
```

---

## ■ 実装内容
- ヘッダー・フッターの外部ファイル化
- `fetch`による非同期取得
- `Promise.all`による並列処理
- `insertAdjacentHTML`によるDOM挿入
- エラーハンドリング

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

## ■ 使用方法

### ① HTMLに記述
```html
<body>
  <!-- コンテンツ -->

  <script src="common/js/main.js"></script>
</body>
```

※ スクリプトは`body`の最後に配置してください。

---

## ■ 注意点
- ローカル環境では`fetch`が制限される場合があります  
  → Live Serverなどのローカルサーバーを使用してください
- パスは環境に応じて調整が必要です

---

## ■ 工夫した点
- `Promise.all`により並列取得し、読み込み速度を改善
- エラーハンドリングを実装し、障害時の原因特定を容易にした
- 共通化により修正箇所を1箇所に集約

---

## ■ 効果
- レイアウト修正工数の削減
- 修正漏れの防止
- コードの再利用性・保守性向上

---

## ■ 今後の改善
- ES Modules化
- キャッシュ制御の導入
- ローディング表示の追加
