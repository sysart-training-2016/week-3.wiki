1. https://tomcat.apache.org/whichversion.html でリリースされているバージョンを確認
  1. 各バージョンが対応している仕様を観察
1. 最新の stable バージョンをダウンロード＆インストール
  1. Windows Service Installer 形式をインストールしてみる
    1. タスクトレイから起動と停止できることを確認
    1. 起動している間はブラウザでアクセスできることを観察
    1. Windows が起動したときに Tomcat も自動起動される事を観察
  1. Windows Service 形式のものをアンインストール
  1. zip 形式のものを展開して起動と停止できることを確認
    1. 起動している間はブラウザでアクセスできることを観察
1. Web アプリを追加してみる
  1. Servlet クラスと web.xml を記述し WEB-INF へ配置して動作させてみる
  1. JSP ページを記述してアクセスしてみる
    1. Tomcat ディレクトリ配下の JSP を編集すると Tomcat 再起動なしに反映されることを観察

