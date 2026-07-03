# UI Test Specifications

[[Home]]

---

本セクションでは、UI E2Eテスト仕様および
共通設計を管理します。

---

## ■ 対象機能

- [[Login仕様]]
- [[Cart仕様]]
- [[Checkout仕様]]
- [[Logout仕様]]

---

## ■ 共通設計

### ■ テスト戦略 / 設計思想

- [[テスト設計方針（詳細設計）]]
- [[テスト戦略（状態ベース設計）]]
- [[テストケース設計]]

---

### ■ UIアーキテクチャ

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture   storageState設計]]

---

### ■ UI検証レイヤー

- [[UI Assertions設計]]

---

### ■ テスト実装戦略

- [[Data‐driven testing設計]]
- [[Visual Regression Testing]]

---

## ■ UIテストアーキテクチャ

本プロジェクトのUIテストは、Spec / Flow / Page Object / Fixture を責務分離した構成を採用しています。

Spec層は業務シナリオのみを管理し、UI操作はFlowおよびPage Objectへ委譲しています。

また、Fixtureによって認証状態や共通前処理を管理することで、テストの再利用性と保守性を向上させています。

```mermaid
flowchart TD

Fixture["Fixture<br/>認証状態管理"]

Spec["Spec<br/>業務シナリオ"]

Flow["Flow Layer<br/>業務フロー"]

Page["Page Object<br/>UI操作"]

Browser["Browser / UI"]

Fixture --> Spec
Spec --> Flow
Flow --> Page
Page --> Browser
```

---

## ■ 設計方針

- 状態変化ベース検証
- Page Object Model採用
- Flowによる業務シナリオ抽象化
- UI責務とAPI責務の分離
- 保守性・再利用性重視