# MSW（Mock Service Worker）構成

## ■概要

本プロジェクトでは、APIテストの安定化および外部依存排除のために  
MSW（Mock Service Worker）を利用しています。

MSWは実APIの代替レイヤーとして動作し、  
Node / Playwright / CI 環境すべてで統一されたレスポンス制御を実現します。

---

## ■設計思想

- 外部API依存の排除
- APIレスポンスの完全制御
- CI環境での安定性確保
- テスト間の独立性保証
- 実APIに近いモック挙動の再現

---

## ■アーキテクチャ構成

- server（MSW起動管理）
- handlers（API別モック定義）
- setup（lifecycle制御）

---

```mermaid
flowchart TD

Test["Playwright Test"]
MSW["MSW Worker / Server"]
Router["Request Interception Layer"]
Handler["API Handler（login / cart / etc）"]
Response["Mock Response"]

Test --> MSW --> Router --> Handler --> Response
```

---

## ■handlers構成

MSWではAPIごとにhandlerを分割しています。

- loginHandlers
- userHandlers
- cartHandlers
- checkoutHandlers
- logoutHandlers

---

## ■設計方針

- API単位で責務分離
- 正常系・異常系を明示的に分離
- HTTP status code を含めて制御可能
- テストケースごとに再現可能なレスポンス設計

---

```mermaid
flowchart TD

Root["handlers/index.ts（統合管理）"]

Login["loginHandlers"]
User["userHandlers"]
Cart["cartHandlers"]
Checkout["checkoutHandlers"]
Logout["logoutHandlers"]

Root --> Login
Root --> User
Root --> Cart
Root --> Checkout
Root --> Logout
```

---

## ■server構成

MSW serverは setupServer を利用して構築し、  
すべてのhandlerを統合管理しています。

---

```ts
import { setupServer } from 'msw/node';

import { loginHandlers } from './handlers/loginHandlers';
import { userHandlers } from './handlers/userHandlers';
import { cartHandlers } from './handlers/cartHandlers';
import { checkoutHandlers } from './handlers/checkoutHandlers';
import { logoutHandlers } from './handlers/logoutHandlers';

/**
 * ■MSW Server統合管理
 *
 * 各API handlerを統合し、単一のmock serverとして管理する
 * Playwright / CI / Node環境で共通利用可能
 */
export const server = setupServer(
  ...loginHandlers,
  ...userHandlers,
  ...cartHandlers,
  ...checkoutHandlers,
  ...logoutHandlers
);
```

---

## ■MSW Lifecycle

MSWはPlaywrightのライフサイクルに統合されています。

- test開始時：server.listen()
- test後：resetHandlers()
- test終了：server.close()

---

```mermaid
flowchart TD

Start["Test Start"]
Listen["server.listen()"]
Exec["Test Execution"]
Reset["server.resetHandlers()"]
Next["Next Test"]
Close["server.close()"]

Start --> Listen --> Exec --> Reset --> Next --> Close
```

---

## ■テスト連携

MSWは以下の流れで動作します：

test → server.listen → handler intercept → mock response

---

```mermaid
flowchart TD

Test["Playwright Test"]
API["API Request"]
MSW["MSW Interceptor"]
Mock["Mock Response"]
Assert["Assertion"]

Test --> API --> MSW --> Mock --> Assert
```

---

## ■まとめ

MSWにより以下を実現しています：

- 外部API依存の排除
- CI安定化
- APIレスポンス制御
- テスト独立性の担保