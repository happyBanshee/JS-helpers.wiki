## If you have responsive design...

...and need to combine custom containers from different containers on the site, you can just set the same width as parent containers. For example:
On scroll event you need to join several elements from different containers and save responsive behavior.
![](http://i.imgur.com/okoPbN9.png)


The result you expect:
![](http://i.imgur.com/Bf6ANMc.png)


Because it should change dynamically, you are not able to join needed elements in separate container.
In this case set CSS for each elements needed to be joined:

```CSS
  position: fixed; // if it should be sticky
  top: 0; // if it should be sticky to the top
  z-index: 1000;
```

If the width of nested containers responsive: 

### Full screen:
![](http://i.imgur.com/Bf6ANMc.png)

### Tablet:
![](http://i.imgur.com/XFpBJ1q.png)

You can set width using jQuery on resize event:
```javascript
    $(window).resize(function () {
// parent container: $('.grid-item.product-image').width();
// replaced container: $('.mm_t5_scroll .grid-item .product-title')
        $('.mm_t5_scroll .grid-item .product-title').css('width', $('.grid-item.product-image').width());
    });
```
![](http://i.imgur.com/9qbOdVG.png)

## Function Decorator
```javascript
 // decorate default lightbox show function
       $("input.mohc_delivery_opt").change(function (origin) {
            return function () {
                // function body;
            };
            origin.apply(this, arguments);
    }($("input.mohc_delivery_opt").change));

========

 window.moment.locale = function (origin) {
            return function (arguments) {
                //return origin.apply(this, arguments);
                return origin.apply(this, ['en-us']);
            };
        }(window.moment.locale);
```


## Serialize data
```javascript
  function checkIfNoSubmitParam(form) {
        var serializedData = $(form).serialize();
        var serializedDataReplaced = serializedData.replace(/\=/g, ':');
        var serializedParams = serializedDataReplaced.split('&');
        var emptyParams = serializedParams.filter(isNoParam);
        debugger;


        function isNoParam(val) {
            return /\:$/.test(val);
        }
    }
```