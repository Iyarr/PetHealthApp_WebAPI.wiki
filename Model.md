# モデルの実装方法

データベースの操作の処理をモデルで実装する

## モデルの設計

DB への操作をモデルで実装する

- **PK**: Primary Key
- **SK**: Sort Key(Range Key)
- **GSI**: Global Secondary Index

## モデルの実装

今回は AWS の DynamoDB を使用する
作成するテーブルは以下の通り

- Users テーブル(削除予定)
- Dogs テーブル
- UserDogs テーブル
- Notifications テーブル

## Users

ユーザー情報を管理するテーブル

| Attribute Name | Key Type | Type   | GSI |
| -------------- | -------- | ------ | --- |
| uid            | PK       | String | -   |
| name           | -        | String | -   |
| email          | -        | String | -   |
| password       | -        | String | -   |
| created_at     | -        | String | -   |
| updated_at     | -        | String | -   |

## Dogs

犬の情報を管理するテーブル

| Attribute Name | Key Type        | Type   | GSI         |
| -------------- | --------------- | ------ | ----------- |
| id             | PK              | String | -           |
| name           | -               | String | -           |
| size           | -               | String | -           |
| gender         | -               | String | -           |
| hostUid        | PK(hostIdindex) | String | hostIdindex |
| created_at     | -               | String | -           |
| updated_at     | -               | String | -           |

## UserDogs

ユーザーごとにアクセスを許可された犬の情報を管理するテーブル

| Attribute Name | Key Type          | Type   | GSI        |
| -------------- | ----------------- | ------ | ---------- |
| uid            | PK                | String | -          |
| dogId          | SK,PK(dogIdIndex) | String | dogIdIndex |
| ownerUid       | -                 | String | -          |
| created_at     | -                 | String | -          |

## Notifications

通知情報を管理するテーブル

| Attribute Name | Key Type | Type    | GSI |
| -------------- | -------- | ------- | --- |
| uid            | PK       | String  | -   |
| id             | SK       | String  | -   |
| title          | -        | String  | -   |
| message        | -        | String  | -   |
| created_at     | -        | String  | -   |
| is_read        | -        | Boolean | -   |
