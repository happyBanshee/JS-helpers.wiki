# Wait for
```javascript 

// Periodically check for the client jQuery arrival.
mmcore.waitFor(function() {
  // Successfully complete the waiting when the client jQuery arrives.
  // The waiting fails if the client jQuery does not arrive when the document gets ready.
  return (typeof jQuery === 'function');
}).done(function() {
  // The client jQuery has been arrived.
}).fail(function() {
  // The client jQuery has not been arrived when the document got ready.
},{
    isNotStoppedOnDocumentReadiness: true,
    timeout: 5000
}).done(function () {
    //body here
});
```

