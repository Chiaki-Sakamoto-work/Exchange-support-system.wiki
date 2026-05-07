# 🚀 MVP 機能定義書 (MVP Feature Specifications)

> [!TIP]
> **プロジェクトの目的**: 福利厚生の利用率向上と、社員間の心理的ハードルを下げた交流の創出。

---

## 🏠 1. $\color{royalblue}{ルーム管理 (Room Management)}$
交流の場を作成・管理するためのコア機能です。

### 📋 基本属性（必須項目）
| 項目 | 内容 | 備考 |
| :--- | :--- | :--- |
| **タイトル** | 開催の趣旨 | 例：「〇〇部署ランチ」 |
| **開催日程** | 会食を行う日付 | $\color{red}{過去の日付は設定不可}$ |
| **定員設定** | 参加人数の上限 | 現在の人数未満への変更不可 |
| **参加条件** | $\color{orange}{新卒・中途が1人以上}$ | 必須フラグの有無 |
| **タグ** | 話題、料理、雰囲気 | 検索フィルタに使用 |

### 📝 詳細情報（任意項目）
* ⏰ **時間**: 具体的な開始・終了時間
* 📍 **飲食店情報**: `Google Maps API` 連携

### ⏳ ライフサイクル
> [!IMPORTANT]
> **自動削除**: 会食予定日の翌日（$\color{red}{0:00}$）にシステムが自動的に削除します。

---

## 👤 2. $\color{seagreen}{ユーザー・プロフィール (User & Profile)}$
### 📄 プロフィール項目
* **属性区分**: 
  * $\color{lightseagreen}{[新卒]}$ / $\color{dodgerblue}{[中途]}$ (入社1年未満)
  * $\color{gray}{[既存社員]}$
* **ステータス**: $\color{mediumpurple}{今月の制度利用有無}$（可視化）

---

## ⚡ 3. $\color{orange}{ルームアクション (Room Actions)}$
* **参加・退室**: ユーザーは自由に入退室可能。
* **権限委譲**: ホスト退室時、参加者から$\color{deeppink}{ランダムに1名}$へホスト権限を自動委譲。
* **ルーム削除**: 参加者が0名になった時点で自動消滅。

---

## 💬 4. $\color{crimson}{コミュニケーション・外部連携}$
* **チャット**: `WebSocket` を使用したリアルタイム通信。
* **マップ**: `Google Maps API` による飲食店検索・ルート表示。

---

## 🛠️ 実装優先度ステータス
* $\color{green}{■\ High}$ : ルーム作成・参加ロジック、ホスト委譲
* $\color{blue}{■\ Medium}$ : リアルタイムチャット、属性フィルタ
* $\color{orange}{■\ Low}$ : Google Maps API連携（詳細）

|項目|内容|
|:--:|:--:|
|プロダクト名||
|プロダクト目的||
|使用技術|front<br>![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)<br>back<br>![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=for-the-badge&logo=ruby-on-rails&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Action Cable](https://img.shields.io/badge/Action_Cable-CC0000?style=for-the-badge&logo=ruby&logoColor=white)<br>infra<br>![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white) ![CloudFront](https://img.shields.io/badge/CloudFront-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)<br>CI/CD & Tools<br>![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white) ![RSpec](https://img.shields.io/badge/RSpec-CC0000?style=for-the-badge&logo=ruby&logoColor=white) ![Rubocop](https://img.shields.io/badge/Rubocop-000000?style=for-the-badge&logo=rubygems&logoColor=white)|
|開発環境|Docker Compose／READMEに手順記載|
|命名規則|Rails標準準拠、Rubocopで自動整形|
|テスト|RSpec＋GitHub ActionsでCI自動実行|
|ブランチ運用|GitHub Flow：main / feature/◯◯ / GitHub上でMerge|
|レビュー運用|実装者 ≠ レビュワー、Approveで実装者がマージ|
|タスク運用|GitHub Projects（期限、担当者、状態）、遅延タスクの見直し・相談ルールあり|
|通信ルール|![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)で随時相談、#reviewでレビュー依頼、定例あり|