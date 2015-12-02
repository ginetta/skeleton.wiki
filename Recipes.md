### Problem: I'm requiring a file that doesn't use any module loader.
Example: [fixed-sticky](https://github.com/filamentgroup/fixed-sticky/blob/master/fixedsticky.js)

Solution: Use imports-loader.

1. `npm install --save-dev imports-loader`

2. On your scripts.js webpack configuration add the following line to the loaders array:
`{ test: /\.js$/, loader: 'imports' }``

3. Whenever you require('fixed-sticky') just replace it by `require('imports?jQuery=jquery!fixed-sticky')`.


### Problem: Use jQuery from CDN
Solution: add jquery in globals by changing your jade template file:

```jade
script(src="https://ajax.googleapis.com/ajax/libs/jquery/{{JQUERY_VERSION}}/jquery.min.js")
script.
  window.jQuery || document.write('<script src="js/vendor/jquery-{{JQUERY_VERSION}}.min.js"><\/script>')
```

Note: replace `{{JQUERY_VERSION}}` to whatever version you're using.

Drawback: (you can't `require('jquery')` anymore.

TODO: there's more things missing inside scripts.js.


### Problem: using bower packages within webpack

Solution: TBD
Links:
- https://gofore.com/ohjelmistokehitys/stop-using-bower/