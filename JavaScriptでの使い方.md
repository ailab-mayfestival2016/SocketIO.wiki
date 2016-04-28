本家の通りでよい。
HTMLに  
`<script src="https://cdn.socket.io/socket.io-1.4.5.js"></script>`  
を入れておく。  

	var socket;
	var uri="http://localhost:8000";
	//接続からハンドラの登録までをまとめる
	function connect(uri){
		socket = io.connect(uri);//接続
		//接続時のイベント
		socket.on('connect', function() {
			//受信イベントハンドラ
			socket.on('server push', function (data) {
				console.log("connected");
			});
			//切断時の処理
			socket.on('disconnect', function (data) {
				console.log("disconnected");
			});
			//"Client"roomに入る
			socket.emit('enter_room',{room:"Client"})
		});
		
	//どこかの処理でconnect(uri)を呼ぶと接続できる