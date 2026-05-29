## ■概要

本プロジェクトでは、API制御・検証・データ構造管理・補助処理を
Utility Layerとして責務別に分離しています。

Utility Layerは、
Spec層およびFlow層を補助する共通処理レイヤーとして機能します。

---

## ■目的

- テストコードの責務分離
- 共通処理の再利用
- API制御の統一
- 検証処理の集約
- 前処理コードの重複排除

---

## ■レイヤー構成

本プロジェクトでは以下構造で管理しています。

- api：API実行制御
- assertions：検証処理
- schema：レスポンス構造定義
- helpers：補助処理
- urls.ts：URL管理

```mermaid
flowchart TD

Spec["Spec層"]
Flow["Flow層"]

Utils["Utility Layer"]

API["api"]
Assert["assertions"]
Schema["schema"]
Helper["helpers"]
Urls["urls.ts"]

Spec --> Utils
Flow --> Utils

Utils --> API
Utils --> Assert
Utils --> Schema
Utils --> Helper
Utils --> Urls
```

---

## ■api（API制御層）

APIリクエストの実行責務を持つレイヤー。

HTTP request生成、
request body管理、
response取得を担当します。

### ■対象

- apiHelper.ts
- apiConfig.ts
- apiLogger.ts

---

## ■assertions（検証層）

レスポンスおよびUI状態の検証を担当するレイヤー。

Spec層からexpect処理を分離し、
検証責務を集約しています。

### ■対象

- loginAssertions.ts
- userAssertions.ts
- cartAssertions.ts
- checkoutAssertions.ts
- cartBadgeAssertions.ts
- logoutAssertions.ts
- commonAssertions.ts

---

## ■schema（データ構造層）

APIレスポンス構造および
型定義管理を担当するレイヤー。

レスポンス整合性確認および
型安全性維持を目的としています。

### ■対象

- loginSchema.ts
- userSchema.ts

---

## ■helpers（補助処理層）

テスト前準備および
共通処理を担当するレイヤー。

Flow層より軽量な
テスト補助処理として利用されます。

### ■対象

- loginHelper.ts
- cartHelper.ts
- checkoutHelper.ts

---

## ■urls.ts

アプリケーションURLを統一管理します。

URL変更時の影響範囲局所化を目的としています。

---

## ■設計思想

- Spec層から実装詳細を分離
- 共通処理を責務単位で分割
- API/UI検証を独立管理
- 保守性と再利用性を向上
- テストコードの肥大化を防止

```mermaid
flowchart LR

Spec["Spec"]
Flow["Flow"]
Utility["Utility Layer"]
Infra["API / MSW / Assertion"]

Spec --> Flow
Flow --> Utility
Utility --> Infra
```

---

## ■補足

Utility Layerは
Flow層・API Layer・Spec層を横断的に補助する共通基盤として設計されています。