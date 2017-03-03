よく使うGitコマンドまとめ

## alias<br>
``git log``をキレイにして表示できる<br>
``git config --global alias.ll 'log --oneline --graph --decorate'``<br>
non-fast-forwardでmergeするときに使う<br>
``git config --global alias.nff 'merge --no-ff'``<br>
``git fetch upstream``を簡略化
``git config --global alias.fu 'fetch upstream'``<br>

## config<br>
user.nameで名前の変更<br>
user.emailでメールアドレスの変更<br>
####例:git config --global user.name "なまえ"<br> 

--globalはGit全体の設定になる。<br>
ディレクトリ単位でアカウント切り替えするときは、対象ディレクトリで--globalを外してコマンド打てばよい。<br>
####例:git config user.name "なまえ"<br>

## remote<br>
リモートの設定<br>
push先とかの情報確認したいとき<br>
####例：git remote -v<br>
push先のURLを変更したい場合<br>
####例：git remote origin set-url http:~~<br>
GitHubなどに最初にpushする際の設定<br>
####例：git remote add リモート名　http:~~<br>
リモートの削除
####例：git remote rm リモート名
## rm<br>
ファイルをステージングから取り除く<br>
#### 例：git rm ファイル名<br>
フォルダごとさよならしたいとき<br>
####例:git rm -r フォルダ名<br>

##mv<br>
ファイルの名前変更やパスの変更<br>
#### 例：git mv 変更前の名前（パス）　変更後の名前（パス）

##init<br>
Gitのローカルリポジトリ作成<br>
####例：git init<br>

##add<br>
ファイルをステージングにあげる<br>
####例:git add ファイル名<br>
--allでディレクトリ内を全部addする。<br>
####例：git add --all<br>

##commit<br>
ファイルをコミットする<br>
####例:git commit -a -m "めっせーじ"<br>
-aを付けると変更ファイル全てコミット出来る<br>
-m ""を付けるとコミットメッセージを直接入力出来る<br>
--amendを付けるとコミットし治せる（Push前に限る）

##push<br>
ファイルをリモートにあげる<br>
####例：git push origin master<br>
originは[リモート](https://github.com/232fumiya/GitCommand/wiki/Command#remote)の設定<br>
masterはBranch名<br>
##reset<br>
--softコミットだけ取り消し<br>
--hardコミットとワークディレクトリにも取り消し反映する<br>
commitしまくってるとobjectフォルダの容量が溢れることがある。
不要なcommitは取り消すと容量が溢れずに済む。
####例：git reset --soft HEAD^<br>
##branch<br>
ブランチの作成<br>
####例：git branch ブランチ名<br>
##<br>
<br>
####例：<br>
