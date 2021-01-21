# ShowName plugin

コンフィグファイルに設定したサーバー名を起動時とコマンド実行で表示します。<br>
paper1.16.4で動作確認済みです。

## インストール
1. [リリース](https://github.com/huda0209/ShowName/releases/)でjarファイルをダウンロード
2. paperサーバーのpluginsディレクトリに配置
3. サーバーを起動する
4. 生成されたコンフィグファイルの`ShowName: test`の部分をサーバー名に設定
5. `showname reload`を実行、若しくは再起動
6. `servername`コマンドを実行し、設定した名前が表示されるか確認

## コマンド
* `servername` : サーバー名を表示する<br>
* `sn` : 上記コマンドの短縮バージョン<br>
<br>

* `showname reload` : コンフィグファイルをリロードする

## パーミッション
* `ShowName.serverName` : `servername`コマンドの実行権限<br>
* `ShowName.showname` : `showname`コマンドの実行権限

## 作者
huda0209