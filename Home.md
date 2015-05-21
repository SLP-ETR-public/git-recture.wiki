## ■ git rm

バージョン管理下から外し、削除

[http://transitive.info/article/git/command/rm/]()

## ■.gitconfig

.gitconfig 設定ファイル的なもの?!

[使い始める-最初のGitの構成](https://git-scm.com/book/ja/v1/)

○ ユーザー名、メール
下記コマンドで設定可
$ git config user.name "My Name"
$ git config user.email me@example.com
http://qiita.com/uasi/items/a340bb487ec07caac799
○alias
.gitcongigに書く?
http://yuroyoro.hatenablog.com/entry/20101008/1286531851
○エディタ
下記コマンドで設定可
$ git config --global core.editor vim
##■.gitignore
gitで管理しないファイルを無視させる
http://tobysoft.net/wiki/index.php?git%2F%CC%B5%BB%EB%A4%B9%A4%EB%A5%D5%A5%A1%A5%A4%A5%EB%A4%F2%BB%D8%C4%EA%A4%B9%A4%EB%CA%FD%CB%A1(.gitignore%A4%CB%A4%C4%A4%A4%A4%C6)
○.gitignoreに記入後，ファイルの作成->add->commit->push
うまく行きません....
fileC.txtというファイルを作成し、.gitignoreに*fileC.txtと記述
無視されず...
webの情報では拡張子等で縛っていますが、そうしなければならないのでしょうか?
##■Question
○aliasってなんですか?