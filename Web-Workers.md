# To work with web workers
## get the Web Workers API interface
```javascript
   let wwapi=genrl.ww;
```

## Set the Web Worker
```javascript
   wwapi.set('worker1',"./src/mods/worker1.js");
```

## Activate the Web Worker
```javascript
   wwapi.send('worker1',"Hola");
```

## How to code the Web Worker:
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