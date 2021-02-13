# API

## ユーザーアカウント
- GET /users/:id 🔐
  - ユーザー取得
- GET /users/me 🔐
  - ユーザー取得（自身）
- POST /users 🔐
  - ユーザー新規作成
- PATCH /users 🔐
  - ユーザー編集（自身）
- DELETE /users 🔐
  - ユーザー削除（自身）

## 授業作成
- GET /subjects
  - 教科の取得
- GET /categories?subjectID=12345678
  - 教科ごとの単元の取得
- GET /background_images
  - 背景画像とファイルGET用のURL
- GET /background_musics
  - BGMとファイルGET用のURL
- GET /graphics
  - 画像エントリとファイルGET用の署名URL
- POST /graphics 🔐
  - 画像エントリを作成し、ファイルPUT用の署名URL
- GET /voices
  - 声エントリとファイルGET用の署名URL
- POST /voices 🔐
  - 声エントリを作成し、ファイルPUT用の署名URL
- GET /avatars 🔐
  - アバターとファイルGET用の署名URL
- POST /avatars 🔐
  - アバターの新規作成
- POST /lessons 🔐
  - 授業の新規作成

## 授業編集
- GET /lessons/:id?for_authoring=true 🔐
  - 授業の取得
- POST /lessons/ 🔐
  - 授業の作成
- PUT /lessons/:id 🔐
  - 授業の更新
- DELETE /lessons/:id 🔐
  - 授業の削除
- GET /lessons/:id/materials 🔐
  - 授業素材の取得
- PUT /lessons/:id/materials 🔐
  - 授業素材の作成
- POST /lessons/:id/packs 🔐
  - 授業の公開

## 授業再生
- GET /lessons
  - 授業の検索
- GET /lessons/:id
  - 授業の取得
