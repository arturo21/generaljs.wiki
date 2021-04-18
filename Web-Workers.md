# To work with web workers
## get the WebWorkers API interface
```javascript
   let wwapi=genrl.ww;
```

## Set the webworker
```javascript
   wwapi.set('worker1',"./src/mods/worker1.js");
```

## Activate the web worker
```javascript
   wwapi.send('worker1',"Hola");
```

## How to code the worker:
```javascript
this.onmessage = function(e) {
  var mensaje;
  mensaje = e.data;
  console.log('Message received: ' + mensaje);
  if(mensaje=="Hola"){
    console.log('Cómo estás?');
    console.log('Adiós!');
  }
}
```