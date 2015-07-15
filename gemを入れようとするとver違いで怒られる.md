編集中(未解決)

# bundle installで怒られる
## 概要

以下の子達を入れようとすると怒られた
```
#問題児たち。バージョン注意！
gem 'therubyracer', '0.11.1'
gem 'libv8', '~> 3.11.8.13'
```

## 解決策

libv8
```
gem install libv8 -v '3.11.8.17' -- --with-system-v8
bundle config build.libv8 --with-system-v8
bundle install --path vendor/bundle
```


## 参考リンク
http://journal.sooey.com/233