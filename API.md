# API 設計

## 留意事項

- User ID は、Firebase Authentication の UID を使用する
- Firebase Authentication の UID は Token をデコードして取得する

## user

### GET /user

リクエスト：特になし

レスポンス:200

```json
{
  "id": "alice#0000",
  "name": "Alice",
  "email": "alice@google.com"
}
```

### POST /user

リクエスト:

```json
{
  "id": "alice#0000",
  "name": "Alice",
  "email": "alice@google.com"
}
```

レスポンス:201

### PUT /user

リクエスト:

```json
{
  "name": "alice#0001",
  "email": "Alice"
}
```

レスポンス:200

### DELETE /user

リクエスト：特になし

レスポンス:200

## dog

### GET /dog/:id

リクエスト：特になし

レスポンス:200

```json
{
  "id": "1",
  "name": "Pochi",
  "gender": "male",
  "size": "small",
  "hostId": "user_id"
}
```

### POST /dog

リクエスト:

```json
{
  "id": "1",
  "name": "Pochi",
  "gender": "male",
  "size": "small",
  "hostId": "user_id"
}
```

レスポンス:201

### PUT /dog/:id

リクエスト:

```json
{
  "name": "Pochi",
  "gender": "male",
  "size": "small",
  "hostId": "user_id"
}
```

レスポンス:200

### DELETE /dog/:id

リクエスト：特になし

レスポンス:200

## UserDogs

### POST /userdog

リクエスト:

```json
{
  "dogId": "dog_id"
}
```

レスポンス:201

### GET /userdogs

アクセスを許可された犬の一覧の情報を取得する

リクエスト：特になし

レスポンス:200

```json
{
  "dogs": [
    {
      "name": "Pochi",
      "gender": "male",
      "size": "small",
      "hostId": "user_id"
    },
    {
      "name": "Taro",
      "gender": "female",
      "size": "large",
      "hostId": "user_id"
    }
  ]
}
```

### DELETE /userdog/:id

リクエスト：特になし

レスポンス:200

## ステータスコードリスト

- **200 OK**: 正常に処理されました
- **201 Created**: 正常に作成されました
- **400 Bad Request**: リクエストが不正です
- **401 Unauthorized**: 認証が必要です
- **403 Forbidden**: アクセスが禁止されています
- **404 Not Found**: 指定されたデータが見つかりませんでした
- **409 Conflict**: 競合が発生しました

## リクエストヘッダー

- **Content-Type**: application/json
- **Authorization**: Bearer {token}

## レスポンスヘッダー

- **Content-Type**: application/json
