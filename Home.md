# PetHealthApp_WebAPI

## ファイル構成

```bash
.
├── README.md
├── dist/
├── node_modules/
├── src/
│   ├── controllers/
│   │   └── user.ts
│   ├── middle/
│   │   └── auth.ts
│   ├── models/
│   │   ├── allowuser.ts
│   │   ├── dog.ts
│   │   ├── model.ts
│   │   └── user.ts
│   ├── routes/
│   │    └── user.ts
│   ├── test/
│   │   ├── dog.ts
│   │   └── user.ts
│   ├── utils/
│   │   ├── dynamodb.ts
│   │   ├── env.ts
│   │   └── firebase.ts
│   ├── app.ts
│   └── type.ts
│
├── .gitignore
├── .sh
├── dockerfile
├── package.json
├── package-lock.json
└── tsconfig.json
```

### routes

API のエンドポイントを定義する場所
パスごとにファイルを分ける

### controllers

API のエンドポイントに対して処理を行う場所
routes に対応するファイルを作成する

### models

データベースのテーブルへの操作を行う場所
データベースのテーブルごとにファイルを分ける

### middle

Node.js のミドルウェアを定義する場所
API のエンドポイントに対して認証を行う

### test

テストコードを書く場所

### utils

共通で使用する関数や、エンティティを定義する場所

## 使用できるコマンド

- サーバーの起動

```bash
  npm start
```

- コードのビルド(JavaScript に変換)

```bash
  npm run build
```

- コードのテスト

```bash
npm test
```
