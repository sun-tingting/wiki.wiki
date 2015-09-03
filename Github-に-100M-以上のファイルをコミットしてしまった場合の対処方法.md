Github に 100M 以上のファイルを push することはできません。

データ移行の際に大きなファイルが含まれている場合は、以下のような手順で履歴も含めて削除をする必要があります。

#### $ git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch ファイル名' --prune-empty --tag-name-filter cat -- --all

(git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch <ファイル名>' --prune-empty　でも良い)
<hr >
　各オプションの意味は次の通り：<br />
　　--force 強制的に実行<br />
　　--index-filter 'コマンド' コマンドを実行(以下は削除の例)<br />
　　--index-filter 'git rm --cached --ignore-unmatch ファイル' ファイルを全commitから削除<br />
　　--index-filter 'git rm -r --cached --ignore-unmatch ディレクトリ' ディレクトリごと全commitから削除<br />
　　--prune-empty コマンドを実行(削除)した結果空になるcommitを削除<br />
　　--tag-name-filter cat -- --all 該当範囲を全ブランチとtagに設定
<hr>
#### $ git reflog expire --expire=now --all
<hr>
　コメンドは後程追加。。。
<hr>
#### $ git gc --aggressive --prune=now
<hr >
　削除してもすぐには反映されない!!! <br />
　実は削除しても実際の更新作業は即時には行われません。gitはそれ自体が高度なファイルシステムで、操作手順は一時的にキャッシュされ後でバックグラウンドジョブが処理しています。<br />
　ローカルリポジトリに関しては次のコマンドでバックグラウンドジョブを強制実行して完全消去する手段があります。<br />
　　$ git gc --prune=now <br />
<hr>
#### $ git push -u origin master
<hr>
結果をよーく確認して、OKならremote側の履歴から消すために強制全pushします。<br />
　$ git push origin --force --all<br />
リリースタグを使っている場合はもうひとつ次も必要です。<br />
　$ git push origin --force --tags
<hr>