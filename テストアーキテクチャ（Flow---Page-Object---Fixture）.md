# テストアーキテクチャ（Flow / Page Object / Fixture）
[[テスト設計方針（詳細設計）]]

---

## ■ 概要

本ページでは、本プロジェクトにおけるテストアーキテクチャ構造について定義します。
本プロジェクトは Playwright + TypeScript を基盤とし、
UI操作・業務フロー・テストシナリオを責務分離した多層構造を採用しています。

```mermaid
flowchart TD
subgraph Spec層["Spec層（業務シナリオ層）"]
A[Test Case]
end
subgraph Flow層["Flow層（業務フロー層）"]
B[LoginFlow]
C[CartFlow]
D[CheckoutFlow]
E[LogoutFlow]
end
subgraph Page層["Page層（UI操作層）"]
F[LoginPage]
G[InventoryPage]
H[CartPage]
I[CheckoutPage]
J[HeaderComponent]
end
subgraph Fixture層["Fixture層（認証状態管理）"]
K[loginFixture]
end
K --> A
A --> B
A --> C
A --> D
A --> E
B --> F
C --> G
C --> H
D --> I
E --> F
```

---

## ■ アーキテクチャ構成

本プロジェクトは以下の4層構造を採用しています。

- Fixture層（前処理・認証状態管理層）
- Spec層（業務シナリオ層）
- Flow層（業務フロー層）
- Page Object層（UI操作層）

---

## ■ 全体構造

Fixture → Spec → Flow → Page Object の順で依存関係を構成しています。

- FixtureはSpec実行前に認証状態や共通前処理を提供する
- SpecはFlowのみを呼び出す
- FlowはPage Objectを呼び出す
- Page ObjectはUI操作のみを担当

---

## ■ Spec層（業務シナリオ層）

### ■ 役割

- テストケースの定義
- 業務観点の記述
- Flow呼び出しのみ実行

### ■ 特徴

- UI詳細を持たない
- API実装詳細を持たない
- ビジネスロジックのみに集中

### ■ 例

- 商品購入できること
- ログイン失敗時エラー表示
- カート追加が反映されること

---

## ■ Flow層（業務フロー層）

Flow層の詳細な責務・実装コード例については
[[Flow Layer設計]] を参照してください。

- 業務単位の操作を抽象化
- 複数Page Objectの統合
- UI依存を完全に隠蔽

### ■ 例

- login()
- addItemsToCart()
- completeCheckout()
- logout()

---

## ■ Page Object層（UI操作層）

Page Object層の詳細な責務・実装コード例については
[[Page Object設計]] を参照してください。

- UI操作の最小単位管理
- DOM操作の集約
- セレクタ管理

### ■ 例

- LoginPage
- CartPage
- CheckoutPage
- InventoryPage

---

## ■ 依存関係

Fixture → Spec → Flow → Page Object
逆方向依存は禁止しています。

---

## ■ Fixture層（前処理・認証状態管理層）

Fixture層の詳細な構成・storageState対応については
[[Fixture   storageState設計]] を参照してください。

- 認証状態管理
- テスト前処理共通化
- storageState管理

FixtureはSpec層の実行前に認証状態や共通前処理を提供します。
本プロジェクトでは loginFixture.ts を利用し、
loggedPage を各テストへ提供することで、
ログイン処理をテストコードから分離しています。

---

## ■ まとめ

本ページでは、本プロジェクトにおける責務分離アーキテクチャを説明しました。

関連する設計については、以下のページを参照してください。

- [[テスト設計方針（詳細設計）]]
- [[テスト戦略（状態ベース設計）]]
- [[テストケース設計]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture   storageState設計]]