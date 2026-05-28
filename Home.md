# Playwright E2E Test Wiki

本Wikiは、ECサイト（SauceDemo）を対象とした  
E2E自動テストプロジェクトの設計・仕様整理です。

---

## ■ プロジェクト概要

- Playwright + TypeScript によるE2E自動化
- Page Object Model + Flow Layer設計
- CI（GitHub Actions）による自動実行
- 全30テストケース安定稼働

---

## ■ テスト対象

- Login（認証）
- Cart（カート操作）
- Checkout（購入フロー）
- Logout（セッション終了）

---

## ■ 設計思想

- UI操作とビジネスフローの分離（POM + Flow）
- 状態ベーステスト設計
- 保守性・再利用性重視

---

## ■ 各仕様ページ

### UI仕様

- [[UI Test Specifications]]

### API仕様

- [[API Test Specifications]]

### テスト基盤

- [[CI / テスト設計]]