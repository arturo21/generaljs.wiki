g("#element").on("keyup",function(e){
	console.log(e.key);
});

g("#element").on("keydown",function(e){
	console.log(e.key);
});

g("#element").on("click",function(e){
	console.log(e.key);
});

g("#element").on("change",function(e){
	console.log(e.key);
});

....

g("#element").on(event,function(e){
	console.log(e.key);
});

# Else you can write a shortcut like this:

## submit
g("#element").submit(function(){
//write code below
});

## click
g("#element").click(function(){
//write code below
});

## dblClick
g("#element").dblClick(function(){
//write code below
});

## KeyUp
g("#element").keyup(function(){
//write code below
});


## KeyDown
g("#element").keydown(function(){
//write code below
});

## change
g("#element").change(function(){
//write code below
});

## blur
g("#element").blur(function(){
//write code below
});