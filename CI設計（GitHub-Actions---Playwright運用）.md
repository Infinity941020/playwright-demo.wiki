## ■概要

本プロジェクトでは、
GitHub Actionsを利用して
PlaywrightテストのCI自動実行を行っています。

CI環境では、
安定性・再現性・継続品質保証を重視した
Playwright実行構成を採用しています。

---

## ■目的

- テスト自動実行
- 継続的品質保証
- PR時の不具合検出
- CI環境での安定実行
- ローカルとの差分最小化

---

## ■実行タイミング

以下タイミングで自動実行されます。

- mainブランチへのpush
- Pull Request作成時

---

## ■実行内容

CIでは以下を自動実行します。

- Node.jsセットアップ
- 依存関係インストール
- Playwrightブラウザセットアップ
- Playwrightテスト実行

```mermaid
flowchart TD

Push["Push / Pull Request"]
Actions["GitHub Actions"]
Setup["Environment Setup"]
Playwright["Playwright Test"]
Report["Test Result"]

Push --> Actions --> Setup --> Playwright --> Report
```

---

## ■CI実行最適化

CI実行環境の構築時間削減および
安定した運用を目的として、
キャッシュ戦略を導入しています。

対象：

- npm dependency cache
- Playwright browser cache

初回CI実行時にキャッシュを生成し、
2回目以降の実行では既存キャッシュを再利用することで、
依存関係およびブラウザ環境の再取得を削減しています。

これにより、テスト実行前の環境構築処理を効率化し、
継続的なCI運用の安定性向上を実現しています。

---

## ■Playwright CI設定

CI環境では、
安定実行を目的として
Playwright設定を切り替えています。

### ■CI環境

- retries有効化
- worker数制御
- traceはretry時のみ取得
- 失敗時解析を優先

### ■ローカル環境

- trace常時取得
- video常時取得
- デバッグ効率優先

```mermaid
flowchart LR

Local["Local Environment"]
CI["CI Environment"]

Local -->|"debug priority"| Trace["trace/video 常時取得"]

CI -->|"stability priority"| Retry["retry / worker制御"]
```

---

## ■retries設定

CI環境では、
一時的な環境依存失敗を考慮し、
retryを有効化しています。

目的：

- flaky test対策
- CI安定化
- 一時的失敗吸収

```ts
const isCI = !!process.env.CI;

export default defineConfig({

  retries: isCI ? 2 : 0,

  workers: isCI ? 2 : undefined,

  use: {
    trace: isCI
      ? 'on-first-retry'
      : 'on',

    video: isCI
      ? 'retain-on-failure'
      : 'on'
  }
});
```

---

## ■worker制御

CI環境では、
負荷分散および安定性確保のため、
worker数を制御しています。

---

## ■trace / video方針

traceおよびvideoは
ローカルとCIで取得方針を分離しています。

### ■CI

- trace：on-first-retry
- video：失敗時中心

### ■ローカル

- trace：常時
- video：常時

---

## ■設計思想

- CIとローカルの責務分離
- CI安定性優先
- デバッグ解析性向上
- flaky test抑制
- 継続的品質保証

---

## ■補足

CI構成は、
Playwright標準構成をベースに、
UIテスト・APIテストを統合した
E2Eテスト基盤として設計しています。

また、
MSWを利用することで、
Mock対象APIについては外部依存を排除し、
再現性の高いテスト実行を実現しています。