## railsサーバの構築メモ
何度も構築していて毎回ググるのもアホらしくなってきたので、備忘録的にコマンドを残します。
思考停止して以下のコマンドを叩いていくと30分くらいでrailsが動きます。

### gitのインストール
    $ sudo yum install git

### もろもろrailsやrubyに必要なやつら
    $ sudo yum -y install gcc-c++ glibc-headers openssl-devel readline libyaml-devel readline-devel zlib zlib-devel libffi-devel libxml2 libxslt libxml2-devel libxslt-devel sqlite-devel

### rbenvのインストール
    $ git clone git://github.com/sstephenson/rbenv.git ~/.rbenv
    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
    $ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
    $ source ~/.bash_profile

この辺でpathを通してあげている

    $ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

あくまでもrbenvはrubyのバージョンを切り替えるツール、このruby-buildっていうライブラリを使って初めてインストールとかできるようになる

### rubyのインストール

    $ rbenv install #{お好きなバージョンをどうぞ}
    $ rbenv global #{お好きなバージョンをどうぞ}

使うバージョンを指定する

ここまででrubyのインストールは終わり

### いよいよrailsの構築

    $ sudo chown -R #{ユーザー名} /var/

パーミッション周りがめんどいのでえいやっとやってしまう（よくない）

    $ mkdir /var/www
    $ mkdir /var/www/html
    $ cd /var/www/html
    $ git clone #{プロジェクトのリポジトリを指定}
    $ cd #{プロジェクトのディレクトリ名}
    $ gem install bundler
    $ bundle install --path vendor/bundle

railsもbundlerで管理したいからgem install railsはやらない

    $ RAILS_ENV=production bundle exec rake db:migrate

本番環境用のDBをつくってる

### アパッチのインストール

    $ gem install passenger
    $ sudo chmod o+x "/home/#{ユーザ名}"
    $ sudo yum install libcurl-devel httpd httpd-devel apr-devel apr-util-devel
passenger-install-apache2-moduleのインストールに必要

    $ passenger-install-apache2-module

※もし低スペックのイメージを使用している場合はメモリ足りない方swap領域作ってね、的なことを言われるのでその場合は従う

    $ sudo dd if=/dev/zero of=/swap bs=1M count=1024
    $ sudo mkswap /swap
    $ sudo swapon /swap


途中でhttp.confにこれを書いてね、的なことを言われるので従う
    $ sudo vim /etc/httpd/conf/gttp.conf

    <IfModule mod_passenger.c>
       PassengerRoot /home/mikazuki_ttp_gmail_com/.rbenv/versions/2.1.1/lib/ruby/gems/2.1.0/gems/passenger-5.0.13
       PassengerDefaultRuby /home/mikazuki_ttp_gmail_com/.rbenv/versions/2.1.1/bin/ruby
    </IfModule>


    <VirtualHost *:80>
      ServerName 130.211.240.192
      # !!! Be sure to point DocumentRoot to 'public'!
      DocumentRoot /var/www_html/watch_chat_api/public    
      <Directory /var/www_html/watch_chat_api/public>
         # This relaxes Apache security settings.
         AllowOverride all
         # MultiViews must be turned off.
         Options -MultiViews
         # Uncomment this if you're on Apache >= 2.4:
         #Require all granted
      </Directory>
    </VirtualHost>

※GCEのCentosだとSErinuxが云々でpassenger.soがapacheから見られない（権限設定してもダメ）なので以下を実行
    $ sudo setenforce 0

    $ vim config/secret.yml
んでハッシュ化された文字列をproductionのところに書いてやる

    $ sudo service httpd restart

めでたし！