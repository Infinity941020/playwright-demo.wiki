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
- apiAssertions：API検証処理
- uiAssertions：UI検証処理
- schema：レスポンス構造定義
- helpers：補助処理
- urls.ts：URL管理

```mermaid
flowchart TD

Spec["Spec層"]
Flow["Flow層"]

Utils["Utility Layer"]

API["api"]
ApiAssert["apiAssertions"]
UiAssert["uiAssertions"]
Schema["schema"]
Helper["helpers"]
Urls["urls.ts"]

Spec --> Utils
Flow --> Utils

Utils --> API
Utils --> ApiAssert
Utils --> UiAssert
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

## ■apiAssertions（API検証層）

APIレスポンス検証を担当するレイヤーです。

API実行処理と検証処理を分離し、
HTTP契約検証を標準化しています。

### ■対象

- loginAssertions.ts
- userAssertions.ts
- cartAssertions.ts
- checkoutAssertions.ts
- logoutAssertions.ts
- commonAssertions.ts

---

## ■uiAssertions（UI検証層）

UI状態および画面表示検証を担当するレイヤーです。

Spec層からUI検証ロジックを分離し、
再利用可能な検証処理として集約しています。

### ■対象

- loginAssertions.ts
- cartAssertions.ts
- cartBadgeAssertions.ts
- checkoutAssertions.ts
- logoutAssertions.ts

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

Arrange処理や共通前準備を集約し、
Spec層から重複コードを排除する目的で利用しています。

業務フローを持つFlow層とは責務を分離し、
軽量な補助処理のみを管理します。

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

API["api"]
ApiAssert["apiAssertions"]
UiAssert["uiAssertions"]
Schema["schema"]
Helper["helpers"]

Spec --> Flow

Spec --> Utility
Flow --> Utility

Utility --> API
Utility --> ApiAssert
Utility --> UiAssert
Utility --> Schema
Utility --> Helper
```

---

## ■補足

Utility Layerは
Spec層およびFlow層から利用される共通基盤として設計されています。

API実行・検証・スキーマ管理・補助処理を責務ごとに分離し、
再利用性と保守性の向上を目的としています。