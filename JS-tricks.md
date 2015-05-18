## If you have responsive design...

...and need to combine custom containers from different containers on the site, you can just set the same width as parent containers. For example:
On scroll event you need to join several elements from different containers and save responsive behavior.
![](http://i.imgur.com/okoPbN9.png)

The result you expect:
![](http://i.imgur.com/Bf6ANMc.png)

because it should change dynamically, you are not able to join needed elements in separate container.
In this case set CSS for each elements needed to be replaced:

```CSS
  position: fixed; // if it should be sticky
  top: 0; // if it should be sticky to the top
  z-index: 1000;
```

If the width of nested containers responsive: 

