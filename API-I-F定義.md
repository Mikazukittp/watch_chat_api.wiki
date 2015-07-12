# I/F定義
## ①ユーザー登録API(POST)
### request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(String)|name|さらしー谷|日本語or英数字|
|(String)|gcm_id|aaaaaaaaaaaaa1111|token（現状長さ制限なし）|
### response
User{
id:1
name:さらしや
relation_id:null
gcm_id:aaaaaaaaaaaaa1111
created_at: "2015-07-11 08:22:57"
created_at: "2015-07-11 08:22:57"
updated_at: "2015-07-11 08:27:07">
}

## ②ユーザー解除API(GET)
###request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(Integer)|id|1|ユーザーID|
###response
httpヘッダーで200返却   
res_message:"解除に成功しました"

## ③メッセージAPI（POST）
###request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(Integer)|id|1|ユーザーID|
|(String)|message|こんにちは|相手に送るメッセージ|
###response
httpヘッダーで200返却   
res_message:"messageを送信しました"

## ④コネクションAPI（GET）
###request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(Integer)|id|1|ユーザーID|
###response
httpヘッダーで200返却   

|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(String)|name|まっつん|コネクション相手の名前|
httpヘッダーで404返却   
res_message:"現在接続できる相手はいません"

