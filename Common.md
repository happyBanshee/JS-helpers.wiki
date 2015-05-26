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