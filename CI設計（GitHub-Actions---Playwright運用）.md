# CI設計（GitHub Actions Playwright運用）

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
- テスト種別ごとのPlaywright実行

実行対象：

- UI Tests
  - Chromium
  - Firefox
  - WebKit

- API Tests
  - Chromium

- Visual Tests
  - Chromium

```mermaid
flowchart TD

Push["Push / Pull Request"]

Actions["GitHub Actions"]

Setup["Environment Setup"]


UI["UI Tests<br/>Chromium / Firefox / WebKit"]

API["API Tests<br/>Chromium"]

Visual["Visual Tests<br/>Chromium"]


Report["Test Result"]


Push --> Actions

Actions --> Setup

Setup --> UI
Setup --> API
Setup --> Visual

UI --> Report
API --> Report
Visual --> Report

```

---

## ■CI実行最適化

CI実行環境の構築時間削減および
安定したテスト実行を目的として、
キャッシュ戦略を導入しています。

対象：

- npm依存パッケージキャッシュ
- Playwrightブラウザキャッシュ

npm依存パッケージについては、
GitHub ActionsのNode.jsセットアップ時に
npmキャッシュを利用しています。

また、Playwrightブラウザについては、
GitHub Actionsのキャッシュ機能を利用し、
ブラウザバイナリを再利用する構成としています。

初回CI実行時にキャッシュを生成し、
2回目以降の実行では既存キャッシュを利用することで、
依存関係およびブラウザ環境の再取得を削減しています。

これにより、
テスト実行前の環境構築時間を短縮し、
継続的なCI運用の安定性向上を実現しています。

---

## ■Slack通知連携

CI実行結果をSlackへ通知する仕組みを導入しています。

GitHub Actionsの実行完了後、
UI / API / Visual Testsの結果を集約し、
Slackへ1件の通知として送信します。

これにより、CI実行結果をリアルタイムに確認でき、
テスト失敗時の早期検知および原因調査開始までの時間短縮を実現しています。

---

## ■通知構成

通知処理はGitHub Actionsのnotify Jobで実装しています。

構成：

GitHub Actions

↓

Test Jobs
- UI Tests
- API Tests
- Visual Tests

↓

notify Job

↓

Slack Incoming Webhook

↓

Slack Channel
(#github-actions)

---

## ■Secret管理

Slack Webhook URLはGitHub Actions Secretとして管理しています。

GitHub Actions Secret名：

- SLACK_WEBHOOK_URL

WorkflowではSecret経由で参照し、
Webhook URL自体は直接記載しない構成としています。

これにより、認証情報をリポジトリ内に保持せず、
安全にSlack通知を実行できる構成としています。

---

## ■Playwright CI設定

CI環境では、
安定実行を目的として
Playwright設定を切り替えています。

CI環境は安定性・失敗時の解析情報取得を優先し、
ローカル環境はデバッグ効率を優先する、という方針で
以下の3項目を環境ごとに切り替えています。

| 設定項目 | CI環境 | ローカル環境 | 理由 |
|---|---|---|---|
| retries | 2回 | 0回 | 一時的な失敗（flaky test）を吸収し、CI結果の信頼性を確保するため |
| workers | 固定数 | 環境依存（標準設定） | CI環境はリソースが固定のため、過剰な並列実行によるリソース競合・不安定化を防止するため |
| trace | 失敗時のみ保持 | 常時取得 | CIは成果物容量と実行時間を優先し、ローカルは調査のしやすさを優先するため |
| video | 失敗時のみ保持 | 常時取得 | traceと同様の理由 |

```mermaid
flowchart LR

Local["Local Environment"]
CI["CI Environment"]

Local -->|"debug priority"| Trace["trace/video 常時取得"]

CI -->|"stability priority"| Retry["retry / worker制御"]
```

以下はPlaywright Configにおける設定例です。

```ts
const isCI = !!process.env.CI;

export default defineConfig({

  retries: isCI ? 2 : 0,

  workers: isCI ? 2 : undefined,

  use: {

    trace: isCI
      ? 'retain-on-failure'
      : 'on',

    video: isCI
      ? 'retain-on-failure'
      : 'on',

  }

});
```

---

## ■設計思想

- CIとローカルの責務分離
- CI安定性優先
- デバッグ解析性向上
- flaky test抑制
- 継続的品質保証

---

## ■関連ページ

### ■親ページ

- [[CI   テスト設計]]

### ■関連設計

- [[MSW（Mock Service Worker）構成設計]]

---

## ■補足

CI構成は、
Playwright標準構成をベースに、
UIテスト・APIテストを統合した
E2Eテスト基盤として設計しています。

また、
[[MSW（Mock Service Worker）構成設計]] を利用することで、
Mock対象APIについては外部依存を排除し、
再現性の高いテスト実行を実現しています。