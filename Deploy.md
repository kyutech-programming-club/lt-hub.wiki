# デプロイ
firebase-hostingを使用  
https://firebase.google.com/docs/hosting?hl=ja

# 手順

## 初回
```
npm install -g firebase-tools
firebase login
firebase init
```

<img src='https://github.com/kyutech-programming-club/lt-hub/wiki/image/firebase-hosting.png' height='300'/>  

distがミソ

## それ以降
```
npm run build    // distディレクトリが生成される
firebase deploy
```
（CI/CD整備してほしい）