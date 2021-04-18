# To work with web workers
```javascript
   genrl.log("*****WebWorker 1*****");
```

## Set the webworker
```javascript
   genrl.ww.set('worker1',"./src/mods/worker1.js");
```

## Activate the web worker
```javascript
   genrl.ww.send('worker1',"Hola");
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