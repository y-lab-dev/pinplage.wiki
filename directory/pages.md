## pagesディレクトリの共通事項

- デザインはVuetifyを用いてVuetifyのコンポーネントを適切にレイアウトしている。
- return文からそのファイル内で用いる変数を把握する。
- 


## index.vue, resetPassWord.vue

ログインした時に最初に機能するファイル。nuxtのmiddleware機能を用いてautoLogin関数を実行する。

## login.vue

- loginページに遷移時にcreated()からcookieからパラメータを入手
- firebaseAuthenticationを用いて認証を管理 [firebaseAuthentication](https://firebase.google.com/docs/auth?hl=ja)
- dispatch

## placesStore



