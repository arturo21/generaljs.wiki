# To work with Web Socket
## get the Web Workers API interface
```javascript
   let wsapi=genrl.ws;
```

## Set the Web Socket
```javascript
   wsapi.set('socket1',"ws://127.0.0.1:5001");
```

## Send a Message to Web Socket
```javascript
	g("#btnwebsock").click(function(){
		genrl.log("Mensaje a enviar " + g("#mensaje").val());
		wsapi.reply('socket1',g("#mensaje").val(),function(){
			g("#responsechat").append(g("#mensaje").val());
		});
	});
```

## How to receive DATA from Web Socket:
```javascript
wsapi.receive('socket1',function(data){
     g("#responsechat").append(data);
});
```