# Utility Layer（共通処理レイヤー）
[[CI   テスト設計]]

---

## ■概要

本ページでは、本プロジェクトにおけるUtility Layerの構成と役割について説明します。
Utility Layerは、API制御・検証・データ構造管理・補助処理などを責務ごとに分離した共通基盤です。
Spec層およびFlow層から利用され、テストコードの重複を防ぐ役割を担います。

---

## ■目的

- 共通処理を責務ごとに分離する
- テストコードの重複を削減する
- API制御および検証処理を標準化する
- 保守性と再利用性を向上させる

---

## ■レイヤー構成

本プロジェクトでは以下の構成で管理しています。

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

APIリクエストの実行を担当します。

### ■対象

- apiHelper.ts
- apiConfig.ts
- apiLogger.ts

---

## ■apiAssertions（API検証層）

APIレスポンスの検証を担当します。（配置：utils/apiAssertions/）

### ■対象

- loginAssertions.ts
- userAssertions.ts
- cartAssertions.ts
- checkoutAssertions.ts
- logoutAssertions.ts
- commonAssertions.ts

---

## ■uiAssertions（UI検証層）

UI状態および画面表示の検証を担当します。（配置：utils/uiAssertions/）

### ■対象

- loginAssertions.ts
- cartAssertions.ts
- cartBadgeAssertions.ts
- checkoutAssertions.ts
- logoutAssertions.ts

※上記はapiAssertions配下のファイルとは別ディレクトリの別ファイルです。

---

## ■schema（データ構造層）

APIレスポンスのスキーマおよび型定義を管理します。

### ■対象

- loginSchema.ts
- userSchema.ts

---

## ■helpers（補助処理層）

テスト前準備や共通処理を担当します。

### ■対象

- loginHelper.ts
- cartHelper.ts
- checkoutHelper.ts

---

## ■urls.ts

アプリケーションURLを一元管理します。

---

## ■Utility Layerの特徴

- 共通処理を責務ごとに分離する
- Spec層・Flow層から共通利用される
- API実行・検証・補助処理を独立して管理する

---

## ■関連ページ

### ■親ページ

- [[CI   テスト設計]]

### ■関連設計

- [[API Assertions設計]]
- [[UI Assertions設計]]
- [[API Schema設計（Contract   Type   Validation）]]