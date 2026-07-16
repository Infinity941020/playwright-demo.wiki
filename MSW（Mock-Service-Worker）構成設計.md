# MSW（Mock Service Worker）構成設計

## ■概要

本プロジェクトでは、HTTP通信の制御および外部依存排除のために
MSW（Mock Service Worker）を利用しています。

MSWは実APIの代替として動作し、
テスト実行時のHTTP通信をインターセプトするモックレイヤーです。

本ページでは、MSW全体の構成・ライフサイクル・各Handlerの責務を定義します。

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

→ 詳細なAPI仕様・検証内容は
「[[Login API仕様（APIテスト設計）]]」を参照。

---

### ■userHandlers

- GET /api/users/:id
- id=2 → 成功
- その他 → 404

→ User APIはAPI Test Specificationsの対象一覧には含まれない、
Login API仕様の認証確認で内部的に利用される補助APIです。

---

### ■cartHandlers

- GET /api/cart
- POST /api/cart
- DELETE /api/cart/:id

→ 詳細なAPI仕様・検証内容は
「[[Cart API仕様（APIテスト設計）]]」を参照。

---

### ■checkoutHandlers

- POST /api/checkout
- 正常系：201
- 異常系：400

→ 詳細なAPI仕様・検証内容は
「[[Checkout API仕様（APIテスト設計）]]」を参照。

---

### ■logoutHandlers

- POST /api/logout
- 200：success
- 401：unauthorized
- 400：invalid request

→ 詳細なAPI仕様・検証内容は
「[[Logout API仕様（APIテスト設計）]]」を参照。

---

## ■handler統合構造

各API Handlerは `handlers/index` で統合管理され、
MSW Serverへ登録されます。

---

## ■server構成

MSW Serverは各Handlerを登録し、
テスト実行時のHTTP通信をインターセプトします。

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

---

## ■ライフサイクル

MSWはテスト実行時のHTTP通信を制御します。

実行フロー：

- テスト開始時にインターセプト開始
- テスト中のHTTP通信を制御
- テスト終了ごとにHandlerをリセット
- 全テスト終了後にServerを停止

```mermaid
flowchart TD

Start["テスト開始"]
Listen["server.listen()"]

Req["HTTP Request"]
Intercept["Intercept"]
Handler["Handler"]
Response["Response"]

Reset["server.resetHandlers()"]
Close["server.close()"]

Start --> Listen --> Req
Req --> Intercept --> Handler --> Response
Response --> Req

Listen --> Reset
Reset --> Close
```

---

## ■関連ページ

### ■親ページ

- [[API Test Specifications]]
- [[CI   テスト設計]]

### ■API仕様

MSWを利用した各APIのHTTP契約検証については以下を参照してください。

- [[Login API仕様（APIテスト設計）]]
- [[Cart API仕様（APIテスト設計）]]
- [[Checkout API仕様（APIテスト設計）]]
- [[Logout API仕様（APIテスト設計）]]

---

## ■設計思想

- 外部HTTP依存の排除
- HTTPレスポンス制御の統一
- テスト実行の安定化
- テスト間の独立性保証
- Handler単位での責務分離

---

## ■特徴

- Node / Playwright / CI共通のMock基盤
- API単位のHandler分離
- HTTPステータス制御
- 実APIに近い挙動を再現
- API仕様ページと責務を分離

---

## ■補足

本ページではMSW基盤の構成を定義しています。

各APIのエンドポイント・レスポンス仕様・テストケース・検証観点については、それぞれのAPI仕様ページを参照してください。