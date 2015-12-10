# 目的
モダンな開発手法・環境を使って実践的RubyWebアプリケーションを開発します
## 前提
[第１回の内容を履修済み](https://github.com/hiroshima-arc/hiroshima-arc.github.com/wiki/1-%E3%83%A2%E3%83%80%E3%83%B3%E3%81%AA%E9%96%8B%E7%99%BA%E6%89%8B%E6%B3%95%E3%83%BB%E7%92%B0%E5%A2%83%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E5%AE%9F%E8%B7%B5%E7%9A%84%E3%81%AAWeb%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E9%96%8B%E7%99%BA%E3%82%92%E5%AD%A6%E3%81%B6)
## 開発環境セットアップ

1. [クラウドIDEにログインする](https://c9.io/)

    ![2015002-01](images/2015002-01.png)

1. デスクトップ環境を作成する

    ![2015002-02](images/2015002-02.png)

    利用するレポジトリは[RubyWebアプリケーション開発](https://github.com/hiroshima-arc/ruby-webapp)

    ![2015002-03](images/2015002-03.png)
    
1. Rubyアプリケーションのセットアップを実行する
    
    コンソールで以下のコマンドを実行する
    
    `gem install bundler`
    
    `bundle install`
    
1. Webアプリケーションを起動する
    
    コンソールで以下のコマンドを実行する
    
    `bundle exec rackup -o 0.0.0.0 -p $PORT`
    
1. メニューバーのPreviewからアプリケーションを確認する
    
    ![2015002-04](images/2015002-04.png)
    
## ユーザーストーリー
    
    ユーザーとして
    やることを管理したい
    なぜならやることが把握できなくなっているからだ
    
## 主な機能（フィーチャー）
    
+ タスクの作成
+ タスクの一覧
+ タスクの更新
+ タスクの削除