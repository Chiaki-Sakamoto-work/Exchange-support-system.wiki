# MVP 機能
## 主催者（ホスト）
**ルームを作る**
- 入力情報
  - 必須
    - ルームの参加者人数の上限
    - 新卒人数
    - 中途人数
    - 日付
  - 自由
    - 時間
    - 飲食店の場所・店名

**権限**
- 日付・時間、飲食店の場所・店名を編集
  - 現在より過去には設定不可
- ルームの参加者人数の上限、および新卒・中途などの参加条件を編集
  - 今の参加者状況でも可能な参加条件だけ設定可能
  - 例えば、もう3人がいるのに、2人設定は不可
- 参加者にホスト権限移動
  - 自分は普通の参加者で他人がホストになる
  - ルーム人数が２人以上から可能

## 参加者
**全員**
会員情報
- アカウントのログイン機能
  - id: ユーザー名
  - pw:
- 自分の情報を入力・編集する
  - 見られる
    - 必須
      - 名前
      - 部署 （どこまで書くのかは自由）
      - タッグ
      - 新卒・中途なのか （入社1年未満）
    - 自由
      - 趣味など
      - タッグ
      - アレルギー
      - 今月交流制度を使ったのか

## ルーム参加の流れ
- ルーム一覧を見る
  - 部屋の最大人数と現在の人数を見る
  - 日程・お店の情報を見れる
- ルームに参加する
- ルームから出る
  - ホストがルームから出る場合
    - ランダムに参加者の中で一人がホストになる
    - ホストのみだった場合
      - ルーム削除

## ルーム内での機能
- チャット機能
- 入ったルームの情報を見れる
  - 同じルームの他の参加者の情報を見れる
  - お店や日程情報

## SYSTEM 
- 会食完了後にルーム（自動？）削除
- 会食完了と判断する条件

## キックオフドキュメント

|項目|内容|
|:--:|:--:|
|プロダクト名||
|プロダクト目的||
|使用技術|front<br>![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white), ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black), ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white), ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)<br>back<br>![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=for-the-badge&logo=ruby-on-rails&logoColor=white), ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white), ![Action Cable](https://img.shields.io/badge/Action_Cable-CC0000?style=for-the-badge&logo=ruby&logoColor=white)<br>infra<br>![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white), ![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white), ![CloudFront](https://img.shields.io/badge/CloudFront-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)<br>CI/CD & Tools<br>![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white), ![RSpec](https://img.shields.io/badge/RSpec-CC0000?style=for-the-badge&logo=ruby&logoColor=white), ![Rubocop](https://img.shields.io/badge/Rubocop-000000?style=for-the-badge&logo=rubygems&logoColor=white)
|
|開発環境|Docker Compose／READMEに手順記載|
|命名規則|Rails標準準拠、Rubocopで自動整形|
|テスト|RSpec＋GitHub ActionsでCI自動実行|
|ブランチ運用|GitHub Flow：main / feature/◯◯ / GitHub上でMerge|
|レビュー運用|実装者 ≠ レビュワー、Approveで実装者がマージ|
|タスク運用|GitHub Projects（期限、担当者、状態）、遅延タスクの見直し・相談ルールあり|
|通信ルール|![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white), ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)で随時相談、#reviewでレビュー依頼、定例あり|