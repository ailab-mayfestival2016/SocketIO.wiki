本家の通りでよい。
HTMLに  
`<script src="https://cdn.socket.io/socket.io-1.4.5.js"></script>`  
を入れておく。  

よくあるサンプルの通りに作ればよい。五月祭用の注意点としては、

* `on('connect',function)`の中で`socket.emit('enter_room',{room:"Client"})`を呼ぶ。(`"Client"`の部分は各アプリケーション固有の名称を決めて使う)
これがないとサーバからデータを転送してもらえない。 
* データをどこかに送りたい場合は、イベント名を`eventName`、宛先を`dst`(配列として)、具体的なデータを`sendData`として、
`socket.emit('transfer',{
		'event':eventName,
		'room':dst
		'data':sendData
	});`のようにする。

大まかな例は以下のようになる。

	var socket;
	var uri="http://localhost:8000";
	//接続からハンドラの登録までをまとめる
	function connect(uri){
		socket = io.connect(uri);//接続
		//接続時のイベント
		socket.on('connect', function() {
			//受信イベントハンドラ
			socket.on('sample event', function (data) {
				console.log(JSON.stringify(data));
			});
			//切断時の処理
			socket.on('disconnect', function (data) {
				console.log("disconnected");
			});
			//"Client"roomに入る
			socket.emit('enter_room',{room:"Client"})
		});
	//どこかの処理でconnect(uri)を呼ぶと接続できる
	
	//送信例
	function hogeoge(){
		var eventName="sample event";
		var dst=["Game","Phenox"];
		var sendData={"key":123,"foo":[1,2,3],"bar":"hello"};
		socket.emit('transfer',{
			'event':eventName,
			'room':dst
			'data':sendData
		});
	}