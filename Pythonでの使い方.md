###モジュールのインポート
WindowsならsioclientCpp.dllを、LinuxならsioclientCpp.soを見える位置において、インポート。例えば、  
`import sioclientCpp as sio`
###sio::clientのインスタンス生成
以下のように、引数なしのコンストラクタで初期化する。  
	client=sioclientCpp.Client() 
###sio::clientの接続、切断
####接続

	client.connect(uri):
+   `uri` : 接続先のURI。例えば`"http://localhost:8000"`など。  
close()を呼んでおらず、何かの拍子に切断された場合は、自動的に再接続を試みてくれる。

####切断

	client.close(void):
	client.sync_close(void):

前者はノンブロッキング。後者は閉じるのを待つ。基本的にはどちらも使わなくてもプログラムの終了と同時に自動的に切断される。  
使うとすれば自主的に一度切断して後々再接続したい場合くらいか。

###sio::clientが管理するイベント 
以下の7種類あるが、基本的にはSocket Openイベントくらいしか使わない。
* Openイベント

通信が確立したときに発生するイベント  
`void handler(void)`型で受ける。登録は、  

	client.set_open_listener(handler)
で行う。
+ Failイベント  

通信の確立に失敗したときに発生するイベント  
`void handler(void)`型で受ける。登録は、  

	client.set_fail_listener(handler)
で行う。
+ Reconnectingイベント

通信を再開しようとするときに発生するイベント  
`void handler(void)`型で受ける。登録は、  

	client.set_reconnecting_listener(handler)
で行う。
+ Reconnectイベント  

通信が再開されたときに発生するイベント  
`void handler(unsigned,unsigned)`型で受ける。登録は、  

	client.set_reconnect_listener(handler)
で行う。
ハンドラに引数として与えられる二つの値の意味は不明。
+ Closeイベント  

通信が確立したときに発生するイベント  
`void handler(close_reason)`型で受ける。登録は、  

	client.set_close_listener(handler)
で行う。
ハンドラの引数として与えられるclose_reasonは、以下の列挙体。  

	enum close_reason{
		close_reason_normal,
		close_reason_drop
	};
+ Socket Openイベント  

ある名前空間のSocketが開いたときに発生するイベント  
`void handler(str)`型で受ける。登録は、  

	client.set_socket_open_listener(handler)
で行う。
ハンドラの引数は、開いた名前空間の名前。  
このイベント内で、各名前空間で発生した具体的なイベントに対するハンドラを登録する。

+ Socket Closeイベント  

ある名前空間のSocketが閉じたときに発生するイベント  
`void handler(str)`型で受ける。登録は、  

	client.set_socket_open_listener(handler)
で行う。
ハンドラの引数は、閉じた名前空間の名前。

