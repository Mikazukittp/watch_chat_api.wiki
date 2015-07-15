# Table定義
##UserTable
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|(Integer)|id|1|デフォルトで割り振られる一意なid|
|(String)|name|sarashiyaさらし|日本語or英数字|
|(String)|gcm_id|axaxaxaxax|native側で発行するtokenの値|
|(Integer)|relation_id|2|現在connectionが貼られているid|
|(String)|device_type|ios|apiの処理を振り分ける為に利用するos識別値|
|(Datetime)|created_at|"2015-07-11 08:22:57"|timestampの値|
|(Datetime)|updated_at|"2015-07-11 08:27:07"|timestampの値|
