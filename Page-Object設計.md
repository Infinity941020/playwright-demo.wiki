## ■概要

本プロジェクトでは、
UI操作責務を分離するために
Page Object Model（POM）を採用しています。

Page Objectは、
画面単位でUI操作を管理し、
DOM操作およびセレクタ管理を集約しています。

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

- UI操作責務分離
- セレクタ集中管理
- UI変更影響局所化
- 再利用性向上
- 保守性向上

---

## ■役割

Page Objectは以下責務を持ちます。

- UI操作実装
- セレクタ管理
- DOM操作集約
- 画面単位操作提供

---

## ■構成

本プロジェクトでは以下Pageおよび共通Componentを実装しています。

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

商品一覧画面操作を担当します。

### ■責務

- 商品追加
- 商品選択
- 商品一覧取得

---

## ■CartPage

カート画面操作を担当します。

### ■責務

- カート内容確認
- 商品削除
- Checkout開始

---

## ■CheckoutPage

Checkout画面操作を担当します。

### ■責務

- 購入者情報入力
- 購入確認
- 完了画面操作

---

## ■HeaderComponent

共通Header操作を担当します。

### ■責務

- カートバッジ取得
- メニュー表示
- 共通ナビゲーション操作

---

## ■MenuPage

サイドメニュー操作を担当します。

### ■責務

- ログアウト操作
- メニュー制御

---

## ■Page Objectの特徴

- UIセレクタを保持
- DOM操作を直接扱う
- 業務ロジックを持たない
- 単一画面責務で構成

---

## ■Page Object採用理由

Page Object Modelを採用することで、
UI操作とテストロジックを分離できます。

UI変更が発生した場合でも、
Page Object内の修正のみで対応できるため、
Spec層およびFlow Layerへの影響を最小化できます。

また、セレクタ管理を集約することで、
重複実装を防ぎ、保守性と再利用性の向上を実現しています。

---

## ■Flow Layerとの関係

Flow Layerは
Page Objectを組み合わせて利用します。

Page Object単体では
業務フローを持たず、
UI操作のみを提供します。

```mermaid
flowchart LR

Flow["Flow Layer"]
Page["Page Object"]
Selector["Selector / DOM"]

Flow --> Page --> Selector
```

---

## ■設計思想

- UI責務をPageへ集約
- FlowへDOM依存を漏らさない
- セレクタ変更影響を局所化
- 単一責務を維持
- 再利用可能なUI操作を提供

---

## ■補足

Page Objectは、
UI実装およびセレクタ管理を担当するレイヤーとして設計されています。

本プロジェクトでは、
Spec層から直接利用せず、
必ずFlow Layer経由で利用することで、
業務ロジックとUI実装を明確に分離しています。