# 開発時に起きた問題の記録

## DynamoDB の UpdateItemCommand における ConditionExpression の指定について

### 起きた問題

DynamoDB で項目を更新するために UpdateItemCommand を使用したときに、セキュリティのため、更新をする権限を持っているのかどうかを検証するために ConditionExpression で条件式を指定した際にエラーが発生しました。
その問題の解決過程について書いておきます。

発生したエラーコード

```text
The conditional request failed.
```

### 原因

このエラーコードは、指定した条件式が満たされなかった場合に発生するエラーでした。
つまりコードの実装は正しいけど、用意したテストデータが条件式を満たさないためにエラーが発生していたことが原因でした。

### 解決策

テストデータを修正して、条件式を満たすようにしたところ、エラーが解消されました。
条件式を満たさない場合は更新しないだけかと思っていたのでエラーの原因がわかりにくかったです。

> 公式ドキュメントにきちんと記載があったのでちゃんと読むべきでした、、、、、、

## DynamoDB の UserDogs テーブルへの PutCommand 時の The conditional request failed. エラー

### 起きた問題

UserDogs テーブルへデータを PutCommand で書き込む処理をするときに、The conditional request failed. エラーが発生しました。
