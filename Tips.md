# src/components/Header.vue
左側のハンバーガーメニュー(v-navigation-drawer内)とヘッダー部分(v-app-bar内)<br>
GoogleAuth.vue(google認証)がcomponents,<google-auth />で表示させてる。
# src/components/GoogleAuth.vue
google認証機能<br>
created():user情報を操作しログイン状態をnullかそうでないかで判別　[firebase.auth().onAuthStateChanged()のドキュメント](https://firebase.google.com/docs/auth/web/manage-users?hl=ja) <br>
