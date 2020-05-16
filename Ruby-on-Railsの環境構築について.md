## Railsの環境構築
### 使用する環境
- MacBookPro もしくは MacBookAir
- MacOS Mojave 10.14.6

## Rubyのインストール 
1. rbenvをインストール  
```
$ brew install rbenv  
$ brew install ruby-build
```  

2. .zshrcに以下の2つを追記する  
```
export PATH="~/.rbenv/shims:/usr/local/bin:$PATH"
eval "$(rbenv init -)" 
```

3. バージョンの変更  
```
$ rbenv install 2.6.3 (rbenv install -lで2.6.3があることを確認)
$ rbenv global 2.6.3  
$ rbenv rehash   
$ ruby -v  
```
最新のVersionは**ruby 2.6.3**になっていることを確認  

## bundlerのインストール   
```
$ gem install bundler  
$ gem update bundler  
$ bundle -v
```  
最新のVersionは**2.0.2**になっていることを確認  

## yarnのインストール  
`$ brew install yarn`  
.zshrcに以下の1つを追記  
`export PATH="$HOME/.yarn/bin:$PATH"` 

## Railsのインストール  
1. Railsをインストールするので適当にディレクトリを作成して移動したら以下のコマンドを実行  
`$ bundle init`  
2. Gemfileができるので好きなエディタで開いて`# gem "rails"`の#を消して、さらに`gem "rails","~>5"`に変更するとRails5の最新がインストールされる.     
```
$ bundle install --path=vendor/bundle  
$ bundle exec rails new product_name
``` 
  
3. ライブラリのインストールとアプリケーションの起動 (product_nameのディレクトリに移動する) 
```
$ bundle install --path=vendor/bundle  
$ bundle exec rails s
```  
http://localhost:3000/ にアクセスして表示された成功 

***
**bundlerインストールでエラーになったら**  
`$ sudo open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg` を実行して再度インストールするとできるかも。  ~(あまり自信はない)~