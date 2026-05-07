1. ルーム管理 (Room Management)
交流の場を作成・管理するためのコア機能です。

基本属性（必須項目）:

タイトル: 開催の趣旨（例：「〇〇部署ランチ」「新卒歓迎会」）

開催日程: 会食を行う日付

定員設定: 参加人数の上限

参加条件: 「新卒・中途が1人以上必須」かどうかのフラグ

タグ: 話題、料理ジャンル、雰囲気など

詳細情報（任意項目）:

時間: 具体的な開始・終了時間

飲食店情報: Google Maps API等と連携した位置・店名情報

ライフサイクル:

自動削除: 会食予定日の翌日（0:00）に自動的にアーカイブまたは削除

作成・編集・削除: ホスト権限を持つユーザーのみ実行可能。ただし、既に参加者がいる場合の定員変更には制約を設ける。

2. ユーザー・プロフィール (User & Profile)
参加者の属性を可視化し、安心感のあるマッチングを実現します。

認証・アカウント:

ID（ユーザー名）、パスワードによるログイン。

プロフィール項目:

部署名: 所属組織。

属性区分: 新卒 / 中途 / 既存社員（入社1年未満かどうかの判別）。

フリーテキスト: 趣味、アレルギー、自己紹介など。

ステータス管理:

今月の制度利用有無（利用率の計測・可視化用）。

3. ルームアクション (Room Actions)
参加・退室:

ユーザーは公開されているルームへ自由に参加・退室が可能。

ホストが退室する場合、他の参加者へランダムにホスト権限を委譲する。

検索・マッチング:

条件（日程、属性、タグ）に合致するルームの表示。

4. コミュニケーション・外部連携 (Communication & Integration)
リアルタイムチャット: WebSocketを用いた、ルーム内限定のメッセージ交換。

マップ連携: Map APIを呼び出し、飲食店情報の検索・表示およびルート確認をスムーズにする。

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