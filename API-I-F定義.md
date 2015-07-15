# I/F定義
## ①ユーザー登録API(POST)
### url
【POST】/api/v1/users/
### request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(String)|name|さらしー谷|日本語or英数字|
|(String)|gcm_id|aaaaaaaaaaaaa1111|token（現状長さ制限なし）|
|(String)|device_type|ios|apiの処理を振り分ける為のos|
### response
httpヘッダーで201返却 
User{
id:1
name:さらしや
relation_id:null
gcm_id:aaaaaaaaaaaaa1111
created_at: "2015-07-11 08:22:57"
created_at: "2015-07-11 08:22:57"
updated_at: "2015-07-11 08:27:07">
}

## ②ユーザー解除API(DELETE)
###url
【DELETE】/api/v1/connection/:id
###request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(Integer)|id|1|ユーザーID|
###response
httpヘッダーで203返却   
res_message:"解除に成功しました"
push_type:"delete"

## ③メッセージAPI（POST）
【POST】/api/v1/messages
###request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(Integer)|sender_id|1|送信者のID|
|(String)|contet|こんにちは|相手に送るメッセージ|

例：{
    "sender_id": 1,
    "content": "やっほー"
}

###response
Message message   
push_type:"massage"

## ④コネクションAPI（GET）
【GET】/api/v1/connection/:id
###request
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(Integer)|id|1|ユーザーID|
###response
httpヘッダーで200返却   
※connection相手のuserオブジェクトを返却
User{
id:2
name:まつやま
relation_id:null
gcm_id:aaaaaaaaaaaaa1111
created_at: "2015-07-11 08:22:57"
created_at: "2015-07-11 08:22:57"
updated_at: "2015-07-11 08:27:07">
}
push_type:"connect"