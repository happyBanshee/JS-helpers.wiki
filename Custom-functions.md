Allow easy to track actions in browser console. 
```javascript
function trackAction(name, val, attr) {
        mmcore.SetAction(name, val, attr);
        mmcore.request();
        // for postponed action tracking
        mmcore.$Action(name, val, attr);

        if (navigator.userAgent.toLowerCase().indexOf('msie') + 1) { //for IE<11
            console.log('Action Tracked: ' + name + ', ' + 1 + (attr ? (', ' + attr) : ''));
        } else {
            console.groupCollapsed('%cAction Track: ' + name, 'color:#009922');
            console.log('%cName: ' + name, 'color:#009922');
            console.log('%cValue: ' + val, 'color:#009922');
            console.log('%cAttribute: ' + attr, 'color:#009922');
            console.groupEnd();
        }
    }
```
### Action tracking
Action tracking
```javascript
mmcore.SetAction(name, val, attr);
mmcore.request();
```
For postponed action tracking
```javascript
mmcore.$Action(name, val, attr);
```

### mmcore.SetAction(name, val, attr);
The method is used for setting Actions. This method passws Actions data to Content Generator with corresponding `CGRequest()`. 
* `name` (string) (**mandatory**) - name of the Action (shoul be the same as in UI). (cfield)
* `value` (int) (**mandatory**) - trackable value for the action. Usually is 1, but any value can be passed. Usually is used for purchase amount. (mandatory field)
* `attr` (string) (**optinal**) -  additional value, could be used for filtering in UI reporting.

### simulateEvent(elem, evt) 
Simulate element`s event using native javascript (no jQuery)
```javascript
var simulateEvent = function(elem, evt) {
            var fireOnThis = document.querySelector(elem);
            debugger;
            if (document.createEvent) {
                var evObj = document.createEvent('MouseEvents');
                evObj.initEvent(evt, true, false);
                fireOnThis.dispatchEvent(evObj);

            } else if (document.createEventObject) {
                var evObj = document.createEventObject();
                fireOnThis.fireEvent('on' + evt, evObj);
                if (navigator.userAgent.indexOf('MSIE 8.0') > -1) {
                    fireOnThis[evt]();
                }
            }
        };
```

### Five seconds
```javascript
var FIVE_SECONDS = 5 / (24 * 60 * 60);
```