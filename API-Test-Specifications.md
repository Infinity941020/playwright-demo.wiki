# APIテスト仕様まとめ（E2Eテスト設計）

[[Home]]

---

本WikiはECサイト（SauceDemo）におけるAPIテスト仕様の全体設計をまとめたものです。

本プロジェクトにおけるAPIテストは、UI E2Eテストとは完全に分離されており、  
HTTP契約（Contract）の検証を目的としたテストレイヤーとして設計されています。

---

## ■ APIテストの位置づけ

APIテストはUIテストの代替ではなく、補助検証レイヤーとして機能します。

- UI：ユーザー操作・画面状態の検証
- API：HTTP契約・レスポンス構造の検証

---

## ■ APIテスト対象

本プロジェクトでは以下APIを対象としています。

- [[Login API仕様（APIテスト設計）]]
- [[Cart API仕様（APIテスト設計）]]
- [[Checkout API仕様（APIテスト設計）]]
- [[Logout API仕様（APIテスト設計）]]

---

## ■ API共通設計

- [[API Schema設計（Contract   Type   Validation）]]

---

## ■ API設計レイヤー

本APIテストは以下の責務分離構造で構成されています。

- Spec層：テストシナリオ（業務検証）
- Fixture層：業務フロー用APIインターフェース（テスト用抽象化レイヤー）
- apiHelper層：HTTPリクエスト実行の統一レイヤー
- MSW / ReqRes層：API実体（Mock / 外部API）
- Schema層：レスポンス型定義およびAPI契約検証レイヤー

---

## ■ 関連ページ

- [[API Assertions設計]]

---

## ■ APIテスト全体アーキテクチャ

```mermaid
flowchart TD

Spec["Spec層<br>（APIテストケース）"]

Fixture["Fixture層<br>（業務APIインターフェース）"]

APIHelper["apiHelper層<br>（HTTP実行統一レイヤー）"]

Assert["Assertion層<br>（レスポンス検証）"]

Schema["Schema層<br>（型・構造定義）"]

MSW["MSW Mock Layer<br>（HTTPモック制御）"]

Backend["Backend API<br>（契約対象）"]

Spec --> Fixture
Fixture --> APIHelper
APIHelper --> MSW
APIHelper --> Assert
APIHelper --> Schema
MSW --> Backend
```

---

## ■ APIテスト設計思想

本APIテストは以下の設計思想に基づいています。

- UIテストと完全分離
- HTTP契約検証に特化
- ビジネスロジックは扱わない
- MSWによる外部依存排除
- CI環境でも同一結果を保証する構成

---

## ■ MSWとの関係

MSWはAPIテストにおけるMock制御レイヤーとして動作します。

- リクエストのインターセプト
- 成功・失敗・異常系レスポンス制御
- CI環境での安定化
- 外部API依存の排除

---

## ■ MSWとの構造関係

```mermaid
flowchart TD

Test["Spec Test"]

Execute["API Helper実行"]

Request["HTTP Request"]

MSW["MSW Mock Layer"]

Response["Response"]

Assert["Assertion"]

Schema["Schema Validation"]

Test --> Execute
Execute --> Request
Request --> MSW
MSW --> Response
Response --> Assert
Response --> Schema
```

---

## ■ API共通設計

本プロジェクトのAPIは以下の2系統で構成されています。

### ■ 外部API（ReqRes）
- Login API
- User API

### ■ Mock API（MSW）
- Cart API
- Checkout API
- Logout API

※本構成はテスト専用環境（ReqRes / MSW）を前提とした設計であり、本番API構成とは異なります。

---

## ■ テスト観点

APIテストでは以下を検証対象とします。

- HTTP status code
- response body構造
- success / errorフォーマット
- 必須フィールドの存在
- schema整合性

---

## ■ 設計ルール

- UIとAPIの責務を混同しない
- Spec層にロジックを持たせない
- API実行はFixture or apiHelperに集約する
- MSWで外部通信を完全制御する
- レスポンスベースで検証を行う

---

## ■ 補足

本APIテスト構成はMSWを活用した完全モック設計を前提としています。