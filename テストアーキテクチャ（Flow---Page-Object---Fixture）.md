
# テストアーキテクチャ（Flow / Page Object / Fixture）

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

本プロジェクトは以下の3層構造を採用しています。

- Spec層（業務シナリオ層）
- Flow層（業務フロー層）
- Page Object層（UI操作層）

---

## ■ 全体構造

Spec → Flow → Page Object の順で依存関係を構成しています。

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

### ■ 役割

- 業務単位の操作を抽象化
- 複数Page Objectの統合
- UI依存を完全に隠蔽

### ■ 特徴

- specからUIを完全分離
- 業務操作単位でメソッド化
- 再利用可能なフロー設計

### ■ 例

- login()
- addItemsToCart()
- completeCheckout()
- logout()

```mermaid
flowchart LR

Spec["Spec層：業務シナリオ層"]
Flow["Flow層：業務フロー層（UI隠蔽）"]
Page["Page層：UI操作層"]

Spec --> Flow --> Page
```

```ts
export class LoginFlow {
  constructor(private loginPage: LoginPage) {}

  async login(username: string, password: string) {
    await this.loginPage.open();

    await this.loginPage.enterUsername(username);
    await this.loginPage.enterPassword(password);

    await this.loginPage.clickLogin();
  }
}
```

---

## ■ Page Object層（UI操作層）

### ■ 役割

- UI操作の最小単位管理
- DOM操作の集約
- セレクタ管理

### ■ 特徴

- UI変更影響を局所化
- FlowにUI詳細を漏らさない
- 再利用可能なUI操作群

### ■ 例

- LoginPage
- CartPage
- CheckoutPage
- InventoryPage

---

## ■ 依存関係

Spec → Flow → Page Object

逆方向依存は禁止しています。

---

## ■ Fixture層（補助構造）

### ■ 役割

- 認証状態管理
- テスト前処理共通化
- storageState管理

### ■ 特徴

- テストの初期状態統一
- 実行速度の最適化
- 重複処理の排除

FixtureはSpec層の実行前に認証状態や共通前処理を提供します。

本プロジェクトでは loginFixture.ts を利用し、
loggedPage を各テストへ提供することで、
ログイン処理をテストコードから分離しています。

---

## ■ 設計思想

本アーキテクチャは以下を目的としています。

- UI変更の影響を局所化
- テストコードの可読性向上
- 業務フロー単位でのテスト管理
- 長期保守性の確保
- CI環境での安定実行

---

## ■ まとめ

本構造により、E2Eテストを「UI操作の集合」ではなく  
「業務フローの再現」として設計しています。