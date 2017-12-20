# やりたいこと
共通ファイルサーバのファイルでしかコミュニケーションできない閉域網内のマシンとTCPで会話したい！

* 例
    * 閉域網内マシンからインターネットにアクセスしたい
    * 閉域網外マシンから、閉域網内マシンへSSH/RDPしたい

# ツール候補
TCP-over-File Tunnel  
https://labs.mwrinfosecurity.com/tools/tcp-over-file-tunnel/

* pythonで書かれた、軽量なTCPのファイルトンネル

# 試してみた
ドキュメントがほぼないので、ソースコードから使い方を以下のように推測。

```shell
$ python file_comm.py
Usage: file_comm.py <mode> <ip_address> <tcp_port> <read_file> <write_file>

	mode = 1 (client - connects to <tcp_port> on <ip_address>)
	mode = 2 (server - listens on <tcp_port> on <ip_address>)

## まずクライアント（mode=1）を起動（ファイル経由できたリクエストを読み取って、
## 本当の接続先（以下の場合はlocalhost:22）にリクエストを投げ、レスポンスをファイルに書き込む）
$ python file_comm.py 1 localhost 22 tmp/r tmp/w &

## 次にサーバ （mode=2）を起動。read/writeのファイルはクライアントと逆にする。
## （あるポートで待ち受け（以下の場合はlocalhost:8080）をして、
## そこにリクエストが飛んできたらファイルにリクエストを書き込む。
## 前に起動したクライアントがそれを処理してファイルにレスポンスが書かれたら、接続元にレスポンスを返却する）
$ python file_comm.py 2 localhost 8080 tmp/w tmp/r &

## localhost:8080にアクセスしてみる
## fileを経由してlocalhost:22にsshできるはず。
## 例では同一マシン内だが、共有フォルダを経由して別マシンでサーバを起動すれば・・・（略
ssh localhost -p 8080
```

# TODO
任意の固定ポートに対してのアクセスは可能になったので、個人でSSH/RDPを行う分には``file_comm.py``本体のみでことたりそうだが、
ブラウザ上にて、共有ファイルトンネル経由でインターネットにつなげたいような場合は、接続先相手ホストを固定できないため、
何かしら対処が必要。
* 自作HTTPプロキシを挟んで、``file_comm.py``経由で閉域網外のマシンにリクエストを転送し、閉域網外のマシンでURIベースでポートフォワードさせる？

# Tips
## Ctrl+Cではプロセスが落ちない
``Ctrl+Z``のあと``kill -9 <pid>``が確実。

## サーバの再起動時にAddress Already in useエラーが出る
おそらくポートのゾンビが残っている。killの後、１分くらいで消えるので少し待つか、違うポートに変える。

## 以下のエラーが出る

```
Exception in thread file reader:
Traceback (most recent call last):
  File "/usr/lib/python2.7/threading.py", line 801, in __bootstrap_inner
    self.run()
  File "/usr/lib/python2.7/threading.py", line 754, in run
    self.__target(*self.__args, **self.__kwargs)
  File "file_comm.py", line 96, in file_reader
    process_packet(part_before)
  File "file_comm.py", line 173, in process_packet
    conn_id = int(conn_id)
ValueError: invalid literal for int() with base 10: ''
```

おそらく、サーバ側を先に起動してしまった場合にクライアント側で発生する模様。
一度、クライアント、サーバ両方停止し、クライアント→サーバの順で起動すると良いはず。

