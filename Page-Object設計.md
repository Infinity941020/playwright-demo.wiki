# Page Object設計

## ■概要

本ページでは、本プロジェクトにおけるPage Object Layerの役割と責務について説明します。

Page Objectは画面単位のUI操作を管理するレイヤーであり、
DOM操作およびセレクタ管理を担当します。

詳細なテストアーキテクチャ全体については
「[[テストアーキテクチャ（Flow / Page Object / Fixture）]]」を参照してください。

```mermaid
flowchart TD

Spec["Spec層"]
Flow["Flow Layer"]
Page["Page Object"]
DOM["DOM / UI"]

Spec --> Flow --> Page --> DOM
```

---

## ■目的

- UI操作を画面単位で管理する
- セレクタを一元管理する
- UI変更時の影響を局所化する
- Flow層へ再利用可能な操作を提供する

---

## ■構成

本プロジェクトでは以下のPageおよび共通Componentを実装しています。

- LoginPage
- InventoryPage
- CartPage
- CheckoutPage
- HeaderComponent
- MenuPage

---

## ■LoginPage

ログイン画面操作を担当します。

### ■責務

- ユーザー名入力
- パスワード入力
- ログイン実行
- エラー表示取得

```ts
export class LoginPage {

  async enterUsername(
    username: string
  ) {

    await this.usernameInput.fill(
      username
    );
  }

  async enterPassword(
    password: string
  ) {

    await this.passwordInput.fill(
      password
    );
  }

  async clickLogin() {

    await this.loginButton.click();
  }
}
```

---

## ■InventoryPage

商品一覧画面を担当します。

### ■責務

- 商品追加
- 商品選択
- 商品一覧取得

---

## ■CartPage

カート画面を担当します。

### ■責務

- カート内容確認
- 商品削除
- Checkout開始

---

## ■CheckoutPage

Checkout画面を担当します。

### ■責務

- 購入者情報入力
- 購入確認
- 完了画面操作

---

## ■HeaderComponent

共通ヘッダーを担当します。

### ■責務

- カートバッジ取得
- メニュー表示
- 共通ナビゲーション操作

---

## ■MenuPage

サイドメニューを担当します。

### ■責務

- ログアウト操作
- メニュー制御

---

## ■Page Objectの特徴

- UIセレクタを保持する
- DOM操作を担当する
- 業務ロジックを持たない
- 単一画面の責務に限定する

---

## ■Flow Layerとの関係

Flow Layerは複数のPage Objectを組み合わせて業務フローを構成します。

Page Objectは画面単位のUI操作のみを提供し、
業務ロジックは保持しません。

```mermaid
flowchart LR

Flow["Flow Layer"]
Page["Page Object"]
Selector["Selector / DOM"]

Flow --> Page --> Selector
```

---

## ■補足

Page ObjectはUI操作を担当する最小単位のレイヤーです。

Flow Layerとの責務分離やアーキテクチャ全体については、
「[[テストアーキテクチャ（Flow / Page Object / Fixture）]]」を参照してください。

---

## ■関連ページ

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[Fixture / storageState設計]]
- [[テスト設計方針（詳細設計）]]