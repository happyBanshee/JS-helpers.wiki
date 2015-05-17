A handy tool for waiting for element arrival.

## Description
Waiting for element arrival is one of the most common tasks in campaign development. It is also required in action tracking (for example, for parsing a price on a confirmation page).
```javascript
mmcore.waitForElementArrival('.test-area').
    done(function(element) {
      ...  // Do something.
    });
```

The function returns a jQuery promise (see <http://api.jquery.com/category/deferred-object/>).

In the example above waiting successfully completes when the first occurence of an element, matching the selector `.test-area`, is found in the document, and there is an element after the matching one or one of its parents, or the document object model is loaded. The last check is required to ensure that the element is completely loaded.

To optimize waiting, we can specify an element that is located after the one we are waiting for. If the following element appears first, this means, the waited element is missing.
```html
<div class="test-area"></div>
<div class="page-footer"></div>
```
```javascript
mmcore.waitForElementArrival('.test-area', {followingSelector: '.page-footer'}).
    done(function(element) {
      ...  // Do something.
    });
```
Sometimes it is required to set a timeout for waiting. For example, if you hide the entire page content, and wait for an element at the beginning of the document body:
```html
<body>
  <div class="test-area"></div>
  <div class="page-content"></div>
</body>
```
But it may happen so, that not the waited element, nor the following element arrives. In this case waiting stops only when document object model is loaded. It is too late. So, let us specify a timeout for waiting:
```javascript
mmcore.waitForElementArrival('.test-area', {
  followingSelector: '.page-footer',
  timeout: 4000
}).done(function(element) {
  ...  // Do something.
});
```