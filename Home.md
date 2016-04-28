#SocketIO

======================

サーバは本家Node.jsの[Socket.IO](https://github.com/socketio/socket.io)を使用。  
クライアントは公式リポジトリのC++版[socket.io-client-cpp](https://github.com/socketio/socket.io-client-cpp)と、そのPythonラッパーを使用。

サーバはクライアントからのメッセージを宛先クライアントに転送するだけとし、
各アプリケーションはクライアント側として実装するものとする。

Installation(Server)
--------------------
Node.jsと、socket.ioをインストールしておくだけ。

Installation(Client)
-------------------------

###自分でビルドする場合###
1. Boostをインストールして、パスを通す。  
2. このリポジトリをsubmoduleごとcloneする。  
	`git clone --init --recursive https://github.com/ailab-mayfestival2016/SocketIO.git`
3. C++版とPython版必要な言語に合わせて、BuildFor○○.bat(Windows)またはBuildFor○○.sh(Linux)を実行する。
4. C++の場合はCppフォルダにincludeおよびlibが生成される。  
4．Pythonの場合はPythonフォルダに共有ライブラリが生成される。  

###ビルド済みのものを使う場合###
1. Prebuildフォルダにある各自のプラットフォームと言語に合ったものをコピーするなりして使う。

Usage
-----
###Server###
Server.jsを実行する。  
	`node Server.js`  
ポート番号はスクリプト内での初期化時のlistenの引数で指定。  
	var io = require('socket.io').listen(8000);
###Python Client###

1. 必要なファイル
 + sioclientCpp.pydまたはsioclientCpp.so

2. どうにかしてsioclientCppをimportする  
	`import sioclientCpp`

###C++ Client###

1. 必要なファイル  
 + include以下全部
 + lib以下全部

2. これらをコンパイラのパスに追加して、sio_client.hとJSON.hをインクルードして使う。

