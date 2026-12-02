# 設計メモ

最終更新: 2026-12-02

このドキュメントは「どう作ったか」を記録する。何を作るかは [requirements.md](requirements.md)、
動かし方は [../README.md](../README.md) を参照。

## 方針

業務フローと画面を検証する試作として始まり、現在は実際の在庫管理業務で使われている本番システム。
複数人での同時利用に耐える必要が出てきたため、**データの保存先を Microsoft 365 の SharePoint
リストに切り替えた**。見た目・操作感・ビルド構成（サーバー・DB・ビルドツール無し、HTML / CSS /
素の JavaScript のみ）は試作段階から変えていない。

- ES Modules は `file://` で動かないため、classic script ＋ グローバル名前空間 `App` を使う。
- 外部 CDN・Web フォント・画像を使わず、`src/js/vendor/` に取り込んだライブラリ（バーコード読み取り・
  MSAL）以外は実行時に外部へアクセスしない。
- 見た目はモダン（白基調・アクセント1色・余白多め・薄い影）。
- バーコード読み取り（カメラ）を使う場合のみ、`https`、または `http://localhost` などの**セキュアなコンテキスト**が必要。
  スマートフォンから「パソコンのIPアドレスに `http://` でアクセス」する構成ではカメラを使えない（ブラウザがブロックする）。
  `scanner.js` の `describeError()` がこの場合に理由を案内する。スマートフォンでカメラを使いたい場合は
  `scripts/start.sh` の代わりに `scripts/start-https.sh` を使う（自己署名証明書でHTTPS配信する。詳細は後述）。
- 通常品とフィルター品は、商品マスタ・在庫ともに `category` / `stockType` で分離した別ラインとして扱う。
- **データはMicrosoft 365アカウントでのサインインが必須**。サインインしていない状態では
  在庫データに一切アクセスできない（`#signin-gate`）。

## SharePoint / Microsoft Graph バックエンド

商品マスタ(Products)・在庫(Items)・出庫履歴(Shipments)の3つは、すべて Microsoft Graph API
経由でSharePointリストに保存する。アプリ自身はサーバーを持たず、ブラウザから直接Graph APIを
呼ぶ（SPA + PKCE構成）。ローカルには一切データを保存しない（MSALのトークンキャッシュを除く）。

- **サインイン**: `src/js/auth.js`（`App.auth`）が MSAL Browser（`src/js/vendor/msal-browser.min.js`）
  でEntra ID（Azure AD）にサインインする。`loginRedirect` 方式。MSAL v3は `initialize()` の完了を
  待たずに他のAPIを呼ぶとエラーになるため、`ready()` で毎回ラップしている。
- **アクセス許可のスコープ**: `SCOPES`（[auth.js:13](../src/js/auth.js)）は委任された
  `Sites.Selected` + `User.Read`。以前はテナント内の全SharePointサイトに読み書きできる
  `Sites.ReadWrite.All` を使っていたが、権限を最小限にするため`Sites.Selected`に絞り込んだ
  （2026年9月）。`Sites.Selected`は「委任されたアクセス許可」として追加し、かつ対象サイト
  （このアプリが使うSharePointサイト）に対して、Graph APIの`POST /sites/{siteId}/permissions`で
  このアプリのクライアントID宛に`roles: ["write"]`を個別に付与しておく必要がある（Entra ID側で
  権限を追加するだけでは、どのサイトに触れていいかは決まらない）。この個別付与は
  Graph Explorer（https://developer.microsoft.com/en-us/graph/graph-explorer）等から
  管理者権限のあるアカウントで一度実行すればよく、コード側の変更は不要。
- **Graph呼び出し**: `src/js/graph-client.js`（`App.graph`）が全リスト共通のfetchラッパー
  （認証ヘッダー付与・ページング・ETag対応）を提供する。`App.store` はこれ経由でのみSharePointに触れる。
- **サイト参照**: `nittoairtech.sharepoint.com:/sites/p:` というパスベース参照を使い、事前のサイトID取得を省略している。
- **リストの参照方法（要注意）**: Productsリストは表示名 `Products` でそのまま名前解決できたが、
  ItemsとShipmentsリストは表示名では見つからず（原因不明、SharePoint側の内部名が表示名と一致していない
  可能性）、`graph-client.js` の `LIST_IDS` でリストのGUIDを直接指定している。
  新しいリストをGraph経由で追加する場合は、まず表示名で `listItems()` を試し、
  `No resource was found matching this query` になったら、SharePointの「リストの設定」ページ
  （`listedit.aspx?List={GUID}`）でGUIDを確認して `LIST_IDS` に追加する。
- **列の内部名とのズレ（要注意）**: SharePointの列の「内部名」は表示名と異なる場合がある
  （実例: Productsリストの「ProductCode」列は、実際の内部名が `ProductsCode` だった）。
  列を新設・変更したときは、その列を右クリック→リンクをコピーして得られる
  `FldEdit.aspx?List={GUID}&Field=内部名` のURLで実際の内部名を確認してから
  `store.js` の `xxxToFields` / `xxxFromGraphItem` を書くこと。
- **複数人同時アクセスへの排他制御**: `App.graph.updateWithRetry(listName, itemId, mutateFn)` が
  ETag（`If-Match`）付きPATCHを使い、他の人が先に書き込んでいた場合（412）は最新状態を取り直して
  `mutateFn` に再判定させる。`store.js` の `ship()` / `cancelShipment()` はこれを使って在庫(Items)の
  状態を更新しており、`mutateFn` が既に目的の状態になっていることを検知したら `null` を返して
  書き込みをスキップする（＝他の担当者が先に出庫済みなら、上書きせず対象から除外する）。

## ファイル構成

```
src/index.html            15画面ぶんの section とタブナビ（月次締め・ヘルプはタブでなくヘッダーのボタンから開く）
src/css/style.css         デザイントークン（CSS変数）＋レイアウト＋コンポーネント
src/js/auth.js            Microsoft 365サインイン（MSAL Browser）とトークン取得
src/js/graph-client.js    Microsoft Graph API共通ヘルパー（ページング・ETag対応）
src/js/store.js           データモデル（商品マスタ／在庫／出庫／出荷先マスタ）/ Graph経由でのSharePoint永続化 / 検索・集計・バリデーション
src/js/ui.js              タブ切替・テーブル生成・トースト・確認ダイアログ・表示整形・CSV読み込み
src/js/inventory.js       在庫一覧（通常品、明細 / 商品まとめ）＋検索＋選択
src/js/products.js        商品管理（通常品の商品マスタの登録・編集・削除）
src/js/destinations.js    出荷先マスタ（出荷先コード・小番・出荷先名1/2の登録・編集・削除、CSV一括登録）
src/js/inbound.js         入庫（通常品、商品コード/製品名の自由入力＋数量・入庫した人など）
src/js/inbound-history.js 入庫履歴（通常品、入庫1回＝1行で一覧表示＋数量等の編集）
src/js/scanner.js         バーコード読み取り（カメラ。BarcodeDetector API、無ければ vendor/zxing.min.js にフォールバック）
src/js/vendor/            CDNを使わず取り込んだ外部ライブラリ（zxing.min.js、msal-browser.min.js。詳細は vendor/README.md）
src/js/shipping.js        出庫（通常品、必須項目チェック、出荷先マスタからの自動入力）
src/js/history.js         出庫履歴（通常品）・キャンセル
src/js/filter-products.js フィルター商品管理（フィルター品の商品マスタの登録・編集・削除）
src/js/filter-inbound.js  フィルター入庫（フィルター品、製造番号・入荷日付）
src/js/filter-inbound-history.js フィルター入庫履歴（在庫中・出庫済みを問わず一覧表示＋製造番号等の編集）
src/js/filter-shipping.js フィルター出庫（在庫の選択＋出庫フォームを1画面に統合、出荷先マスタからの自動入力）
src/js/filter-history.js  フィルター出庫履歴・キャンセル
src/js/month-locks.js     月次締め（対象月の入庫・出庫記録を編集・削除・キャンセル不可にする／解除する）
src/js/app.js             起動処理（サインイン確認 → データ読み込み → 各画面初期化）
```

読み込み順は
`msal-browser → auth → graph-client → store → ui → inventory → products → destinations → filter-products → scanner → inbound → inbound-history → filter-inbound → filter-inbound-history → shipping → filter-shipping → history → filter-history → month-locks → app`。
`src/js/scanner.js` は `inbound.js` より前に読み込む。`src/js/app.js` が `DOMContentLoaded` で初期化し、
サインイン済みアカウントがあれば `App.store.load()`（Graphからの読み込み、非同期）を待ってから各画面を初期化する。

## データモデル

商品マスタ・在庫・出庫履歴は、それぞれSharePointの Products / Items / Shipments リストの1行に対応する。
`id` はSharePointのリストアイテムID（整数の文字列）。`store.js` はGraphから読み込んだリストアイテムを
以下のアプリ内形状に変換して、起動時にメモリ上へキャッシュする（読み取り関数は同期のまま、
書き込み関数はGraphへの通信を待つためPromiseを返す）。

### データの鮮度：手動の「更新」ボタン

`App.store.load()` は起動時に一度だけ呼ばれ、以降は自動で再取得しない。そのため、他の人が
別のセッションで追加・変更した内容は、リロードしない限り自分の画面には反映されない。

これを解消する手段として、当初は定期的な自動ポーリング（例: 30秒おきにバックグラウンドで
再取得）を検討したが、「入力中のフォームが裏で消える／表示が知らないうちに変わる」という
不安が大きく、自動で何かが起きる仕組みは避けることにした。代わりに、ヘッダーに「🔄 更新」
ボタン（`#app-refresh`）を置き、**押した時だけ**全データを読み直す方式にした（`app.js`）。

- クリックすると `App.store.load()` を呼び直し、成功したら `App.ui.refreshCurrentView()` で
  今表示中の画面だけを再描画する（他の画面や入力中のフォームには一切触れない）。
- `refreshCurrentView()` は `showView()` と違い、画面の切替・タブのハイライト・ページ先頭への
  スクロールを行わない（今見ている場所のまま、データだけを最新化するため）。
- 自動更新・タイマーの類は一切無い。ユーザーが押さない限り何も起こらない。

この手段を機能させるには、`App.views[name]`（`name`は`data-view`属性やタブのハイライトが
使うkebab-caseの画面名）の登録キーが正しく対応している必要がある。以前
`filter-inbound.js` が `App.views.filterInbound`（camelCase）というズレたキーで登録して
いたためタブ切替時の`onShow`が発火しない不具合があり、`App.views['filter-inbound']`に
修正した。

### 再読み込みしても直前の画面に戻る

以前は起動時に必ず在庫一覧を表示していたため、出庫画面などを開いたままブラウザを
リロードすると在庫一覧に戻されてしまい不便だった。`ui.js`の`showView(name)`は画面を
切り替えるたびに、その画面名を`localStorage`（キー`inventory-app:last-view`）に保存する
ようにした（`rememberView()`。書き込みに失敗しても致命的ではないので例外は握りつぶす）。
`app.js`の起動処理は、`App.ui.getRememberedView()`で記憶していた画面名を読み、
`App.ui.showView(lastView)`が成功すればそこへ、失敗（記録が無い・画面名が無効）すれば
在庫一覧を表示する。`showView()`は成功したかどうかを真偽値で返すようにした
（無効な画面名なら`false`）。

在庫の選択状態など画面内のモジュール変数（`targetIds`等）はリロードで消えるため、
出庫画面などに戻ってもその場では未選択の状態から始まる（選択のやり直しは必要）。

### 画面を離れる時の後片付け（`onHide`）

`App.views[name]`には`onShow`だけでなく`onHide`も登録できる。`ui.js`の`showView(name)`は
切り替え前の画面が変わる時（同じ画面への呼び出しでは呼ばない）、切り替え後に前の画面の
`onHide`があれば呼ぶ。用途は「入力途中でも、その画面を離れたら残さず消したいフォーム」で、
今のところ4画面（`inbound.js`/`filter-inbound.js`/`shipping.js`/`filter-shipping.js`）が
`App.views[name].onHide = resetForm`という同じ形で使っている。入庫・出庫はどちらも他の画面
（在庫一覧・商品管理など）を頻繁に行き来しながら使うため、入力途中のまま他画面に移動して
戻ってくると古い入力が残っていて紛らわしい、という声を受けて追加した。出庫・フィルター出庫の
`resetForm()`はフォームの入力欄だけを消し、対象商品の選択（`targetIds`、在庫一覧から
「選択した商品を出庫へ」で渡された分）はそのまま保持する（選び直しさせられると手間なため）。

`onShow`のタイミングでリセットしなかったのには理由がある。`onShow`は以下の2箇所でも
使われており、そこでリセットしてしまうと副作用が出る。

- **在庫一覧の「コピー」機能**（`inventory.js`が`App.inbound.startCopy(item)`で入力欄を
  埋めた直後に`App.ui.showView('inbound')`を呼ぶ）。`onShow`でリセットすると、コピーした
  内容が表示した瞬間に消えてしまう。`onHide`は「離れる時」にしか発火しないため、この
  流れ（他画面→入庫画面）には影響しない。
- **ヘッダーの「更新」ボタン**（`App.ui.refreshCurrentView()`は今表示中の画面の`onShow`を
  呼び直す）。入庫・出庫画面を開いたまま更新ボタンを押しても、入力中の内容が消えては困る。
  `refreshCurrentView()`は`onHide`を呼ばない（画面を離れるわけではないため）ので、
  この場合も入力は保持される。

### 入力途中の再描画でページ先頭にスクロールしないようにする

入庫履歴・フィルター入庫履歴の一覧編集は、`render()`が一覧全体（`<tbody>`）を毎回作り直す
実装になっている。「編集」ボタンを押すとその行の内容が入力欄に変わるが、これも同じ
`render()`で一覧ごと作り直しているため、クリックしたボタン要素がDOMから消えてフォーカスを
失い、ブラウザによってはページの先頭までスクロールが戻ってしまう不具合があった。
`inbound-history.js`/`filter-inbound-history.js`の`render()`で、再描画の前後で
`window.scrollY`を保存・復元するようにして解消した。

```js
// 商品マスタ（商品コードは種別内で一意）
product = {
  id, productCode, productName,
  category,              // 'normal' | 'filter'
  storageLocation,       // 通常品のみ。'第一工場' | '本社在庫' | ''（任意項目、フィルター品には無い）
  createdAt
}

// 在庫（通常品）：数量のバッチ単位（受注番号のような伝票番号は持たない）
item = {
  id, productId,
  quantity,               // 入庫数量（1以上）
  arrivalDate,            // "YYYY-MM-DD"、任意
  receivedBy,              // 入庫した人
  remarks,                // 備考、任意
  stockType: 'normal',
  status,                 // 'in_stock' | 'shipped'
  registeredAt
}

// 在庫（フィルター品）：個体単位（フィルター入庫は現状の運用を維持）
item = {
  id, productId,
  serialNo,               // 製造番号
  arrivalDate,             // "YYYY-MM-DD"、必須
  stockType: 'filter',
  status,                  // 'in_stock' | 'shipped'
  registeredAt
}

// 出庫（履歴の実体。通常品・フィルター品で共通の形）
shipment = {
  id, itemId,
  shippedBy, orderTo, endUser,
  /* 会計/販売システムへのCSV取込用の項目（通常品のみ、すべて任意入力）。
     出荷先コード・小番、出荷先名1/2、受注番号1〜3。 */
  destinationCode, destinationSubCode, destinationName1, destinationName2,
  orderNumber1, orderNumber2, orderNumber3,
  shippedAt,
  status,                  // 'shipped' | 'cancelled'
  cancelledAt
}
```

同じ `items` 配列に通常品・フィルター品を混在させ、`stockType` で扱う項目が異なる
（数量・入庫した人・備考 vs 製造番号）。`store.js` の `decorate()` は
item が持つ項目をそのまま商品情報に合成して返すため、画面側は自分が使う項目だけを参照すればよい。

画面に渡す行は `store.js` の `decorate()` が item に商品マスタの `productCode` / `productName` を合成して作る。
商品マスタを削除できるのは未使用のときだけなので通常は起きないが、参照先の商品が見つからない場合は
`productCode` に `(削除済み商品)` と表示する。

### 状態遷移

```
入庫 → item.status = 'in_stock'（在庫一覧に表示）
出庫 → item.status = 'shipped'  ＋ shipment を作成（status='shipped'）。行（ロット）単位で丸ごと出庫する（部分出庫は無し）
キャンセル → shipment.status = 'cancelled' ＋ item.status = 'in_stock' に戻す
削除（キャンセル済みのみ） → shipment をSharePointから削除して履歴一覧から消す
```

出庫履歴は基本的に削除しない。キャンセルしても行は残り、状態表示だけが変わる。ただし、
キャンセル済み（＝在庫は既に戻っている）の履歴だけは`deleteShipment()`で削除できる
（誤って確定させた記録を片付けるためのもので、在庫の増減には関わらない）。出庫済みのままの
履歴は削除できない（削除すると在庫の実数と履歴が食い違うため）。

### 商品マスタの削除

`deleteProduct()` は、在庫・履歴から参照されている商品でも削除できる
（誤って登録・使用してしまった商品を消せるようにするため、意図的に制約を設けていない）。
使用中の商品を削除すると、その商品を参照していた在庫・出庫履歴の行は `decorate()` により
`productCode` が `(削除済み商品)` として表示される（データが壊れるわけではなく、表示上の扱い）。
呼び出し側（`products.js` / `filter-products.js`）は `productUsage()` で使用状況を確認し、
使用中の場合は削除前にその旨を警告する確認ダイアログを出す。

### CSVからの一括登録

`ui.js` の `parseCsvFile(file)` が共通実装。UTF-8（BOM有無どちらも）と、Windows版Excelの
既定であるShift_JIS（CP932）の両方に対応するため、まずUTF-8として厳密デコードを試み
（`TextDecoder('utf-8', {fatal: true})`）、不正なバイト列で失敗したらShift_JISとして
読み直す簡易判定を使っている。CSVの引用符（`"..."`・`""`エスケープ）にも対応した簡易パーサーを
自前で実装しており、外部ライブラリは追加していない。

`products.js` / `filter-products.js` の `importRows()` が、パースした行を1行ずつ順番に
`addProduct()` へ渡して登録する（並行実行すると重複チェックが最新の登録状況を見られないため、
あえて直列にしている）。重複エラーかどうかは、`store.js` の `validateProduct()` が付与する
`errors._duplicate`（表示用フィールドではない、判定専用のフラグ）で判定する。

商品管理・出荷先マスタ・フィルター商品管理のいずれも、画面内のカードの並びは
「登録フォーム→登録済み一覧→CSVから一括登録」の順にしている（CSV一括登録は毎回使う
操作ではないため、通常の個別登録・一覧確認より下に置く）。

### 出庫履歴のCSV出力

`ui.js` の `downloadCsv(filename, rows)` が共通実装。`rows`（1行目はヘッダー）からCSV文字列を組み立て、
先頭にUTF-8のBOMを付けたBlobを`<a download>`経由でダウンロードさせる（BOM無しだとExcelでダブル
クリックで開いたときに文字化けするため）。`history.js`（出庫履歴）の`onExportCsv()`/
`onExportExternalCsv()`、`filter-history.js`（フィルター出庫履歴）の`onExportExternalCsv()`
（汎用のCSVダウンロードは無く外部システム用CSVのみ提供。理由は後述）が、その時点の絞り込み
条件・並び順のまま `listShipments()` / `listFilterShipments()` を呼び直してCSV化する
（画面に描画済みのDOMを読み取るのではなく、データ取得からやり直す方式）。

#### 出力対象の選択（チェックボックス・全選択・月で選択）

出庫履歴・フィルター出庫履歴のテーブルには、まとめ表示の1行（＝1回の出庫操作）ごとに
チェックボックスを付けている。選択の単位は「出庫操作」で、内訳（商品単位）は選べない
（`selectedGroups`。キーは`groupShipmentRows()`の`group.key`）。

- ヘッダーの全選択チェックボックスは、今表示中（絞り込み後）の出庫操作をまとめて選択/解除する。
- `<input type="month">`を変更すると一覧自体もその月に絞り込まれる（`currentFilter()`の`month`、
  `store.js`の`matchesShipmentRow()`が出庫日時の先頭7文字で判定。月次締めと同じ基準）。
- 「この月を選択」ボタン（`<input type="month">`とセット）を押すと、選んだ年月の出庫操作
  **だけ**を選択状態にする（今の選択は入れ替える。絞り込み条件は無視し、全期間のデータから
  月で選ぶ）。
- CSVダウンロード時、1件でも選択していればその分だけを出力し、何も選んでいなければ
  今まで通り絞り込み条件に合う全件を出力する（`selectedRowsOnly(rows)`）。
- 選択件数が1件以上あるときは、件数表示に「（N件の出庫操作を選択中）」を添える。
- `selectedRowsOnly(rows)`は選択単位が「出庫操作」のため、1回の出庫操作内に出庫済み・
  キャンセル済みが混在する行（まとめ表示の「一部キャンセル」）も、選択すればまとめて
  含まれてしまう。しかしキャンセル済みの記録は実際には出庫していないので、各CSV出力関数
  （`history.js`の`onExportCsv()`/`onExportExternalCsv()`、`filter-history.js`の
  `onExportExternalCsv()`）側で`selectedRowsOnly()`の直後に`row.status !== 'cancelled'`で
  絞り込み、CSVには一切出力しないようにしている（画面上の表示・選択状態そのものは変えない）。

出庫履歴・フィルター出庫履歴には、社内の会計/販売システムの出荷CSV取込機能にそのまま読み込ませる
形式の「外部システム用CSV」ボタンも別にある（`onExportExternalCsv()`）。列の順序（出荷日・
出荷先コード・出荷先小番・出荷先名1・出荷先名2・受注番号1〜3・商品コード・フリー在庫分数量）は
先方の取込画面の項目順に合わせている。日付は「YYYY/M/D」形式（0埋めしない）で、
`formatDateTime()`とは別の`formatExternalDate()`を使う（先方システムの実例CSVがこの形式
だったため）。

同じ出庫操作で同じ商品が複数バッチに分かれていると、そのまま出力すると先方システムの取込時に
本来1件のはずの出庫が複数の伝票に分かれてしまう問題があった。そのため、出力前に
`groupShipmentRows()`（同じ出庫操作でグループ化）→`groupRowsByProduct()`（同じ商品で
フリー在庫分数量を合算）の2段階でまとめてから1商品＝1行として出力するようにしている
（画面上のまとめ表示の内訳行と同じ集約ロジックを流用）。フィルター出庫履歴側は数量の概念が
無いため、フリー在庫分数量には常に`1`を入れる（`filter-history.js`の`onExportExternalCsv()`
はグループ化までは行わず単純に1行ずつ出力する。フィルター品はバッチ＝1個の serialNo 単位で
明確に区別され、まとめる意味が薄いため）。

### SharePoint列の内部名マッピング

`store.js` の `xxxToFields` / `xxxFromGraphItem` が、アプリ内の項目名とSharePointの列の内部名を変換する。

| リスト | アプリ内の項目 | 列の内部名 |
| --- | --- | --- |
| Products | productCode | **ProductsCode**（表示名は「ProductCode」だが内部名はズレている） |
| Products | productName / category / storageLocation / createdAt | ProductName / Category / StorageLocation / CreatedAt（すべて表示名と一致） |
| Items | productId / quantity / serialNo / orderNo / arrivalDate / receivedBy / remarks / stockType / status / registeredAt | ProductId / Quantity / SerialNo / OrderNo / ArrivalDate / ReceivedBy / Remarks / StockType / Status / RegisteredAt（すべて表示名と一致） |
| Shipments | itemId / shippedBy / orderTo / endUser / remarks / shippedAt / status / cancelledAt | ItemId / ShippedBy / OrderTo / EndUser / Remarks / ShippedAt / Status / CancelledAt（すべて表示名と一致） |
| Shipments | destinationCode / destinationSubCode / destinationName1 / destinationName2 / orderNumber1〜3 | DestinationCode / DestinationSubCode / DestinationName1 / DestinationName2 / OrderNumber1〜3（すべて表示名と一致） |
| Destinations | destinationCode / destinationSubCode / destinationName1 / destinationName2 / createdAt | DestinationCode / DestinationSubCode / DestinationName1 / DestinationName2 / CreatedAt（想定。列名は表示名と一致させる想定で作成しているが、Items/Shipmentsと同様に表示名でリスト自体の名前解決ができない場合は`graph-client.js`の`LIST_IDS`にGUIDを追加する） |
| MonthLocks | yearMonth / lockedAt / lockedBy | YearMonth（1行テキスト、"YYYY-MM"） / LockedAt（日付と時刻） / LockedBy（1行テキスト、任意）。Destinations同様、表示名で名前解決できなければ`LIST_IDS`にGUIDを追加する。月次締め機能（後述）用に追加したリストで、まだ作成していない環境でも起動できるよう`load()`は読み込み失敗を握りつぶす |

## store.js の公開関数

画面側は必ずこのモジュール経由でデータを読み書きする。書き込み系はSharePointへの通信を伴うため
すべて **Promise を返す**（`.then()` で結果を受け取る）。読み取り系は起動時に読み込んだメモリ上の
キャッシュを参照するため同期のまま。

| 関数 | 役割 | 同期/Promise |
| --- | --- | --- |
| `load()` | Products/Items/Shipments/DestinationsをすべてSharePointから読み込む | Promise |
| `listProducts(category)` | 商品マスタを商品コード順で返す。`category`（'normal'/'filter'）で絞り込み可 | 同期 |
| `getProduct(id)` / `getProductByCode(code, category)` | 商品マスタ1件を取得 | 同期 |
| `productUsage(id)` | 指定した商品の使用状況（在庫数・出庫済み数・合計）を返す。削除前の警告表示に使う | 同期 |
| `addProduct(data)` | 商品コード・製品名を検証（重複チェックを含む）して商品マスタを登録 | Promise |
| `updateProduct(id, data)` | 商品マスタを更新する | Promise |
| `deleteProduct(id)` | 商品マスタを削除する（使用中でも削除できる） | Promise |
| `findOrCreateProduct(code, name, category)` | 商品コードから商品を探し、無ければ自動登録する（入庫の自由入力用） | Promise |
| `listInStock(filter)` / `listFilterInStock(filter)` | 在庫中の通常品／フィルター品を返す | 同期 |
| `groupInStock(filter)` | 通常品を商品単位でまとめ、`count`（在庫数量の合計）を付けて返す | 同期 |
| `groupFilterInStock(filter)` | フィルター品を商品単位でまとめ、`count`（在庫件数）を付けて返す（1行＝1個のため数量は合算せず件数を数える） | 同期 |
| `getItem(id)` / `getItems(ids)` | 在庫の取得（商品マスタと合成した表示用オブジェクト） | 同期 |
| `listInboundHistory(filter, sortOrder)` | 通常品の入庫履歴を、在庫中・出庫済みを問わず全件返す。出庫で分かれた在庫の行は入庫1回＝1件にまとめ直す（`itemIds`・合計`quantity`・`shippedQuantity`・`allInStock`を持つ） | 同期 |
| `updateInboundRecord(itemIds, data)` | まとめ直した入庫記録を編集する。入荷日・入庫した人・備考は全行に書き、数量の増減は在庫中の行で吸収する（出庫済み数量未満は不可） | Promise |
| `deleteInboundRecord(itemIds)` | まとめ直した入庫記録の全行を削除する（出庫済みの行を含むなら削除しない） | Promise |
| `listFilterInboundHistory(filter, sortOrder)` | フィルター品の入庫履歴を、在庫中・出庫済みを問わず全件返す | 同期 |
| `updateItem(id, data)` | 入庫記録を編集する（通常品は数量・入荷日・入庫した人・備考、フィルター品は製造番号・入荷日・入庫した人・備考） | Promise |
| `deleteItem(id)` | 入庫記録を削除する（在庫中のものだけ削除可能。出庫済みは削除不可。ただし参照先の商品マスタが削除済みの場合は状態を問わず削除可能） | Promise |
| `allocateForShipment(productId, quantity)` | 古いバッチ順（`compareByArrivalDate`：入荷日、空欄なら登録日）に数量を確保する。バッチ分割が必要なら在庫を分けてSharePointに書き込む | Promise |
| `addItem(data)` | 通常品を入庫登録する（商品コード自由入力・数量・入庫した人を検証） | Promise |
| `addFilterItem(data)` | フィルター品を入庫登録する（商品選択・製造番号・入庫した人を検証。入荷日付は任意）。数量（任意、省略時1）を指定すると同じ内容の記録をその数だけまとめて登録する。`sequential`が真の場合は製造番号の末尾の数字を1件ごとに増やして連番登録する | Promise |
| `findFilterItemsBySerialNo(serialNo)` | 指定した製造番号と完全一致するフィルター品を、在庫中・出庫済み問わず全件から探して返す（フィルター入庫の登録前の重複チェック用） | 同期 |
| `findInStockFilterItemsBySerialNo(serialNo)` | 指定した製造番号と完全一致する、在庫中のフィルター品を探して返す（フィルター出庫の「バーコードで追加」用） | 同期 |
| `ship(itemIds, info)` | 選択した行を出庫する（出庫した人・受注先・エンドユーザーを検証）。ETag付きで在庫状態を更新し、他の担当者が先に出庫していた分は対象から除外する | Promise |
| `listShipments(filter, stockType, sortOrder)` / `listFilterShipments(filter, sortOrder)` | 履歴を商品情報と結合して返す。`sortOrder` は `'asc'`/`'desc'`（省略時は`'desc'`＝出庫日時が新しい順） | 同期 |
| `groupShipmentRows(rows)` | `listShipments`/`listFilterShipments` の結果を、同じ出庫操作（1回の送信）でまとめて出庫された商品ごとにグループ化する | 同期 |
| `cancelShipment(id)` | 出庫をキャンセルし、商品を在庫に戻す | Promise |
| `updateShipment(id, data)` | 出庫履歴の内容（出庫した人・出庫日・出荷先・受注番号・備考。SHIPMENT_FIELDS）を編集する。何を出庫したか自体（商品・数量）は対象外。状態を問わず編集できる | Promise |
| `deleteShipment(id)` | キャンセル済みの出庫履歴を削除する（出庫済みのままは削除不可） | Promise |
| `listDestinations()` | 出荷先マスタを出荷先コード・小番順で返す | 同期 |
| `findDestination(code, subCode)` | 出荷先コード・小番の完全一致で出荷先を探す（出庫フォームの自動入力用）。無ければ`null` | 同期 |
| `findDestinationsByCode(code)` | 出荷先コードだけの一致を、小番の昇順ですべて返す（出庫フォームでコードのみ入力した時点の自動入力用） | 同期 |
| `addDestination(data)` / `updateDestination(id, data)` / `deleteDestination(id)` | 出荷先マスタの登録・更新・削除（コード・小番の組み合わせが重複できない） | Promise |
| `listMonthLocks()` | 締め済みの月（"YYYY-MM"）を新しい順で返す | 同期 |
| `isMonthLocked(dateIso)` | 渡した日時（ISO文字列）が締め済みの月に含まれるかを返す。`updateItem`/`deleteItem`/`updateShipment`/`deleteShipment`/`cancelShipment`の内部ガードにも使う | 同期 |
| `lockMonth(yearMonth, lockedBy)` / `unlockMonth(id)` | 月次締めの登録・解除 | Promise |

バリデーションは `store.js` に集約している（画面側では二重に持たない）。
`PRODUCT_FIELDS` / `SHIPMENT_FIELDS` に必須項目とラベルを定義し、エラーメッセージにも使う
（通常品の入庫・フィルター品の入庫はそれぞれ項目が異なるため、`addItem` / `addFilterItem` 内で個別に検証する）。

## 画面

| 画面 | 主な操作 |
| --- | --- |
| 在庫一覧 | 検索、商品まとめ/明細の切替、行の選択、コピー（明細のみ）、選択した商品を出庫へ（起動時は商品まとめを表示） |
| 入庫 | 商品コード・製品名の選択/自由入力、数量・入庫した人・入荷日・備考の入力、コピー登録 |
| 入庫履歴 | 入庫した通常品の一覧（入庫1回＝1行。出庫の状態は表示しない）、数量・入荷日・入庫した人・備考の編集、在庫中の記録の削除（チェックボックスでの複数選択・一括削除も可） |
| 出庫 | 対象商品の確認・除外、出庫情報の入力、出庫 |
| 出庫履歴 | 状態・キーワードでの絞り込み、内容の編集、キャンセル、複数商品をまとめて出庫した場合のグループ表示（開閉）。一覧に入荷日の列は無く、数量の右に出庫日を表示する（フィルター出庫履歴も同様に製造番号の右。CSV出力の項目は変えていない） |
| 商品管理 | 商品マスタ（商品コード・製品名）の登録・編集・削除（チェックボックスでの複数選択・一括削除も可）、使用状況の確認 |
| 出荷先マスタ | 出荷先（出荷先コード・小番・出荷先名1/2）の登録・編集・削除（チェックボックスでの複数選択・一括削除も可）、CSVからの一括登録 |
| フィルター在庫一覧 | 検索、商品まとめ/明細の切替、行の選択、選択した商品をフィルター出庫へ（起動時は商品まとめを表示） |
| フィルター入庫 | フィルター商品の選択、製造番号・入庫した人（固定プルダウン）・入荷日付の入力、バーコード読み取り、数量指定での複数個まとめ登録（複製／連番の選択可） |
| フィルター入庫履歴 | 入庫したフィルター品の一覧（在庫中・出庫済みを問わず表示するが、状態の列・絞り込みは無い）、製造番号・入荷日・入庫した人・備考の編集、在庫中の記録の削除（チェックボックスでの複数選択・一括削除も可） |
| フィルター出庫 | 「バーコードで追加」欄（製造番号の完全一致で1件だけ即座に追加、バーコード読み取り対応）、フィルター在庫一覧からの選択、出庫フォームを1画面に統合 |
| フィルター出庫履歴 | フィルター品の出庫実績の一覧・内容の編集・キャンセル、複数商品をまとめて出庫した場合のグループ表示（開閉） |
| フィルター商品管理 | フィルター品の商品マスタの登録・編集・削除（チェックボックスでの複数選択・一括削除も可） |
| 月次締め | 対象月（年月）を選んで入庫・出庫記録（通常品・フィルター品とも）を編集・削除・キャンセル不可にする。締め済みの月の一覧・解除もここで行う |
| ヘルプ | システムの使い方の説明（基本の流れ・各画面の説明・よく使う操作・困った時の対処）。静的なテキストのみ、専用のJSモジュール無し |

### メインメニュー：通常/フィルターの2段タブとラベルの省略

画面が12個まで増えて1段の横並びタブでは長くなり見づらかったため、`#main-tabs`（`index.html`）を
「通常」「フィルター」のグループラベル付きで2段に分けている（`.tabs-nav` > `.tabs-group`
（ラベル＋`.tabs`）が2つ）。`ui.js`の`showView()`/`init()`は`#main-tabs .tab`という
descendantセレクタで参照しているだけなので、このネスト構造にJS側の変更は不要。

フィルター側の各タブのボタン文字は、行の先頭に「フィルター」のラベルバッジが既にあるため
重複を避けて「在庫一覧」「入庫」のように通常側と同じ短い表記にしている（スマホ幅で
フィルター側の行だけ通常側より長く、読みにくかったため）。区別が必要な場面のために
`aria-label`には元の「フィルター在庫一覧」等のフルネームを付けている。画面を開いた後の
見出し（`<h2 class="view__title">`）は短縮せず「フィルター入庫」のようにフルネームのまま。

### 出庫ボタンの制御

`shipping.js`（フィルター出庫は `filter-shipping.js`）の `updateSubmitState()` が入力のたびに走り、

- 必須項目（`App.store.SHIPMENT_FIELDS`＝備考以外の全項目。通常品・フィルター品共通）が空、
  または対象商品が0個 → ボタンを `disabled`
- 未入力があるときは「未入力：出庫した人、出庫日」のように項目名を表示
- 入力欄から離れた時点で、その項目が空ならエラーを表示

`shippedDate`（`<input type="date">` の生の値）は必須項目チェック用に `values()` がそのまま
返す一方、実際にSharePointへ送る出庫日時 `shippedAt` は同じ `values()` 内で
`App.ui.combineDateWithNow()` により変換した値を使う。キー名がフォームの `name` 属性
（`shippedDate`）と一致しているため、`showFieldErrors()` や `focusout` でのエラー表示が
そのまま機能する。

### 出庫画面：会計/販売システム連携用の項目

社内で使っている会計/販売システム（別製品）のCSV取込機能に出庫実績を取り込めるようにするため、
出庫・フィルター出庫の両画面に出荷先コード・小番、出荷先名1/2、受注番号1〜3を追加した。
自由記述の項目のため、当初は候補一覧からの入力補完や出荷先コード⇔名前の自動連携が無かったが、
後に「出荷先マスタ」（[destinations.js](../src/js/destinations.js)）を追加し、登録済みの
出荷先コード・小番を入力すると出荷先名1/2が自動入力されるようになった（詳細は後述の
「出庫画面：出荷先マスタからの自動入力」を参照）。受注番号1〜3・出荷先コード・小番は、
`shipping.js`（フィルター出庫は`filter-shipping.js`）で「-」区切りの複数枠（`.split-field`）
として入力する見た目にしている。

出庫日（`shippedAt`）の入力欄も追加した（通常品・フィルター品どちらも）。`<input type="date">`で
日付だけ選ばせ、`App.ui.combineDateWithNow()`でその日付＋今の時刻を組み合わせてISO日時にする
（時刻までは入力させない）。

これらの項目は備考を除いてすべて必須にしている（`SHIPMENT_FIELDS`参照）。

受注番号1〜3は、社内の会計/販売システムへのCSV取込時に全角文字や記号が混ざると
取込エラーになるため、半角英数字（`/^[A-Za-z0-9]*$/`）のみを許可している
（`store.js`の`isHalfWidthAlphanumeric()`/`validateOrderNumberFormat()`）。
検証は`ship()`・`updateShipment()`の両方（新規出庫・編集の両方）で行い、`shipping.js`/
`filter-shipping.js`のフォームでは入力欄から離れた時点でもその場でエラーを出す
（`ui.js`の共通編集ダイアログ`editShipment()`は送信時のチェックのみ）。他の項目
（出荷先コード・小番など）には同様の文字種チェックは設けていない。

出荷先コード・名・受注番号を導入したのに伴い、通常品の出庫では「受注先」「エンドユーザー」の
入力欄を廃止した（出荷先コード・名で代替できるようになったため）。フィルター出庫にも同じ項目
（出荷先コード・小番、出荷先名1/2、受注番号1〜3）を追加し、受注先・エンドユーザーの入力欄を
同様に廃止した。これにより`SHIPMENT_FIELDS`（出庫の必須項目リスト）は「出庫した人」だけの
共通1つに統合できた（以前は通常品用とフィルター品用を分けていたが、要件が揃ったため）。

出庫履歴・フィルター出庫履歴の一覧も、受注先・エンドユーザーの2列を「出荷先名1」「出荷先名2」に
差し替えている。データとしての`orderTo`/`endUser`自体は`shipment`の形状に残しており、過去の
記録は引き続き参照できる（新規の出庫では単に空になる）。汎用の「CSVダウンロード」
（`onExportCsv()`）も、当初は受注先・エンドユーザーの列をそのまま残していたが（新しい出庫では
常に空欄になってしまっていた）、後に出荷先コード・小番・出荷先名1/2・受注番号1〜3の列に
差し替えた。

出庫履歴の「CSVダウンロード」は「出庫した人」より後ろの列を出荷先コード・小番・出荷先名1/2・
受注番号1〜3・備考・出庫日時・状態にしている。フィルター出庫履歴には汎用の「CSVダウンロード」は
無く、「外部システム用CSV」だけを提供している（両方あると紛らわしいため一本化した。
外部システム用CSVの方は列構成が出庫履歴と完全に同一で、追加の対応が不要なため残した）。

出庫履歴・フィルター出庫履歴の一覧（画面表示、CSVとは別）には「受注番号」列を商品コードの
すぐ後ろに置いている。受注番号1〜3を`formatOrderNumber()`（`history.js`/`filter-history.js`に
それぞれ実装、内容は同じ）で「1-2-3」の形にまとめて1列に表示し、すべて未入力なら「—」にする。
まとめ表示の見出し行でも表示できるよう、`store.js`の`groupShipmentRows()`がorderNumber1〜3も
先頭行から引き継ぐようにしている。同様に、出庫履歴側の内訳行（商品ごとにバッチをまとめる
`groupRowsByProduct()`、`history.js`内のローカル関数）にもorderNumber1〜3を持たせている。

フィルター出庫履歴にも、出庫履歴と同じ「外部システム用CSV」ボタンを追加した
（`filter-history.js`の`onExportExternalCsv()`）。列構成は出庫履歴の外部システム用CSVと
完全に同じ（出荷日・出荷先コード・出荷先小番・出荷先名1・出荷先名2・受注番号1〜3・商品コード・
フリー在庫分数量）。フィルター品には数量の概念が無く1行＝1個のため、フリー在庫分数量には
常に`1`を入れている。

### 出庫画面：出荷先マスタからの自動入力

出荷先コード・小番を毎回自由入力するのは手間で入力ミスも起きやすいため、あらかじめ出荷先を
登録しておき、出庫フォームで入力すると出荷先名1/2を自動入力できるようにした。

- **出荷先マスタ画面**（`destinations.js`、`#view-destinations`）: `products.js`（商品管理）と
  ほぼ同じ構成で、出荷先コード（必須）・出荷先小番/出荷先名1/出荷先名2（任意）の登録・編集・
  削除フォームと、CSVからの一括登録（`App.ui.parseCsvFile()`を使用、列順は「出荷先コード・
  出荷先小番・出荷先名1・出荷先名2」）を持つ。出荷先コード・小番の組み合わせが一意になるよう
  `store.js`の`validateDestination()`で重複チェックする（コードが同じでも小番が違えば別の
  出荷先として登録できる）。
- **store.js**: `destinations`をメモリキャッシュとして持ち、`listDestinations()`（一覧）・
  `findDestination(code, subCode)`（コード・小番の完全一致検索）・
  `findDestinationsByCode(code)`（コードだけの一致を小番の昇順ですべて返す）・
  `findDestinationsByName(name1)`（出荷先名1だけの一致をコード・小番の昇順ですべて返す）・
  `addDestination`/`updateDestination`/`deleteDestination`（Promise、SharePointのDestinations
  リストを操作）を提供する。出荷先を削除しても、過去の出庫履歴（Shipmentsに保存済みの
  destinationName1/2等）には影響しない（履歴側は登録時点の入力値をそのまま保持しているため）。
- **出庫・フィルター出庫フォーム**: 出荷先コード欄・出荷先名1欄それぞれに`<datalist>`
  （`refreshDestinations()`が出荷先マスタの登録・更新・削除や画面表示のたびに作り直す。
  名前側は同じ出荷先名1が複数の出荷先で重複しうるため候補を去重する）を付けて候補を出す。
  自動入力は次の3つの入り口がある：
  1. 出荷先コードを入力/変更すると`syncDestinationFromCode()`が走り、`findDestinationsByCode()`
     でそのコードに一致する出荷先を探す。1件でもあれば出荷先小番・出荷先名1/2をまとめて
     自動入力する（同じコードに複数の小番がある場合は、一番小さい小番のものを仮に採用する）。
  2. 出荷先小番を入力/変更すると`syncDestinationFromSubCode()`が走り、`findDestination()`で
     コード・小番の完全一致を探し、見つかれば出荷先名1/2を上書きする（1.の仮採用が違っていた
     場合、小番を直せば正しい方に合わせ直せる）。
  3. 出荷先名1を先に入力/変更した場合は`syncDestinationFromName()`が走り、
     `findDestinationsByName()`でその名前に一致する出荷先を探す。1件でもあれば出荷先コード・
     小番・出荷先名2をまとめて自動入力する（同じ名前で複数の出荷先がある場合の仮採用・
     再選択の考え方は1.と同じ）。
  - いずれも**対象の欄に既に値が入っていても上書きする** —
    「入庫画面：商品コード・製品名の自由入力」で修正した`syncProductCode()`と同じ考え方で、
    登録済みの別の出荷先を選び直した場合は追従すべきため。一致しない場合（未登録の値）
    は何もせず、自由入力のまま出庫できる。
  - JSから直接`.value`を書き換えるだけだとフォームの`input`イベントリスナー（エラー表示の
    クリア・出庫ボタンの活性状態の更新）が反応せず、「値は自動入力されているのに未入力エラーが
    残ったまま」になる不具合があったため、自動入力した各欄に対して`input`イベントを手動で
    発火させている（`fireInput()`）。
  - 出荷先名2は出荷先マスタ側でも必須にしていない（出荷先名2が無い出荷先が実際にあるため）
    のに合わせて、`SHIPMENT_FIELDS`からも外し任意項目にした。
  - 出荷先名1を**空にした**場合（3.の入り口）は、`syncDestinationFromName()`が出荷先コード・
    小番・出荷先名2も一緒に空にする。誤った出荷先を選んでしまい出荷先名1を消して選び直そうと
    した時、古いコード・小番・名2が残ったままだと「名前は空欄なのにコードは古いまま」という
    食い違った状態になり、そのまま出庫してしまう事故につながるため。出荷先コード側（1.の入り口）
    を空にした場合は特に連動して消さない（コードだけ一時的に空にして、後で入力し直す使い方も
    あるため）。フィルター出庫（`filter-shipping.js`）にも同じ実装がある。

### 出庫した人・入庫した人：固定メンバーからの選択

出庫・入庫の担当者は決まった社員（現状11名）に限られるため、「出庫した人」「入庫した人」
欄は自由入力や入力履歴からの候補ではなく、`products.js`の保管場所欄（「第一工場」
「本社在庫」）と同じ考え方で、選択肢を固定した`<select>`にしている。担当者が増減したら、
下記7箇所の選択肢一覧をコード側で直接編集する（頻繁には変わらない想定のため、出荷先マスタの
ような専用のSharePointリスト・管理画面は用意していない）。

対象は7箇所（同じ11名の選択肢一覧を、静的HTMLの`<select>`5箇所とJSで動的に組み立てる
2箇所とにそれぞれ重複して持たせている）:
- 出庫フォーム（`index.html`の`#shipping-person`、`name="shippedBy"`）
- フィルター出庫フォーム（`#filter-shipping-person`、`name="shippedBy"`）
- 出庫履歴・フィルター出庫履歴共通の編集ダイアログ（`#shipment-edit-shipped-by`、
  `name="shippedBy"`）
- 入庫フォーム（`#inbound-received-by`、`name="receivedBy"`）
- フィルター入庫フォーム（`#filter-inbound-received-by`、`name="receivedBy"`）
- 入庫履歴の一覧インライン編集（`inbound-history.js`の`buildReceivedByField(value)`が、
  行を作り直すたびに選択肢を組み立てる。一覧行はJSで動的に作られるため、フォーム系の
  箇所のように静的HTMLに書けない）
- フィルター入庫履歴の一覧インライン編集（`filter-inbound-history.js`の
  同名の`buildReceivedByField(value)`。実装は`inbound-history.js`と同じだが、
  別モジュールのため`STAFF_NAMES`ごと重複させている）

`<select>`も元の`name`属性（`shippedBy`/`receivedBy`）のままなので、`FormData`で読み取る
`shipping.js`/`filter-shipping.js`/`inbound.js`/`filter-inbound.js`の`values()`や
`ui.js`の`editShipment()`、`inbound-history.js`/`filter-inbound-history.js`の
`saveEdit()`側のコードは、これが`<input>`だった頃から変更していない（`select.value`も
`input.value`と同じように読み書きできるため）。過去の履歴（この変更より前に自由入力
されていた分、またはフィルター品でまだ入庫した人を記録していなかった頃の分）に、今の
固定リストに無い名前や空欄が残っていても表示上は問題ない（履歴側は保存済みの文字列を
そのまま表示するだけで、選択肢と突き合わせる処理はない）。編集時にその履歴を開いた場合、
今の選択肢に無い名前は選択済み状態にならず、選び直しが必要になる。

**フィルター品も入庫した人を記録するようにした経緯**：当初はフィルター品のItemには
`quantity`/`orderNo`/`receivedBy`を持たせない設計だった（`itemFromGraphItem`/
`itemToFields`が`stockType !== 'filter'`の時だけこれらを読み書きしていた）。「フィルター
入庫にも入庫した人を追加してほしい」という要望を受け、`receivedBy`だけをこの条件分岐から
外し、通常品・フィルター品共通で読み書きするように変更した（`quantity`/`orderNo`は
引き続きフィルター品では扱わない。フィルター品は数量ではなく製造番号1件＝在庫1件で
管理するため、この2つは今後もフィルター品には不要）。`addFilterItem(data)`・
`updateItem(id, data)`のフィルター品分岐の両方に、通常品と同じ「入庫した人を入力して
ください。」の必須バリデーションを追加している。

### 出庫履歴・フィルター出庫履歴：複数商品のまとめ表示

出庫画面（フィルター出庫も同様）は複数の異なる商品を一度に出庫できるが、`ship()` は対象の
在庫1行につき出庫履歴（Shipment）を1件ずつ作るため、そのままでは1回の出庫操作が履歴一覧上で
商品の数だけバラバラの行に分かれてしまい見づらかった。これを解消するため、`store.js` に
`groupShipmentRows(rows)` を追加し、`listShipments()`/`listFilterShipments()` が返す行を
「同じ出庫操作でまとめて出庫された商品」ごとにグループ化できるようにした。

グループ化のキーは `shippedAt`（出庫日時）と `shippedBy`（出庫した人）の組み合わせ。`ship()` は
1回の呼び出し内で作るすべての出庫記録に同じ `shippedAt` を使う（呼び出しの最初に1度だけ
`new Date().toISOString()` するか、指定された `shippedAt` をそのまま使い回す）ため、この2つが
完全一致する行は同じ出庫操作によるものとみなせる。新しいSharePoint列（バッチIDなど）を
追加する必要はない。

`history.js`/`filter-history.js` の `render()` はこのグループを使い、
- 商品が1つだけの出庫操作は、従来通りそのまま1行で表示する（見た目は変更なし）。
- 商品が複数ある出庫操作は、まとめ表示の見出し行（「▶ 3件の商品をまとめて出庫」。件数は
  レコード数ではなく商品の種類数）にする。クリックすると開閉し（`expandedGroups` に開閉状態を
  保持）、展開すると商品ごとの内訳行がインデントして表示される。
- 同じ商品が複数のバッチ（在庫の行）に分かれて出庫されていると、出庫記録（Shipment）もバッチの
  数だけ別々に作られる（`ship()` はItem＝バッチ1件につき1件のShipmentを作るため）。内訳行では
  これを`history.js`の`groupRowsByProduct()`で商品（`productId`）単位にまとめ直し、数量を
  合算した1行として表示する（バッチが1つだけの商品は従来通りそのまま1件）。1件だけの場合は
  従来通り個別の編集/キャンセル/削除ボタン、複数バッチにまたがる場合は編集ボタン
  （`onEditGroup()`。同じ出庫操作・同じ商品ならバッチ間で出庫した人・出荷先・受注番号・備考は
  元々共通のはずなので、1件目の内容をダイアログの初期値にし、保存した内容を対象の全バッチに
  同じ値でまとめて反映する。内部では`runBulk()`で`updateShipment()`を対象の数だけ順に呼ぶ）と、
  その商品の全バッチをまとめて対象にする「まとめてキャンセル」「まとめて削除」ボタン
  （`onBulkCancel`/`onBulkDelete`を再利用。出庫済み・キャンセル済みが混在していれば両方の
  ボタンが出る）になる。入荷日はバッチによって異なることがあるため、全バッチで一致する場合
  だけ表示し、異なれば「—」にする。
- `cancelShipment`/`deleteShipment`は元々1件の出庫記録単位で動くため、まとめ表示・商品単位の
  まとめはあくまで見た目の集約であり、データの単位はこれまで通り1バッチ＝1レコードのまま。
- まとめ表示の見出し行には、グループ内の出庫済み行をまとめてキャンセルする「まとめてキャンセル」、
  キャンセル済み行をまとめて削除する「まとめて削除」ボタンも付けている（`onBulkCancel`/
  `onBulkDelete`。内部では対象を`cancelShipment`/`deleteShipment`に順番に渡しているだけで、
  一括専用のStore関数は無い）。出庫済み・キャンセル済みが混在するグループでは両方のボタンが
  出て、それぞれ該当する行だけを対象にする。1件でも失敗した場合はエラーをトーストで表示しつつ、
  成功した分は反映する（部分成功を許容する）。
- グループ内の状態がすべて出庫済み/すべてキャンセルなら通常のバッジ、一部だけキャンセル済み
  （まとめて出庫した後に一部だけ個別キャンセルした場合）なら「一部キャンセル」バッジ
  （`badge--warning`）を出す。

CSV出力（`onExportCsv()`/`onExportExternalCsv()`）はこのグループ化と無関係に、従来通り
`listShipments()`/`listFilterShipments()` のフラットな行を直接使う（会計/販売システム側は
商品ごとに1行必要なため、まとめ表示はあくまで画面表示だけの見た目調整）。

### 出庫履歴・フィルター出庫履歴：内容の編集

出庫した後に、出庫した人・出庫日・出荷先コード/小番・出荷先名1/2・受注番号1〜3・備考の
入力間違いに気づいても、キャンセルして出庫し直さなくてもその場で直せるようにするための機能。
何を出庫したか（商品・数量）自体は在庫の実数と結び付いているため編集対象外（間違えた場合は
キャンセルして出庫し直す）。状態（出庫済み/キャンセル済み）を問わず編集できる。

- `store.js` の `updateShipment(id, data)` が実体。`SHIPMENT_FIELDS`（備考以外すべて必須）で
  検証し、SharePointの Shipments リストを更新する。
- ダイアログのUIと入力・検証は `ui.js` の `editShipment(row)` に共通化した（出庫履歴・
  フィルター出庫履歴のどちらも編集項目は同じ`SHIPMENT_FIELDS`のため）。`index.html`の
  `#shipment-edit-dialog`（`<dialog>`要素、`.dialog--wide`）を開き、保存されたら入力値を、
  キャンセルされたら`null`をresolveするPromiseを返す。実際の保存は呼び出し側
  （`history.js`/`filter-history.js`の`onEdit(row)`）が`App.store.updateShipment()`で行う。
- 出庫日の扱いは出庫フォームと同じで、`<input type="date">`の値を`App.ui.combineDateWithNow()`
  で今の時刻と組み合わせてから保存する（時刻までは編集させない）。
- まとめ表示（グループ化）の中では、単独行・展開後の内訳行それぞれの操作セルに「編集」
  ボタンがある。まとめ行自体（複数商品の集約）には編集ボタンは無く、商品単位でのみ編集できる。

### 入庫履歴・フィルター入庫履歴：削除

`deleteShipment()`（出庫履歴の削除。キャンセル済みのものだけ削除可能）と同じ考え方で、
`store.js`の`deleteItem(id)`は在庫中（`status: 'in_stock'`）の入庫記録だけを削除できる。
出庫済みの入庫記録を削除できてしまうと、対応する出庫履歴（Shipment）が参照する`itemId`が
存在しなくなり、その出庫をキャンセルした時に在庫を復元する先が無くなってしまう
（`cancelShipment()`は対象のItemが見つからなければ在庫の復元処理を静かにスキップするだけで、
エラーにはならないため、気づかないまま在庫の実数が合わなくなる恐れがある）。そのため
出庫済みの記録は削除できないようにしている。`inbound-history.js`/`filter-inbound-history.js`
は、行の状態が「在庫中」の時だけ「削除」ボタンを表示する（「出庫済み」の行は「編集」のみ）。

ただし、参照している商品マスタ自体が既に削除されている記録（一覧で商品コードが
「(削除済み商品)」と表示される行、`decorate()`が付与する`productDeleted`フラグが真の行）は、
状態を問わず削除できる。商品が無くなっている以上、その入庫記録を残しても復元できる在庫
としての意味を持たず（上記の「在庫復元」の心配も存在しない）、単なる履歴のゴミとして
片付けられないと使い勝手が悪いため。`store.js`の`deleteItem(id)`は、対象Itemの
`productId`で商品マスタを引けた場合（`productExists`）にだけ`in_stock`限定の制約をかけ、
商品が見つからない場合はその制約を素通りする。`inbound-history.js`/
`filter-inbound-history.js`側も、削除ボタンの表示条件を
`row.status === 'in_stock' || row.productDeleted`とし、商品削除済みの行なら
「出庫済み」であっても削除ボタンを表示する。

### 入庫履歴：出庫で分かれた在庫を1件にまとめて表示する（2026年12月）

数量の一部だけを出庫すると`allocateForShipment()`が在庫の行を分割するため、以前の入庫履歴には
1回の入庫（例：11/27に15台）が「在庫中10台」「出庫済み5台」の2行に分かれて表示されていた。
現場から「入庫履歴に出庫の情報は要らない。入庫した15台の1行だけを見たい」という要望があり、
次のように変えた。

- `store.js`の`groupInboundRecords()`が、商品ID＋登録日時（`registeredAt`）が同じ通常品の行を
  1件の入庫記録にまとめる。分割で作った行は元の行の`registeredAt`をそのまま引き継ぐため、
  これで分割前の1件に戻せる（データ自体は分割したまま。表示用にまとめ直すだけ）。
  項目の値・`id`は元の行（アイテムIDが最小の行）のものを使い、数量は全行の合計。
- 入庫履歴・フィルター入庫履歴から「状態」の列と状態での絞り込みを外した。
  フィルター品は1台＝1行で分割が起きないため、列と絞り込みを外しただけ。
- 編集は`updateInboundRecord()`、削除は`deleteInboundRecord()`で、まとめた全行に対して行う。
  削除できるのは1個も出庫していない記録だけ（`allInStock`。商品削除済みなら従来どおり可）。
  一括削除の選択（`selectedIds`）は、記録の`id`→その記録の`itemIds`の対応で持つ。

### 選択して一括削除：入庫履歴・フィルター入庫履歴・商品管理・フィルター商品管理・出荷先マスタ

出庫履歴のまとめ表示（グループ単位の一括キャンセル/削除、`history.js`の`onBulkCancel`/
`onBulkDelete`）とは別に、行ごとにチェックボックスを付けて自由に複数選択し、まとめて
削除できるようにした画面が5つある。各画面のJSモジュール（`inbound-history.js` /
`filter-inbound-history.js` / `products.js` / `filter-products.js` / `destinations.js`）
はどれも同じ形の実装をしている（多少の重複はあるが、`summarizeCodes()`など既存の
軽量なヘルパーの重複と同じ方針で許容している）。

- 表のヘッダーに「すべて選択」チェックボックス（`.col-check`列、先頭列）、`.head-actions`
  内に「選択した◯件を削除」ボタン（`.btn--danger`、選択0件の間は`disabled`）を置く。
- 選択状態はモジュール内の`selectedIds`（idをキーにした真偽値マップ）で持ち、検索・
  絞り込みで再描画されても選択が消えないようにする（出庫履歴の`selectedGroups`と同じ方針）。
  行を削除した後や、モーダルでキャンセルされた場合以外は`render()`のたびに
  `syncSelectionUi()`でヘッダーのチェック状態（未選択/一部選択=indeterminate/全選択）と
  ボタンの有効・無効・件数表示を選択状況に合わせ直す。
- 削除は`runBulk(ids, action)`（`history.js`の同名ヘルパーと同じ実装。1件ずつ順番に
  Store操作を呼び、成功件数と最初のエラーメッセージだけを拾う）で行う。一部だけ失敗しても
  （後述）成功した分は反映しつつ、最初のエラーだけトーストで伝える。
- **入庫履歴・フィルター入庫履歴**: 個別の「削除」ボタンと全く同じ条件
  （`row.status === 'in_stock' || row.productDeleted`）の行だけチェックボックスを出す。
  条件を満たさない行（出庫済みで商品が存在する行）はチェックボックス自体を出さない
  （選択できてしまうと一括削除時にその分だけ失敗として返ってきて紛らわしいため、
  個別削除ボタンの可否と一致させている）。「すべて選択」もこの条件を満たす行だけを対象にする。
- **商品管理・フィルター商品管理**: 削除に状態的な制約が無いため、全行にチェックボックスを
  出す。ただし使用中の商品が含まれる場合は、個別削除の確認ダイアログと同様に、選択した
  商品全体の使用状況（使用中の件数、在庫・出庫済みの合計数）を集計してから確認メッセージに
  含める（1件ずつ別々の確認は出さず、まとめて1つの確認ダイアログで済ませる）。
- **出荷先マスタ**: 出荷先には使用状況の概念が無いため、単純に選択件数だけを確認して削除する。

### 入庫画面：商品コード・製品名の自由入力

`inbound.js` の `refreshProducts()` が商品マスタの登録・更新・削除に追従して `<datalist>` の候補を作り直す。
商品コード欄の `change` イベントで `syncProductName()` が動く。登録済みの商品コードと一致すれば
その製品名で自動補完し、一致しなければ「商品コードと製品名は同じ運用にしている」という実際の
使い方に合わせて、商品コードをそのまま製品名にコピーする（上書き修正可）。逆に製品名欄を先に
入力した場合は `syncProductCode()` が動き、商品コード欄が空のときだけ製品名をコピーする
（既に商品コードが入っている場合は上書きしない）。一致する商品コードが無い状態で送信すると、
`store.js` の `addItem()` が `findOrCreateProduct()` で新しい商品を自動登録する。

### フィルター入庫：商品プルダウン

`filter-inbound.js` の `refreshProducts()` が `App.store.listProducts('filter')` を選択肢にする
（フィルター商品管理の登録・更新・削除に追従）。製造番号欄にはバーコード読み取りボタンがあり、
`inbound.js` と同じ `App.scanner.open()` を使う。

### フィルター入庫：同じ製造番号をまとめて登録／連番で登録

同じ製造番号のフィルター品が複数個まとめて入荷することがあるため、フォームに「数量」欄
（任意入力、省略時は1）を追加した。`store.js` の `addFilterItem(data)` は指定された数だけ
同じ内容（商品・製造番号・入荷日・備考）の入庫記録を1件ずつ順番に作る（`toRegistrationCount()`
が入力を件数として解釈する）。1件ごとに独立した在庫の行として登録されるので、あとから
個別に出庫・キャンセル・削除できる（まとめて登録しても、データ上はバラバラの行のまま）。

一方で、製造番号の末尾が数字の連番になっている場合（例：`62---100007`）は、同じ番号を
複製するのではなく1件ごとに番号を増やして登録したいことがある。そのため数量欄の下に
「製造番号の末尾を連番にして登録する」チェックボックスを追加した（既定はオフ＝従来通りの
複製登録）。チェックを入れて数量に`15`を指定すると、`62---100007`〜`62---100021`の15件が
登録される。`store.js`の`nextSerialNo(base, offset)`が製造番号末尾の数字部分を
`offset`だけ増やす（0埋めの桁数は維持しつつ、繰り上がりで桁が増える場合はそのまま桁を増やす）。
連番チェックを入れたのに製造番号の末尾が数字でない場合は、登録前にエラーで弾く
（`errors.sequential`）。複製登録と連番登録はどちらも同じ`addFilterItem()`の中で
`sequential`フラグの有無だけで分岐しており、既存の複製登録の挙動（連番チェックを入れない
場合）には影響しない。

### フィルター入庫：製造番号の重複警告

末尾が連番の製造番号（例：`62---100007`）は、前回どこまで登録したか忘れて同じ番号から
また登録してしまう間違いが起きやすい、というフィードバックを受けて、登録前に重複
チェックを追加した。`store.js`の`findFilterItemsBySerialNo(serialNo)`が、在庫中・出庫済み
を問わず全フィルター品から完全一致する製造番号を探して返す。`filter-inbound.js`の
`onSubmit()`は、フォームの送信時にまずこのチェックを行い：

- 一致が無ければそのまま`submitRegistration(data)`（実際の登録処理。従来の
  `onSubmit()`の中身をそのまま切り出したもの）を呼ぶ。
- 一致があれば、既存の1件目の商品コード・製品名・状態（在庫中/出庫済み）を含めた
  確認ダイアログ（「製造番号「62---100007」は既に登録されています（...）。それでも
  登録しますか？」）を出し、承認された場合だけ`submitRegistration(data)`を呼ぶ。
  キャンセルすれば何も登録しない。

同じ製造番号を意図的にまとめて登録する運用（数量欄での複製登録）は引き続きでき、
このチェックは登録をブロックするものではなく、確認を挟むだけ。連番登録
（`sequential`が真）の場合は、ユーザーが入力した先頭の製造番号だけをチェックする
（自動生成される2件目以降まではチェックしない。誤りが起きやすいのは手入力した
先頭の番号のため）。

送信時の確認ダイアログだけでは「登録するボタンを押すまで重複に気づけない」という
フィードバックを受け、製造番号欄に**入力した時点**（`input`イベント。スキャンでの
自動入力も対象。`scan-btn`のクリックハンドラが読み取り後に`input`イベントを手動発火
させているため、同じ仕組みに乗る）でも同じチェックを行い、欄のすぐ下に注意書き
（`#filter-inbound-serial-duplicate-hint`、`.form-note--warn`）を出すようにした
（`filter-inbound.js`の`updateDuplicateHint()`）。こちらは登録をブロックしないだけで
なく確認も挟まない、純粋な早期の気付き用。実際にその番号のまま登録しようとした時の
最終防波堤は、引き続き送信時の確認ダイアログが担う。フォームをリセットする時
（`resetForm()`）は、この注意書きも一緒に消す。

### フィルター在庫一覧：商品まとめ/明細の切替

通常の在庫一覧と同じ「商品まとめ」「明細」の切り替えタブを追加した（`filter-inventory.js`、
`inventory.js` の実装をそのまま踏襲）。`store.js` の `groupFilterInStock(filter)` が
`groupInStock(filter)` に相当するフィルター品版で、商品単位に件数と該当する在庫のIDをまとめる。
フィルター品には数量の概念が無く1行＝1個のため、`quantity` を合算する代わりに単純に行数を
数える。商品まとめの「明細を見る」から、その商品コードで絞り込んだ明細表示に切り替えられる。

### 出庫・フィルター出庫：出荷先を一覧から選ぶ

出荷先コード・出荷先名1欄は`<datalist>`で候補を出しているが、iPadなどのタブレットでは
文字を入力した時に小さな候補が出るだけで、登録済みの出荷先を一覧として見ながら選べない。
そのため、出荷先コード・小番欄の下に「出荷先を一覧から選ぶ」ボタンを置き、押すと
出荷先マスタ全件をタップで選べる一覧ダイアログ（`#destination-picker-dialog`、
`ui.js`の`pickDestination()`）を開くようにした。出荷先名・コードで絞り込めて、選ぶと
`shipping.js`/`filter-shipping.js`の`setDestination()`が出荷先コード・小番・名1/2を
まとめて入力する。ダイアログを開いた時にキーボードが勝手に出て一覧が隠れないよう、
最初のフォーカスは「閉じる」ボタンに当てている（`autofocus`）。`<datalist>`による従来の
入力補完もそのまま残している。

### フィルター出庫：1画面での在庫選択

`filter-shipping.js` はフィルター在庫の一覧（チェックボックス選択）と出庫フォームを1画面に
まとめている（フィルター在庫一覧から選択して渡すこともできるが、出庫画面内でも完結する）。
選択状態は画面内のモジュール変数で保持し、出庫完了後にクリアする。画面内のカードの並びは
「出庫情報→出庫する商品→バーコードで追加」の順にしている。

### フィルター出庫：バーコードで追加

当初は`shipping.js`（通常の出庫）と同じ、商品コード・製品名・製造番号で絞り込んで数量を
指定する「在庫を検索して追加」欄と、それとは別にバーコードで1件だけ即座に追加する
「製造番号ですぐ追加」欄の2つを用意していたが、フィルター品は1件＝1製造番号でバーコード
運用と相性が良く、2つの入り口があると分かりにくいという要望を受け、後者（製造番号の
完全一致で1件だけ追加する方式）だけに一本化した。「在庫を検索して追加」欄（`searchGroups()`
/`addGroupToTargets()`/`renderSearch()`など）は削除し、「バーコードで追加」カード
（`#filter-shipping-add-form`）に置き換えている。

- `addBySerialNo()`（旧`quickAddBySerialNo()`）が、`store.js`の
  `findInStockFilterItemsBySerialNo(serialNo)`で製造番号の完全一致・在庫中のものだけを探し、
  見つかった1件をその場で出庫対象に追加する。見つからなければエラートースト、既に出庫対象に
  追加済みならその旨のトーストを出す。
- 同じ製造番号の在庫が複数ある場合（フィルター入庫で数量を指定して同じ製造番号をまとめて
  登録した場合など）は、「個数」欄（`#filter-shipping-add-qty`、既定1）で追加する個数を
  選べる。まだ出庫対象に入れていない在庫から入荷日の古い順に指定個数ぶんを追加し、
  在庫が足りなければある分だけ追加してその旨を、残りがあれば残り在庫数をトーストで知らせる。
- この入力欄（`#filter-shipping-add-serial`）は出庫本体のフォーム（`#filter-shipping-form`）
  とは別の小さな`<form>`（`#filter-shipping-add-form`）に入れている。送信ボタン
  （`type="submit"`）を持たないため、この`<form>`内でEnterを押しても暗黙の送信は起きないが、
  念のため`submit`イベントも`preventDefault()`しつつ、確実にEnterで追加処理が走るよう
  `keydown`で`Enter`キーも横取りしている（バーコードスキャナーは読み取った値の後にEnterまで
  送ってくる機種が多いため）。スキャンボタン・手入力・Enterのどの経路でも同じ
  `addBySerialNo()`を呼ぶ。

### コピー登録

`inbound.js` の `startCopy()` が、在庫一覧の「コピー」から商品コード・製品名・数量・入荷日・備考を
入庫フォームへそのまま引き継ぐ。

## 月次締め

会計ソフト等への取り込みが終わった月の記録を、後から誤って編集・削除して数字が合わなくなる
のを防ぐための機能（`month-locks.js`、SharePointの新規リスト`MonthLocks`）。

- **「何月分の記録か」の判定基準**：入荷日・出庫日のような任意入力の業務日付ではなく、
  必ず値が入っている**登録日時**（Itemsの`registeredAt`、Shipmentsの`shippedAt`。どちらも
  登録・出庫した瞬間のタイムスタンプ）を使う。`store.js`の`isMonthLocked(dateIso)`が
  日時の先頭7文字（`"YYYY-MM"`）を切り出して締め済みの月の集合と照合する。締めるのは
  常に過去の月なので、新規登録（登録日時＝今）が締め済み扱いになることはない。
- **ガードの場所**：`updateItem`/`deleteItem`/`cancelShipment`/`updateShipment`/`deleteShipment`
  それぞれの先頭で対象の登録日時／出庫日時をチェックし、締め済みなら他の条件を見るより前に
  `{ ok: false, message: '...月次締め済みのため...できません。' }`で即座に拒否する。UIのボタンを
  隠しているだけでなく、Store層でも必ず弾くようにしている（他の削除条件と同じ二重防御の考え方）。
- **対象範囲**：入庫・出庫とも通常品・フィルター品の両方が対象。商品管理・出荷先マスタ・
  在庫一覧など、月の概念を持たない画面や、商品・出荷先マスタ自体の登録・編集・削除には
  影響しない（対象はあくまで個々の入庫・出庫の記録）。
- **UI側の見せ方**：`inbound-history.js`/`filter-inbound-history.js`は「編集」「削除」ボタンの
  代わりに「🔒 締め済み」を表示する（`isDeletable(row)`にも締め判定を組み込み、一括削除の
  チェックボックスにも対象外として反映される）。`history.js`/`filter-history.js`の
  `actionCell()`・まとめ表示の見出し行・内訳行（商品ごとにまとめた行）でも同様に
  「編集」「キャンセル」「削除」の代わりに同じ表示にする。まとめ表示のグループ内の行は
  すべて同じ出庫日時（＝同じ月）を共有するため、グループの先頭行だけ見れば締め判定が足りる。
- **月次締め画面**（`month-locks.js`）：対象月（`<input type="month">`）を選んで「この月を締める」
  →確認ダイアログ→`App.store.lockMonth(yearMonth, lockedBy)`（`lockedBy`はサインイン中の
  `App.auth.getAccount()`の表示名）。締め済みの月の一覧には「締めた日時」「締めた人」を表示し、
  「解除する」で`unlockMonth(id)`を呼ぶ（間違えて締めてしまった場合の訂正用）。締め・解除の
  どちらも、既に表示されているかもしれない4つの履歴画面（入庫履歴・フィルター入庫履歴・
  出庫履歴・フィルター出庫履歴）を明示的に`render()`し直し、その場で🔒表示が反映されるようにする。
- **専用のJSモジュールが無い他の画面と同様の軽量な作り**：`App.views['month-locks']`は
  `onShow: render`だけを持つ最小限の登録で、他の画面（商品管理・出荷先マスタ等）と同じ
  パターンに沿っている。
- **タブには置かず、ヘッダーのボタンから開く**：当初は「その他」というタブグループを新設して
  そこに置いていたが、タブの行数が増えてメニュー全体が縦に広がり邪魔になる、というフィード
  バックを受けて変更した。`app.js`が`#app-month-locks`ボタン（`🔄 更新`ボタンの隣）に
  `App.ui.showView('month-locks')`を直接バインドしている。`#main-tabs .tab`ではないため
  `showView()`のタブハイライト処理の対象外だが、たまにしか使わない管理操作なので
  アクティブ状態を示さなくても実用上問題ない。後から追加した「ヘルプ」画面（後述）も
  同じ理由・同じ方式でヘッダーに置いている。

## ヘルプ画面

使い方の説明だけの静的なページ。月次締めと同じ理由で、タブではなくヘッダーの
「❓ ヘルプ」ボタン（`#app-help`）から開く。`App.views.help`のような専用登録は無く、
`ui.js`の`VIEWS`配列に`'help'`を加え、`index.html`に`#view-help`のセクションを用意する
だけで、既存の`showView()`の仕組みにそのまま乗る（`App.views['help']`が無くても
`showView()`は`onShow`の呼び出しを安全にスキップする）。説明文だけのカードを並べる
構造のため、フォームや検索欄用の`.card__head`/`.form`とは別に、`.card__body`
（内側にパディングを持つ、見出し・段落・リスト用の汎用クラス）をCSSに用意している。

長くなってきて読みにくい、というフィードバックを受けて以下を追加した:
- **目次（`.help-toc`）**：見出し上部に、各カードへのアンカーリンク（`#help-xxx`）を
  ピル型ボタンで並べた簡易目次を置いた。クリックするとネイティブのアンカージャンプで
  該当カードまで飛ぶ（JS実装は無し）。ヘッダーが`position: sticky`で常に上部に
  表示され続けるため、ジャンプ先の見出しがヘッダーの下に隠れないよう、
  `.card[id] { scroll-margin-top: 180px; }`でアンカー位置に余白を持たせている。
- **カード見出しを`.card__head`/`.card__title`に統一**：他の画面のカードと同じ
  見出しバー（下線区切り）にして、視覚的な区切りを他画面と揃えた（以前は
  `.card__body`の中に地の文として`<h3>`を置いていた）。
- **「各画面の説明」を箇条書きから表に変更**：画面名と説明を2列の表（`.table`、他画面の
  一覧テーブルと同じスタイル）にして、画面名が探しやすいようにした。
- **「基本の流れ」の番号を丸バッジ表示に**：`.help-steps`で`<ol>`の既定のマーカーを消し、
  CSSカウンター（`counter-reset`/`counter-increment`）で連番の丸バッジを疑似要素
  （`::before`）で描画している。
- **「困ったときは」を目立つ枠で囲む**：`.help-callout`（アクセントカラーの背景・枠線）で
  トラブルシューティング項目全体を囲み、他の説明文よりも視覚的に目立たせた。
- 月次締めの説明に、判定基準（登録日時であって入荷日・出庫日ではないこと）についての
  補足を追記した（実際にユーザーがこの点で混乱した経緯があったため）。

## パソコン・タブレットでの見やすさ・使いやすさ

タブレット（特にiPad）で「プルダウンが見づらい」というフィードバックを受けて、
フォーム部品（`input[type=text/month/date/number]`・`textarea`・`select`）の見た目を
まとめて調整した。

- **フォントサイズを16px以上にする**：ページ全体の基準フォントサイズは14pxだが、
  フォーム部品は`font-size: 16px`を明示的に指定している。iOS Safariは、フォーカスした
  input/selectのフォントサイズが16px未満だと自動的にズームしてしまう仕様があり、これが
  「タブレットで見づらい」の主な原因だった可能性が高い。16px以上にすることでこの自動
  ズームを防ぐ。
- **タップしやすい高さを確保する**：`min-height: 44px`・`padding: 10px`を指定し、
  指でタップしやすい高さ（44px前後、Appleのヒューマンインターフェースガイドラインの
  目安）を確保した。
- 影響範囲はテキスト入力・日付/月入力・数値入力・テキストエリア・セレクトボックス全般
  （出庫した人・入庫した人の固定プルダウンや、商品コード等の`<datalist>`付き入力欄も含む）。
  ボタン（`.btn`/`.btn--sm`）やチェックボックスは対象外（`.btn--sm`はテーブルの操作列など
  余白が限られる場所で多用しており、広げるとテーブルレイアウトが崩れるリスクがあるため
  現状維持）。

## 登録ボタンの二重送信防止

Graphへの書き込みは非同期のため、「登録しました」の緑のトースト表示が出るまでの一瞬の間に
もう一度ボタンを押せてしまい、全く同じ内容が二重に登録されてしまう不具合があった
（`ship()`は在庫更新のETag競合こそ検知するが、全く別の新規Shipmentレコードとしての
二重作成そのものは防げない。`addItem()`/`addFilterItem()`/`addProduct()`等も同様に、
呼ばれた回数だけ新しいレコードを作る）。月次締め（`month-locks.js`）は元々この対策が
入っていたが、他の登録系フォームには無かったため、同じパターンで揃えた。

**やり方**：Store呼び出しの直前で送信ボタンを`disabled = true`にし、Promiseの解決
（成功・失敗どちらでも）の先頭で`disabled = false`に戻す。

```js
submitButton.disabled = true;
App.store.addItem(values()).then(function (result) {
  submitButton.disabled = false;
  if (!result.ok) { ...; return; }
  ...
});
```

これだけで十分な理由：
- ボタンの`disabled`属性は同期的に効くため、連打（同じ`click`イベントの中で2回目を
  クリックしようとしても、ブラウザはdisabledな要素にclickイベントを配送しない）を
  確実に防げる。
- `<form>`の暗黙的送信（Enterキー）も、有効な送信ボタンが無ければ発生しないため、
  同じ対策でEnterキー連打による二重送信も防げる。
- 出庫・フィルター出庫（`shipping.js`/`filter-shipping.js`）は送信前に確認ダイアログ
  （`App.ui.confirm()`、`<dialog>`の`showModal()`によるネイティブモーダル）を挟むため、
  「確認ダイアログが開いている間」の二重クリックはモーダル自体が背面の操作を無効化して
  くれる。実際に危険なのは「確認ダイアログでOKを押した直後〜`ship()`が解決するまで」の間
  なので、`disabled = true`はそのタイミング（`approved`が真になった直後、`ship()`を呼ぶ
  直前）に置く。

対象にしたのは登録・更新系の7画面：入庫・フィルター入庫・出庫・フィルター出庫・
商品管理・フィルター商品管理・出荷先マスタ（月次締めは元から対策済み）。入庫履歴等の
一覧インライン編集の保存ボタンや、削除・キャンセル系のボタンは対象にしていない
（同じ問題が理論上はあり得るが、今回のフィードバックは「登録」操作についてだったため、
まずは登録系フォームに絞った）。

検証は実際のクリック連打ではなく、モックのGraph呼び出しにわざと遅延を入れて再現した
（即座に解決するPromiseだと、2回目のクリックが発生する前に1回目が完了してしまい、
問題を再現できないため）。

## 今後の申し送り

- **バーコード読み取り**：`BarcodeDetector` API と `getUserMedia` で実装済み（フィルター在庫一覧・フィルター入庫・フィルター出庫の製造番号欄）。1Dバーコード各種とQRコードの両方を対象とする。`BarcodeDetector` が使えない環境（Windows/Mac の Chrome など）では `src/js/vendor/zxing.min.js`（[zxing-js](https://github.com/zxing-js/library)、Apache-2.0）にフォールバックする。誤読対策として同じ値が連続で読めたときだけ確定し、ネイティブ検出が機能しない端末では自動でZXingに切り替える。
  長いバーコードは1本あたりのバーが細く、映像全体を解析対象にすると解像度が背景にも割かれて読み取りにくかったため、
  `scanner.js` の `captureGuideCanvas()` が画面のガイド枠（`.scanner__guide`）と同じ範囲だけを毎フレームcanvasに
  切り出し、ネイティブ・ZXingどちらの検出にもその枠内だけを渡すようにしている（`computeGuideRect()` が
  `object-fit: cover` によるクロップ量を考慮して、表示上の枠とズレないよう変換する）。ZXing側もこのため、
  映像全体を扱う高レベルAPI（`decodeFromStream`）ではなく、canvas単位で1フレームずつ渡せる低レベルAPI
  （`MultiFormatReader` + `HTMLCanvasElementLuminanceSource`）に切り替えている。
  読み取り画面の状態表示（試行回数・検出方式など）は`renderStatus()`が毎回の検出試行ごとに更新するため、
  実機で「本当に動いているか」を切り分けたいときはそこを見る。
- **スマートフォンからのカメラ利用**：`getUserMedia` は `https`、または `http://localhost`（端末自身）でしか動かない。
  パソコンで起動したサーバーにスマートフォンから `http://（パソコンのIPアドレス）` でアクセスする構成では、
  ブラウザの仕様としてカメラを一切使わせないため、コード側での回避はできない。
  `scripts/start-https.sh`（内部で `scripts/https_server.py` を呼ぶ）が自己署名証明書を自動生成し、
  `https://（パソコンのIPアドレス）:8443` でスマートフォンからも同じWi-Fi内でアクセスできるようにしている。
  自己署名証明書のため初回アクセス時にブラウザの警告が出るが、進めば以降は使える。
  なお、本番運用では GitHub Pages（`https://omoti12.github.io/inventory-management/src/index.html`）で
  常時HTTPS配信しているため、社内Wi-Fi内に限らずどこからでもカメラを含めて利用できる。
- **商品コード・製品名のQR・写真読み取り**：QRに何がどの形式で入っているかを実物で確認してから設計する。現状はスコープ外。
- **データの共有・同時実行**：SharePoint / Microsoft Graph バックエンドへの移行により対応済み。
  詳細は上記の「SharePoint / Microsoft Graph バックエンド」を参照。
- **部分出庫**：対応済み。`shipping.js` の在庫検索から出荷したい数量を指定すると、
  `store.js` の `allocateForShipment()` が古いバッチから必要数だけ確保し、端数が出る場合は
  バッチを分割してSharePointに書き込む。古い順は`compareByArrivalDate()`で決める。入荷日は
  任意項目のため、以前は入荷日が空欄のバッチを最後に回しており、入荷日を入れずに登録した
  古い在庫より入荷日のある新しい在庫が先に出庫される不具合があった（2026年12月に報告）。
  現在は空欄なら登録日（`registeredAt`の日付部分）を入荷日の代わりに使う。
  出庫画面の対象一覧の並び（`shipping.js`の`byArrivalDateAsc`）も同じ比較を使う。
- **担当者名**：対応済み。出庫した人・入庫した人とも、決まった社員（現状11名）の固定`<select>`
  にして表記ゆれを無くした（詳細は「出庫した人・入庫した人：固定メンバーからの選択」を参照）。
