Sometimes `159,2*100` can return `159.999...8` or every other numbers. In this case we need to do `.toFixed()`

Example:
```javascript
var a = 159.2*100;
a.toFixed()
===> a = 15920
```