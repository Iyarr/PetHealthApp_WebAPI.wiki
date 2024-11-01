# API 設計

## 留意事項

- User ID は、Firebase Authentication の UID を使用する
- Firebase Authentication の UID は Token をデコードして取得する

## dog

### GET /dog/:id

ユーザーが所有する犬の情報を取得する

**リクエスト**：特になし

**レスポンス**:200

```json
{
  "id": "1",
  "name": "Pochi",
  "gender": "male",
  "size": "small",
  "hostUid": "user_id"
}
```

### POST /dog

犬を登録する

**リクエスト**:

```json
{
  "id": "1",
  "name": "Pochi",
  "gender": "male",
  "size": "small"
}
```

**レスポンス**:201

### PUT /dog/:id

ユーザーが所有する犬の情報を更新する

**リクエスト**:

```json
{
  "name": "Pochi",
  "gender": "male",
  "size": "small"
}
```

**レスポンス**:200

### DELETE /dog/:id

ユーザーが所有する犬の情報を削除する

**リクエスト**：特になし

**レスポンス**:200

## UserDogs

### POST /userdog

ほかのユーザーに自分の所有する犬の情報を取得する権限を与える

**リクエスト**:

```json
{
  "uid": "user_id",
  "dogId": "dog_id"
}
```

**レスポンス**:201

### GET /userdogs

アクセスを許可された犬の情報の一覧を取得する

**リクエスト**：特になし

**レスポンス**:200

```json
{
  "dogs": [
    {
      "name": "Pochi",
      "gender": "male",
      "size": "small",
      "hostUid": "user_id"
    },
    {
      "name": "Taro",
      "gender": "female",
      "size": "large",
      "hostUid": "user_id"
    }
  ]
}
```

### DELETE /userdog/:id

自ユーザーが許可した犬のアクセス権限を削除する

**リクエスト**：特になし

**レスポンス**:200

## ステータスコードリスト

- **200 OK**: 正常に処理されました
- **201 Created**: 正常に作成されました
- **400 Bad Request**: **リクエスト**が不正です
- **401 Unauthorized**: 認証が必要です
- **403 Forbidden**: アクセスが禁止されています
- **404 Not Found**: 指定されたデータが見つかりませんでした
- **409 Conflict**: 競合が発生しました

## **リクエスト**ヘッダー

- **Content-Type**: application/json
- **Authorization**: Bearer {token}

## **レスポンス**ヘッダー

- **Content-Type**: application/json
