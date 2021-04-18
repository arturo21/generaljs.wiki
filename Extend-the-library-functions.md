To extend the library functions, make a plugin or something like this you should do the following: 

## How to extend the library 1
### Creates a new function
```javascript
	genrl.extend({
		myfunction:function(options){
			//write code below
		});
	});
```

### Use new function 
```javascript
	genrl.myfunction(options);
```

## How to extend the library (private functions) 2
### Creates a new function
```javascript
	genrl.fn.extend({
		myfunction:function(options){
			//write code below
		});
	});
```

### Use new function 
```javascript
	genrl.fn.myfunction(options);
```
