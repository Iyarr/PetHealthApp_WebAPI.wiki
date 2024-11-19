# ユースケース

Android アプリにおける WebAPI のユースケースごとの処理を記述する

## ログイン画面

### ログイン処理

Firebase Authentications でメールアドレスとパスワードを検証し、トークンを発行する
(API へのアクセスは無い)

- 入力: メールアドレス、パスワード
- 出力: 認証トークン、ユーザー情報

## アカウント作成画面

### アカウント作成

Firebase Authentications で新しいユーザーアカウントを作成する
(API へのアクセスは無い)

- 入力:  ユーザー名、メールアドレス、パスワード
- 出力:  特になし

## アカウント情報画面

### アカウント情報取得

ユーザーのアカウント情報を取得する
(API へのアクセスは無い)

- 入力:  認証トークン
- 出力:  ユーザー情報

### アカウント情報更新

ユーザーのアカウント情報を更新する
(API へのアクセスは無い)

- 入力:  認証トークン、新しいユーザー情報
- 出力:  更新結果

## ホーム画面

### 健康データ取得

わんちゃんの健康データを取得する

- 入力:  認証トークン、わんちゃん ID
- 出力:  健康データ

### 健康データ登録

わんちゃんの健康データを登録する

- 入力:  認証トークン、わんちゃん ID、健康データ
- 出力:  登録結果

## わんちゃん一覧画面

### わんちゃん一覧取得

作成したユーザーまたはアクセス権限をもらった全てのワンちゃんの一覧を取得する
API: [GET /dog](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#get-dogid)

- 入力:  認証トークン
- 出力:  ワンちゃん一覧

## わんちゃん情報編集画面

### わんちゃん情報取得

自分が登録したわんちゃんの情報を取得する
API: [GET /dog/:id](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#get-dogid)

- 入力:  認証トークン、わんちゃん ID
- 出力:  わんちゃん情報

### わんちゃん情報更新

自分が登録したわんちゃんの情報を更新する
API: [PUT /dog](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#put-dogid)

- 入力:  認証トークン、わんちゃん ID、新しいわんちゃん情報
- 出力:  更新結果

### わんちゃん情報削除

既存のわんちゃんの情報を削除する
共有設定も削除する
API: [DELETE /dog/:id](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#delete-dogid)

- 入力:  認証トークン、わんちゃん ID
- 出力:  削除結果

## 健康データ閲覧画面

### 健康データ履歴取得

作成したユーザーまたはアクセス権限をもらったわんちゃんの健康データの履歴を取得する

- 入力:  認証トークン、わんちゃん ID、日付データ
- 出力:  健康データ履歴

### 健康データ更新

作成したユーザーまたはアクセス権限をもらったわんちゃんの健康データを更新する

- 入力:  認証トークン、わんちゃん ID、健康データ ID、新しい健康データ、日付データ
- 出力:  更新結果

## 健康データ入力画面

### 健康データ登録

作成したユーザーまたはアクセス権限をもらったわんちゃんの健康データを登録する

- 入力:  認証トークン、 わんちゃん ID、健康データ、日付データ
- 出力:  登録結果

## わんちゃん情報入力画面

### わんちゃん情報登録

新しいわんちゃんの基本情報を登録する
API: [POST /dog](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#post-dog)

- 入力:  認証トークン、わんちゃん ID、名前、性別、体重、写真データ
- 出力:  登録結果

## 共有設定画面

### 共有設定登録

わんちゃんの情報を共有するユーザーを登録する
API: [POST /userdog](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#post-userdog)

- 入力: 認証トークン、わんちゃん ID
- 出力: 共有設定結果

### 共有設定取得

わんちゃんの情報を共有しているユーザーの一覧を表示する
API: [GET /userdogs/:dog_id](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#get-userdogsdog_id)

- 入力: 認証トークン、わんちゃん ID
- 出力: 共有設定情報

### 共有設定削除

わんちゃんの情報を共有していたユーザーを削除する
API: [DELETE /userdog/:dog_id/:uid](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#delete-userdogdog_iduid)

- 入力: 認証トークン、わんちゃん ID、共有先 UID
- 出力: 送信結果

## 通知画面

### 通知一覧取得

機能:  わんちゃんの健康状態に関する通知の一覧を取得する
通知の詳細にはわんちゃんの共有するための招待を表示させる
API: [GET /notice](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#get-notice)

- 入力: 認証トークン
- 出力:  通知詳細情報一覧

## 通知詳細画面

### 共有設定

わんちゃんの共有するための招待を承認するかどうかを送信する
API: [PUT /userdogs](https://github.com/Iyarr/PetHealthApp_WebAPI/wiki/API#put-userdogs)

- 入力: 認証トークン、わんちゃん ID、所有者の UID
- 出力:  更新結果

## データ管理上の制約

**わんちゃん情報編集画面**、**共有設定画面**は所有者のみが遷移できる
**健康データ閲覧画面**、**健康データ入力画面**は所有者と共有者が遷移できる
