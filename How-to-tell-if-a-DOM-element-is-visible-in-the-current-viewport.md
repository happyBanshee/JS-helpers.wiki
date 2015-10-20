### (tested: IE7+, iOS5+ Safari, Android2+, Blackberry, Opera Mobile, IE Mobile)
``` javascript 
// element to detect
  var elem = $('.footer');
        var handler = onVisibilityChange(elem, function () {
            console.log('callback')
        });

        $(window).on('DOMContentLoaded load resize scroll', handler);

        function onVisibilityChange(el, callback) {
            return function () {
                /*your code here*/
                console.info('visibility ' + isElementInViewport(el));
            }
        }

        function isElementInViewport(el) {

            //special bonus for those using jQuery
            if (typeof jQuery === "function" && el instanceof jQuery) {
                el = el[0];
            }

            var rect = el.getBoundingClientRect();

            return (
            rect.top >= 0 &&
            rect.left >= 0 &&
            rect.bottom <= (window.innerHeight || document.documentElement.clientHeight) && /*or $(window).height() */
            rect.right <= (window.innerWidth || document.documentElement.clientWidth) /*or $(window).width() */
            );
        }
```