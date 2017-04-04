## データディレクトリの変更方法 
下記ファイルを開き、「Environment=PGDATA」設定を変更する。  
$ cat /lib/systemd/system/postgresql.service   
(略)   
Environment=PGDATA=/var/lib/pgsql/data   
(略)   
   
## ターミナルから接続  
$ psql -d postgres  

#### オプション
* d : データベースを指定
* U : ユーザーを指定
* h : ホスト名（未指定だとlocalhost)