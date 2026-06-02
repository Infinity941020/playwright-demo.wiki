
# MSW（Mock Service Worker）構成設計

## ■概要

本プロジェクトでは、APIテストの安定化および外部依存排除のために  
MSW（Mock Service Worker）を利用しています。

MSWは実APIの代替レイヤーとして動作し、  
UIテストおよびAPIテストの両方でHTTP通信を制御するモックレイヤーです。

---

## ■MSWの役割

MSWはテスト実行環境におけるHTTPモック制御レイヤーとして機能します。

主な目的：

- 外部API依存の排除
- HTTPレスポンスの完全制御
- CI環境での安定化
- テスト間の独立性確保
- エッジケース再現性の向上

---

## ■アーキテクチャ位置

MSWは「HTTP通信を横取りするMock Layer」として動作します。

```mermaid
flowchart TD

%% =========================
%% Server Layer
%% =========================
Server["MSW Server"]

%% =========================
%% Handler Index
%% =========================
Index["handlers/index（統合管理）"]

%% =========================
%% Individual Handlers
%% =========================
Login["loginHandlers"]
User["userHandlers"]
Cart["cartHandlers"]
Checkout["checkoutHandlers"]
Logout["logoutHandlers"]

%% =========================
%% Flow
%% =========================
Server --> Index

Index --> Login
Index --> User
Index --> Cart
Index --> Checkout
Index --> Logout
```

---

## ■テストとの関係

MSWはテスト実行時にHTTPリクエストを横取りし、レスポンスを制御します。

基本フロー：

- server.listen()
- request intercept
- mock response生成
- server.resetHandlers()
- server.close()

```mermaid
flowchart TD

Test["Test"]
Listen["server.listen()"]
Intercept["request intercept"]
Mock["mock response"]
Reset["server.resetHandlers()"]
Close["server.close()"]

Test --> Listen --> Intercept --> Mock --> Reset --> Close
```

---

## ■handler構成

APIごとに責務分離されたhandlerで構成されています。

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

```ts
export const handlers = [
  ...loginHandlers,
  ...userHandlers,
  ...cartHandlers,
  ...checkoutHandlers,
  ...logoutHandlers
];
```

---

## ■server構成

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

MSWはPlaywrightのテストライフサイクルと統合されています。

実行フロー：

- テスト開始時：server.listen()
- テスト中：request intercept
- テスト終了後：server.resetHandlers()
- 全体終了：server.close()

👉 ここにMSWライフサイクル図を挿入

---

## ■設計思想

本構成は以下を目的としています：

- 外部API依存の完全排除
- HTTPレスポンス制御の統一
- CI環境での安定性確保
- テスト間の独立性保証
- handler単位の責務分離

---

## ■特徴

- Node / Playwright / CI共通のMock基盤
- API単位のhandler分離
- HTTPステータス制御可能
- 実APIに近い挙動再現
- 段階的導入可能（bypass対応）

---

## ■補足

- UIテストとAPIテストの両方から利用可能
- MSWはテスト補助層であり本番APIではない
- 実APIと同じインターフェース設計思想を維持