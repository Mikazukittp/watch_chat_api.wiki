## railsサーバの構築メモ
何度も構築していて毎回ググるのもアホらしくなってきたので、備忘録的にコマンドを残します。


`$ sudo yum install git`

`$ sudo yum -y install gcc-c++ glibc-headers openssl-devel readline libyaml-devel readline-devel zlib zlib-devel libffi-devel libxml2 libxslt libxml2-devel libxslt-devel sqlite-devel`

`$ cd`

`$ git clone git://github.com/sstephenson/rbenv.git .rbenv`

`$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile`

`$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`

`$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build`

`$ rbenv install #{お好きなバージョンをどうぞ}`

`$ rbenv global #{お好きなバージョンをどうぞ}`

ここまででrubyのインストールは終わり

`$ sudo chown -R #{ユーザー名} /var/`

`$ mkdir /var/www`

`$ mkdir /var/www/html`

`$ cd /var/www/html`

`$ git clone #{プロジェクトのリポジトリを指定}`

`$ cd #{プロジェクトのディレクトリ名}`

`$ gem install bundler`

`$ bundle install --path vendor/bundle`

`$ RAILS_ENV=production bundle exec rake db:migrate`

`$ gem install passenger`

