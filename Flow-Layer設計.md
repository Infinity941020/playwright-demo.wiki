# Flow Layer設計
[[テストアーキテクチャ（Flow / Page Object / Fixture）]]

---

## ■概要

本ページでは、本プロジェクトにおけるFlow Layerの役割と責務について説明します。
Flow Layerは、Spec層とPage Object層の中間に位置し、UI操作を業務フローとして抽象化するレイヤーです。

---

## ■目的

- 業務フロー単位で操作を抽象化する
- Spec層からUI実装を分離する
- Flow単位で処理を再利用する
- UI変更時の影響範囲を局所化する

---

## ■構成

本プロジェクトでは以下のFlowを実装しています。

- LoginFlow
- CartFlow
- CheckoutFlow
- LogoutFlow

```mermaid
flowchart TD
Spec["Spec層"]
Flow["Flow Layer"]
Page["Page Object"]
Spec --> Flow --> Page
```

---

## ■LoginFlow

ログイン処理を担当します。

### ■責務

- ログインページ表示
- ユーザー入力
- ログイン実行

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

## ■CartFlow

カート操作を担当します。

### ■責務

- 商品追加
- 商品削除
- カート画面遷移
- カート状態変更

```ts
export class CartFlow {
  constructor(
    private inventoryPage: InventoryPage,
    private cartPage: CartPage
  ) {}
  async addItemsToCart(itemNames: string[]) {
    for (const name of itemNames) {
      await this.inventoryPage.addItem(name);
    }
  }
  async goToCart() {
    await this.inventoryPage.openCart();
  }
}
```

---

## ■CheckoutFlow

購入フローを担当します。

### ■責務

- Checkout開始
- 購入者情報入力
- 購入確認
- 購入完了
- 入力エラー発生時の画面遷移制御
- キャンセル時の画面遷移制御

---

## ■LogoutFlow

ログアウト処理を担当します。

### ■責務

- メニュー表示
- ログアウト実行
- セッション終了

```ts
import { LoginPage } from '../pages/LoginPage';
export class LogoutFlow {
  constructor(
    private loginPage: LoginPage
  ) {}
  async logout() {
    await this.loginPage.openMenu();
    await this.loginPage.clickLogout();
  }
}
```

---

## ■Flow Layerの特徴

- UIセレクタを保持しない
- DOM操作を直接実装しない
- 複数Page Objectを組み合わせて業務フローを構成する
- Spec層からUI実装を隠蔽する

---

## ■Spec層との関係

Spec層はFlow Layerのみを利用します。
Flow LayerがPage Objectを組み合わせることで、
Spec層は業務シナリオの記述に集中できます。

```mermaid
flowchart LR
Scenario["業務シナリオ"]
Flow["Flow操作"]
UI["UI操作"]
Scenario --> Flow --> UI
```

---

## ■関連ページ

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Page Object設計]]
- [[Fixture / storageState設計]]
- [[テスト設計方針（詳細設計）]]