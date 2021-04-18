# To work with Cookies - LocalStorage - SessionStorage
## get the Cookies API interface
```javascript
   let cookies=genrl.storage;
```

## Set localStorage Variable
```javascript
   cookies.setLocal('variable1',"value1");
```

## Get localStorage Variable
```javascript
   let valuevar=cookies.getLocal('variable1');
```

## Remove localStorage Variable
```javascript
   cookies.rmLocal('variable1');
```

## Set sessionStorage Variable
```javascript
   cookies.setSession('variable2',"value2");
```

## Get sessionStorage Variable
```javascript
   let valuevar=cookies.getSession('variable2');
```

## Remove sessionStorage Variable
```javascript
   cookies.rmSession('variable2');
```