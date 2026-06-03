## ■概要

本プロジェクトでは、
業務操作単位の抽象化レイヤーとして
Flow Layerを導入しています。

Flow Layerは、
Spec層とPage Object層の中間に位置し、
UI操作を隠蔽した業務フローを提供します。

---

## ■目的

- UI操作の隠蔽
- 業務フロー単位の抽象化
- Spec層の可読性向上
- 保守性向上
- UI変更影響の局所化

---

## ■役割

Flow Layerは以下責務を持ちます。

- Page Object統合
- 業務操作抽象化
- シナリオ操作提供
- テストフロー共通化

---

## ■構成

本プロジェクトでは以下Flowを実装しています。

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

ログイン業務操作を担当します。

### ■責務

- ログインページ表示
- ユーザー入力
- ログイン実行

---

## ■CartFlow

カート操作を担当します。

### ■責務

- 商品追加
- 商品削除
- カート遷移
- カート状態変更

---

## ■CheckoutFlow

購入フロー操作を担当します。

### ■責務

- Checkout開始
- 購入者情報入力
- 購入確認
- 購入完了
- 入力エラー制御
- キャンセル遷移制御

---

## ■LogoutFlow

ログアウト処理を担当します。

### ■責務

- メニュー操作
- セッション終了
- ログアウト実行

```ts
export class LoginFlow {

  constructor(
    private loginPage: LoginPage
  ) {}

  async login(
    username: string,
    password: string
  ) {

    await this.loginPage.open();

    await this.loginPage.enterUsername(
      username
    );

    await this.loginPage.enterPassword(
      password
    );

    await this.loginPage.clickLogin();
  }
}
```

---

## ■Flow Layerの特徴

- UIセレクタを持たない
- DOM操作を直接扱わない
- 業務操作単位で構成
- Page Objectのみを利用
- Spec層とPage Object層の責務を分離する

---

## ■Flow Layer採用理由

Flow Layerを導入することで、
Spec層は業務シナリオの記述に集中できます。

UI変更が発生した場合も、
FlowおよびPage Object側で吸収できるため、
テストケースへの影響を最小化できます。

また、複数画面を跨ぐ業務フローを共通化することで、
重複コードの削減と保守性向上を実現しています。

---

## ■Spec層との関係

Spec層は
Flow Layerのみを利用します。

これにより、
Spec層からUI依存を完全分離しています。

```mermaid
flowchart LR

Scenario["業務シナリオ"]
Flow["Flow操作"]
UI["UI操作"]

Scenario --> Flow --> UI
```

---

## ■設計思想

- UI操作をSpecへ漏らさない
- 業務単位で抽象化
- Page責務を超えた操作統合
- UI変更耐性向上
- テスト可読性向上

---

## ■補足

Flow Layerは、
Spec層とPage Object層の橋渡しを行う
業務フロー層として機能します。

本プロジェクトでは、
UI操作を直接テストへ記述せず、
業務シナリオ単位で再利用可能なフローとして管理しています。