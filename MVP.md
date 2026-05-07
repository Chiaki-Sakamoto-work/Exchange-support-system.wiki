# 🚀 MVP 機能定義書

> **Project Goal**: 福利厚生の利用率を向上させ、社員同士の交流ハードルを下げる。

---

### 1. $\color{seagreen}{ルーム管理 (Room Management)}$
交流の場をホストする中核機能です。

* **基本属性（必須）**
    - **タイトル**: 開催趣旨
    - **開催日程**: $\color{red}{過去日は設定不可}$
    - **定員上限**: 現在の参加人数未満への変更不可
    - **参加条件**: $\color{orange}{新卒・中途1名以上}$ の必須フラグ
    - **タグ**: 話題、料理ジャンル、雰囲気
* **ライフサイクル**
    - **自動削除**: 会食予定日の翌日 $\color{red}{0:00}$ に自動クリーンアップ
    - **作成・編集**: ホストのみ可

---

### 2. $\color{seagreen}{ユーザー・プロフィール (User, Profile)}$
* **認証**: ID/PWログイン、所属部署の登録
* **属性区分**
    - 新卒・中途 (入社1年未満)
    - $\color{gray}{既存社員}$
* **ステータス**: 今月の福利厚生制度の利用回数を可視化

---

### 3. $\color{seagreen}{ルームアクション (Room Actions)}$
* **参加・退室**: ユーザーによる自由なエントリーと離脱
* **権限委譲**: ホスト退室時、残りの参加者からランダムに1名を新ホストに選出
    - ※参加者が0名になったルームは自動削除

---

### 4. $\color{royalblue}{コミュニケーション・外部連携}$
* **Chat**: `WebSocket` を利用したルーム内リアルタイムチャット
* **Maps**: `Google Maps API` 連携による店舗情報表示・ルート確認

---

### 📋 開発優先度 (Priority)
- $\color{seagreen}{\text{High}}$ : ルーム作成/参加、ホスト委譲ロジック
- $\color{royalblue}{\text{Medium}}$ : チャット、属性フィルタ
- $\color{gray}{\text{Low}}$ : マップ連携、プロフィールの詳細項目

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