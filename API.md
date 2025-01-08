# API 設計

## パスの表記方法

- **:{パラメータ名}**: パラメータの値を指定する
- **{パス名}**: パス名をそのまま指定する

## 留意事項

- User ID は、Firebase Authentication の UID を使用する
- Firebase Authentication の UID は Token をデコードして取得する

## dog

- アクセス権限があるリクエストなのかどうかを随時検証する
- POST メソッドではレスポンスに作成されたリソースの ID を返す

### GET /dog/:id

ユーザーが所有するわんちゃんの情報を取得する

**リクエスト**：特になし

**レスポンス**:200

```json
{
  "message": "OK",
  "data": {
    "dog": {
      "id": "1",
      "name": "Pochi",
      "genderId": "0",
      "sizeId": "2",
      "hostUid": "user_id"
    }
  }
}
```

### GET /dog

自身のアクセス権限のあるわんちゃんの情報をすべて取得する

**リクエスト**：特になし

**レスポンス**:200

```json
{
  "message": "OK",
  "data": {
    "dogs": [
      {
        "name": "Pochi",
        "genderId": "0",
        "sizeId": "1",
        "hostUid": "user_id"
      },
      {
        "name": "Taro",
        "genderId": "1",
        "sizeId": "2",
        "hostUid": "user_id"
      }
    ]
  }
}
```

### POST /dog

わんちゃんを登録する

**リクエスト**:

```json
{
  "name": "Pochi",
  "genderId": "male",
  "sizeId": "small"
}
```

**レスポンス**:201

```json
{
  "message": "Created",
  "data": {
    "id": "1"
  }
}
```

### PUT /dog/:id

ユーザーが所有するわんちゃんの情報を更新する

**リクエスト**:

```json
{
  "name": "Pochi",
  "genderId": "1",
  "sizeId": "1"
}
```

**レスポンス**:200

```json
{
  "message": "OK"
}
```

### DELETE /dog/:id

ユーザーが所有するわんちゃんを削除する
UserDogs から関連するデータを削除する

**リクエスト**：特になし

**レスポンス**:200

```json
{
  "message": "OK"
}
```

## user

### GET /user/dogs

自ユーザーがアクセスできるわんちゃんの一覧を取得する

**リクエスト**：特になし

**レスポンス**:200

```json
{
  "message": "OK",
  "data": {
    "dogs": [
      {
        "id": "1",
        "name": "Pochi",
        "genderId": "0",
        "sizeId": "2"
      },
      {
        "id": "2",
        "name": "Taro",
        "genderId": "1",
        "sizeId": "0"
      }
    ]
  }
}
```

### GET /user/notifi

自ユーザーの通知一覧を取得する

**リクエスト**:

**レスポンス**:

```json
{
  "message": "OK",
  "data": {
    "notifi": []
  }
}
```

## UserDogs

自ユーザーの所有しているわんちゃんのアクセス権限、日記の編集権限を与えるための共有設定を管理する

### POST /userdog

ほかのユーザーにわんちゃんの招待を登録する
共有先ユーザーの通知情報を登録する

**リクエスト**:

```json
{
  "uid": "user_id",
  "dogId": "1"
}
```

**レスポンス**:201

```json
{
  "message": "Created"
}
```

### GET /userdogs/users/:dog_id

わんちゃんの共有先ユーザーの一覧を取得する

**リクエスト**:

**レスポンス**:200

```json
{
  "message": "OK",
  "data": {
    "users": ["user_id1", "user_id2"]
  }
}
```

### PUT /userdogs/dog/:id/:uid

他ユーザーからくる共有招待の返答を送信する
関連する通知、共有の招待は削除する

**リクエスト**:

```json
{
  "is_accepted": true
}
```

**レスポンス**:200

```json
{
  "message": "OK"
}
```

### DELETE /userdog/:dog_id/:uid

わんちゃんの共有設定を削除する

**リクエスト**:特になし

**レスポンス**:200

```json
{
  "message": "OK"
}
```

## Diaries

item: 日記の記入項目
option: 日記の記入項目ごとの選択肢

### GET /diaries

**リクエスト**:

**レスポンス**:200

```json
{
  "message": "OK",
  "data": {
    "date": "2021-01-01",
    "dogId": 1,
    "diaries": [
      {
        "itemId": 1,
        "optionId": 1
      },
      {
        "itemId": 2,
        "optionId": 3
      },
      ...
    ]
  }
}
```

### GET /diaries/dog/:dogId/month/:year/:month

**リクエスト**:

**レスポンス**:200

```json
{
  "message": "OK",
  "data": {
    "dogId": 1,
    "diaries": [
      {
        "date": "2021-01-01",
        "items": [
          {
            "itemId": 1,
            "optionId": 1
          },
          {
            "itemId": 2,
            "optionId": 3
          },
          ...
        ]
      },
      {
        "date": "2021-01-02",
        "diaries": [
          {
            "itemId": 1,
            "optionId": 1
          },
          {
            "itemId": 2,
            "optionId": 3
          },
          ...
        ]
      }
    ]
  }
}
```

### POST /diary/dog/:dogId/date/:date

**リクエスト**:

```json
{
  "date": "2021-01-01",
  "dogId": "2",
  "memo": "メモ",
  "diaries": [
    {
      "itemId": "0",
      "optionId": "0",
    }
    ,
    {
      "itemId": "1",
      "optionId": "2",
    }
    ,
    {
      "itemId": "2",
      "optionId": "1",
    }
    ...
  ]
}
```

**レスポンス**:201

```json
{
  "message": "Created"
}
```

### PUT /diary/dog/:dogId/date/:date

**リクエスト**:

```json
{
  "memo?": "メモ",
  "diaries?": [
    {
      "itemId": "0",
      "optionId": "2",
    }
    ,
    {
      "itemId": "2",
      "optionId": "3",
    }
    ...
  ]
}
```

**レスポンス**:200

```json
{
  "message": "OK"
}
```

### DELETE /diary/dog/:dogId/date/:date

**リクエスト**:

**レスポンス**:200

```json
{
  "message": "OK"
}
```

## ステータスコードリスト

- **200 OK**: 正常に処理されました
- **201 Created**: 正常に作成されました
- **204 No Content**: 特に変更はありません
- **400 Bad Request**: リクエストが不正です
- **401 Unauthorized**: 認証が必要です
- **403 Forbidden**: アクセスが禁止されています
- **404 Not Found**: 指定されたデータが見つかりませんでした
- **409 Conflict**: 競合が発生しました

## API 呼びだし時の URL

- **URL**: {url}:{port}/{apiPath}

## **リクエスト**ヘッダー

```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer {token}"
}
```

## 備考

- サーバーではリクエストのパラメータ、ボディのデータ型は自動的に String 型に変換される
