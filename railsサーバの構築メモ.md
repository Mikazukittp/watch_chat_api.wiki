## railsサーバの構築メモ
何度も構築していて毎回ググるのもアホらしくなってきたので、備忘録的にコマンドを残します。


`$ sudo yum install git`

'$ sudo yum -y install gcc-c++ glibc-headers openssl-devel readline libyaml-devel readline-devel zlib zlib-devel libffi-devel libxml2 libxslt libxml2-devel libxslt-devel sqlite-devel'

`$ cd`
'$ git clone git://github.com/sstephenson/rbenv.git .rbenv'

'$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile'
'$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile'
'$ source ~/.bash_profile'