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
