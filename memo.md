# 課題メモ

## 仕様

## 実装

### パラメタ

#### 必須パラメタ
- scope(openid
- redirect_uri
- nonce
  - id_tokenを取得する際
  - Implicit Flow、Hybrid Flowの場合

#### promptパラメタ

### Errorレスポンス
- http://openid-foundation-japan.github.io/rfc6749.ja.html#token-errors
- http://openid-foundation-japan.github.io/rfc6749.ja.html#new-errors

#### AuthCode
- https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#AuthError
- https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#TokenErrorResponse

#### Implicit
- https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#ImplicitAuthError

#### Hybrid
- https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#HybridAuthError
- https://openid-foundation-japan.github.io/openid-connect-core-1_0.ja.html#HybridTokenErrorResponse

#### ResourceAccess
- http://openid-foundation-japan.github.io/rfc6749.ja.html#resource-errors

### IDトークン検証
https://techinfoofmicrosofttech.osscons.jp/index.php?OpenID%20Connect%20-%20ID%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3#cfcb18ec

### ユーザー情報エンドポイント
https://techinfoofmicrosofttech.osscons.jp/index.php?OpenID%20Connect%20-%20%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7%E3%82%AF%E3%83%AC%E3%83%BC%E3%83%A0%E9%96%A2%E9%80%A3#k1d9c845
