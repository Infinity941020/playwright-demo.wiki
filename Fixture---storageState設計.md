# ■Fixture / storageState設計

[[テストアーキテクチャ（Flow / Page Object / Fixture）]]

---

## ■概要

本プロジェクトでは、
Playwright Fixtureを利用して
ログイン状態および共通前処理を管理しています。

Fixtureを利用することで、
各テストから認証処理を分離し、
テストコードの再利用性と実行効率を向上させています。

---

## ■目的

- ログイン処理共通化
- 前処理の重複排除
- テスト実行高速化
- 認証状態の再利用
- テストコード簡略化

---

## ■現在の構成

本プロジェクトでは以下構成を採用しています。

- loginFixture.ts
- loggedPage
- auth.setup.ts
- storageState拡張対応構造

```mermaid
flowchart TD

Spec["Spec Test"]
Fixture["loginFixture"]
Login["Login処理"]
Page["loggedPage"]

Spec --> Fixture --> Login --> Page
```

---

## ■loginFixture.ts

ログイン済みPageを
各テストへ提供するFixtureです。

ログイン処理をFixture側へ集約することで、
Spec層から認証処理を排除しています。

---

## ■loggedPage

ログイン済み状態のPageインスタンス。

各テストでは、
loggedPageを利用することで
ログイン処理を直接記述せずにテスト実行可能です。

```ts
test(
  '商品追加できること',
  async ({ loggedPage }) => {

    await loggedPage.goto('/inventory.html');

    // test logic
  }
);
```

---

## ■auth.setup.ts

認証準備用setupファイル。

storageState利用時の
認証状態生成処理を担当します。

---

## ■storageState対応

本プロジェクトは、
storageStateによる認証状態永続化へ
拡張可能な構成を採用しています。

これにより、
ログイン処理を毎回実行せず、
認証済み状態を再利用可能です。

```mermaid
flowchart TD

Setup["auth.setup.ts"]
Auth["認証実行"]
State["storageState保存"]
Test["Playwright Test"]

Setup --> Auth --> State --> Test
```

---

## ■Fixture利用目的

Fixtureを利用することで、
以下を実現しています。

- 認証処理共通化
- Arrange処理削減
- テスト独立性維持
- 実行時間短縮
- 保守性向上

---

## ■Fixture採用理由

Fixtureを採用することで、
認証処理や共通前処理をテストコードから分離できます。

これにより、Spec層は業務シナリオの記述に集中でき、
テストケースごとの重複実装を削減できます。

また、認証処理を一元管理することで、
保守性・再利用性・実行効率の向上を実現しています。

---

## ■設計思想

- Spec層へ認証処理を書かない
- ログイン処理をFixtureへ集約
- テストごとの前処理差分を最小化
- storageState対応可能な構造維持
- CI環境でも同一動作を保証

---

## ■補足

Fixtureは、
Flow Layerとは異なる前処理共有レイヤーとして設計しています。

Flow Layerが業務操作を担当するのに対し、
Fixtureは認証状態管理や共通前処理を担当します。

本プロジェクトでは両者の責務を分離することで、
テストコードの可読性・保守性・再利用性を向上させています。

---

## ■関連ページ

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[CI   テスト設計]]