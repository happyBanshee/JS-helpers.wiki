## Get element by 'name' attr
```javascript
$('input[name=card_type]');
```

## Cut text after special symbol
```javascript
var s = 'string8test';
s = s.substring(0,s.indexOf('8'));
===> string
```

## Get text after character
```javascript
var text = "Lorem ipsum dolor#sit amet".
text.substring(text.indexOf('#') +1)
===> sit amet
```

## Replace text
```javascript
var str = "Test+Test2",
    t = str.replace('Test','Best');
===> Best+Best2
```

## Get key in  key-value array by value
```javascript
var getKeyByValue = function (arr, value) {
            var keys = [];
            for (var prop in arr) {
                if (arr.hasOwnProperty(prop)) {
                    if (arr[prop] === value)
                        keys.push(prop);
                }
            }
            return keys;
        };
```
Call it: 
```javascript
var keys = getKeyByValue(arrayName, valueToFindBy)
```


## postmessage
https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage

## Convert Date() milliseconds
Let A be the amount of milliseconds. Then you have:
```
seconds=(A/1000)%60
minutes=(A/(1000*60))%60
hours=(A/(1000*60*60))%24
```

## Parse string to get only float digit
```
var regex = /\d+.\d+/;
```