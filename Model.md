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

- Dogs テーブル
- UserDogs テーブル
- Notifications テーブル

## Dogs

犬の情報を管理するテーブル

| Attribute Name | Key Type        | Type   | GSI         |
| -------------- | --------------- | ------ | ----------- |
| id             | PK              | Number | -           |
| name           | -               | String | -           |
| size           | -               | String | -           |
| gender         | -               | String | -           |
| hostUid        | PK(hostIdindex) | String | hostIdindex |
| createdAt      | -               | String | -           |
| updatedAt      | -               | String | -           |

## IDKeys

ID の列数を管理するテーブル

| Attribute Name | Key Type | Type   | GSI |
| -------------- | -------- | ------ | --- |
| tableName      | PK       | String | -   |
| length         | -        | Number | -   |

## UserDogs

ユーザーごとにアクセスを許可された犬の情報を管理するテーブル

| Attribute Name | Key Type          | Type   | GSI        |
| -------------- | ----------------- | ------ | ---------- |
| uid            | PK,PK(uidIndex)   | String | uidIndex   |
| dogId          | SK,PK(dogIdIndex) | Number | dogIdIndex |
| ownerUid       | -                 | String | -          |
| createdAt      | -                 | String | -          |
| isAccepted     | Boolean           | -      | -          |
| isAnswered     | Boolean           | -      | -          |

## Diaries

日記を管理するテーブル

| Attribute Name | Key Type          | Type     | GSI |
| -------------- | ----------------- | -------- | --- |
| dogId          | PK,PK(dogIdIndex) | Number   | -   |
| date           | SK                | String   | -   |
| memo           | -                 | String   | -   |
| createdUid     | -                 | String   | -   |
| itemIds        | -                 | Number[] | -   |

## DailyItems

日記の一日のなかで記入した項目を管理するテーブル

| Attribute Name | Key Type | Type   | GSI |
| -------------- | -------- | ------ | --- |
| id             | PK       | Number | -   |
| detailId       | SK       | Number | -   |
| optionId       | -        | Number | -   |

## DiaryItemDetails

日記の健康情報の記入内容を管理するテーブル

| Attribute Name | Key Type | Type   | GSI |
| -------------- | -------- | ------ | --- |
| id             | PK       | Number | -   |
| name           | -        | String | -   |

## DiaryItemOptions

日記の健康情報の選択肢を管理するテーブル

| Attribute Name | Key Type | Type   | GSI |
| -------------- | -------- | ------ | --- |
| id             | PK       | Number | -   |
| itemId         |          | Number | -   |
| name           | -        | String | -   |
| level          | -        | Number | -   |
