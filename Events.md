To handle events on general.js you must do the following:

```javascript
g("#element").on("keyup",function(e){
	console.log(e.key);
});
```

```javascript
g("#element").on("keydown",function(e){
	console.log(e.key);
});
```

```javascript
g("#element").on("click",function(e){
	console.log(e.key);
});
```

```javascript
g("#element").on("change",function(e){
	console.log(e.key);
});
```

....

```javascript
g("#element").on(event,function(e){
	console.log(e.key);
});
```

# Else you can write a shortcut like this:

## Submit
```javascript
g("#element").submit(function(){
//write code below
});
```

## Click
```javascript
g("#element").click(function(){
//write code below
});
```

## dblClick
```javascript
g("#element").dblClick(function(){
//write code below
});
```

## KeyUp
```javascript
g("#element").keyup(function(){
//write code below
});
```

## KeyDown
```javascript
g("#element").keydown(function(){
//write code below
});
```

## Change
```javascript
g("#element").change(function(){
//write code below
});
```

## Blur
```javascript
g("#element").blur(function(){
//write code below
});
```
