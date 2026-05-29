# MSW（Mock Service Worker）構成設計

## ■概要

本プロジェクトでは、APIテストの安定化および外部依存排除のために
MSW（Mock Service Worker）を利用しています。

MSWは実APIの代替レイヤーとして動作し、
UIテストおよびAPIテストの両方で共通のレスポンス制御を実現します。

---

## ■MSWの役割

MSWは以下の目的で導入されています：

- 外部API依存の排除
- APIレスポンスの完全制御
- CI環境での安定化
- テスト間の独立性確保
- エッジケース再現性の向上

---

## ■アーキテクチャ位置

MSWは以下の位置に存在する「Mock Layer」です：

- MSWテストフロー図（Test → Server → Handler → Response）

```mermaid
flowchart TD

Spec["Spec層（テストケース定義）"]
API["API Layer（実行制御）"]
Assert["Assertion Layer（検証）"]
Schema["Schema Layer（型・構造検証）"]
Helper["Helper Layer（補助処理）"]

Spec --> API
API --> Assert
API --> Schema
API --> Helper
```

---

## ■テストとの関係

MSWはテスト実行時に以下の流れで動作します：

- MSW Lifecycle（server.listen → intercept → response → reset → close）

```mermaid
flowchart TD

Test["Spec Test"]
Execute["API Helper実行"]
Request["HTTP Request"]
MSW["MSW Mock Layer"]
Response["Response"]
Assert["Assertion"]

Test --> Execute --> Request --> MSW --> Response --> Assert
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

全handlerはindex.tsで統合管理されます。

- handlers/index.ts（統合構造）

```mermaid
flowchart TD

Server["MSW Server"]
Index["handlers/index.ts"]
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

## ■server構成

MSW serverはsetupServerで構築されています。

- server.ts（server定義）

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

MSWはPlaywrightのテストライフサイクルと統合されており、  
各テスト実行フェーズごとに以下の流れで制御されます。

---

### ■実行フロー

- テスト開始時：server.listen()
- テスト実行中：handler intercept（リクエスト補足）
- テスト終了後：server.resetHandlers()
- 全テスト終了時：server.close()

```mermaid
flowchart TD

TestStart["テスト開始"]
Listen["server.listen()"]
Execute["テスト実行"]
Intercept["MSW intercept"]
Reset["server.resetHandlers()"]
Close["server.close()"]

TestStart --> Listen --> Execute --> Intercept --> Reset --> Close
```

---

### ■設計意図

このライフサイクル制御により以下を実現しています：

- テスト間の状態汚染防止
- handler状態の初期化保証
- CI環境での安定した再現性
- 未定義APIの影響排除（onUnhandledRequest制御）

---

### ■実装場所

ライフサイクル制御は以下のファイルに集約されています：

- tests/setup/msw.setup.ts

---

### ■補足

- listen/reset/closeはすべてテストスコープごとに管理
- handler状態はテスト間で完全にリセットされる設計
- Playwright lifecycle hookと統合されている

---

## ■設計思想

本構成は以下を目的としています：

- 外部API依存の完全排除
- APIレスポンスの完全制御
- CI環境での安定性確保
- テスト間の独立性保証
- ハンドラー単位の責務分離

---

## ■特徴

- Node / Playwright / CI 共通mock
- API単位のhandler分離
- HTTPステータス制御可能
- 実APIに近いmock再現性
- 段階的導入可能（bypass対応）

---

## ■補足

- UIテストとAPIテストの両方から利用可能
- MSWは「テスト補助層」であり本番APIではない
- 実APIと同じインターフェース設計を維持