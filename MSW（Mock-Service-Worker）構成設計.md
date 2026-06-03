## ■概要

本プロジェクトでは、HTTP通信の制御および外部依存排除のために
MSW（Mock Service Worker）を利用しています。

MSWは実APIの代替として動作し、
テスト実行時のHTTP通信をインターセプトするモックレイヤーです。

---

## ■MSWの役割

MSWはHTTP通信制御のためのインターセプトレイヤーとして機能します。

主な目的：

- 外部API依存の排除
- HTTPレスポンスの制御
- テストデータの安定化
- エラー系レスポンスの再現

---

## ■アーキテクチャ位置

MSWはHTTP通信をインターセプトし、
リクエストに対してモックレスポンスを返す制御レイヤーとして動作します。

```mermaid
flowchart TD

Server["MSW Server"]
Index["handlers/index（統合管理）"]

Login["loginHandlers"]
User["userHandlers"]
Cart["cartHandlers"]
Checkout["checkoutHandlers"]
Logout["logoutHandlers"]

Server --> Index
Index --> Login
Index --> User
Index --> Cart
Index --> Checkout
Index --> Logout
```

---

## ■handler構成

APIごとに責務分離されたhandlerで構成されています。

```ts
export const handlers = [
  ...loginHandlers,
  ...userHandlers,
  ...cartHandlers,
  ...checkoutHandlers,
  ...logoutHandlers
];
```

### ■loginHandlers
- POST /api/login
- 正常系：200 + token
- 異常系：400 error

---

### ■userHandlers
- GET /api/users/:id
- id=2 → 成功
- その他 → 404

---

### ■cartHandlers
- GET /api/cart
- POST /api/cart
- DELETE /api/cart/:id

---

### ■checkoutHandlers
- POST /api/checkout
- 正常系：201
- 異常系：400

---

### ■logoutHandlers
- POST /api/logout
- 200：success
- 401：unauthorized
- 400：invalid request

---

## ■handler統合構造

全handlerはindexで統合管理されます。

---

## ■server構成

MSWのサーバーは各handlerを統合して構成されています。

```ts
import { setupServer } from 'msw/node';

import { loginHandlers } from './handlers/loginHandlers';
import { userHandlers } from './handlers/userHandlers';
import { cartHandlers } from './handlers/cartHandlers';
import { checkoutHandlers } from './handlers/checkoutHandlers';
import { logoutHandlers } from './handlers/logoutHandlers';

export const server = setupServer(
  ...loginHandlers,
  ...userHandlers,
  ...cartHandlers,
  ...checkoutHandlers,
  ...logoutHandlers
);
```

MSWサーバーは各handlerを統合し、
テスト実行時のHTTP通信をインターセプトする制御基盤として動作します。

---

## ■ライフサイクル

MSWはテスト実行時のHTTP通信を制御します。

実行フロー：

- テスト開始時にインターセプトを開始
- テスト中にHTTPリクエストを制御
- テスト終了後にハンドラーをリセット
- 全体終了時にクローズ処理

```mermaid
flowchart TD

Start["テスト開始 / Test Start"]
Listen["server.listen()"]

Req["HTTPリクエスト（テスト中に複数回発生） / HTTP requests (multiple during test)"]
Intercept["インターセプト / Intercept"]
Handler["ハンドラー実行 / Handler execution"]
Response["レスポンス返却 / Response return"]

Reset["server.resetHandlers（テスト単位 / per test）"]
Close["server.close（全体終了 / after all tests）"]

Start --> Listen --> Req
Req --> Intercept --> Handler --> Response
Response --> Req

Listen --> Reset
Reset --> Close
```

MSWはテスト実行時のHTTP通信を制御するライフサイクルを持ち、
各フェーズは以下の役割で動作します。

- listen：テスト開始時にインターセプトを開始
- intercept：テスト中のHTTP通信を捕捉
- handler：リクエストに対するモック処理
- resetHandlers：テスト単位で状態リセット
- close：全体テスト終了時にクローズ処理

---

## ■設計思想

本構成は以下を目的としています：

- 外部HTTP依存の排除
- HTTPレスポンス制御の統一
- テスト実行の安定化
- テスト間の独立性保証
- handler単位の責務分離

---

## ■特徴

- Node / Playwright / CI共通のMock基盤
- API単位のhandler分離
- HTTPステータス制御可能
- 実APIに近い挙動再現
- 段階的導入可能

---

## ■補足

- MSWはHTTP通信制御のためのモックレイヤー
- 本番APIではない
- 実APIと同じインターフェース設計思想を維持