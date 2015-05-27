If you require 3rd party JavaScript like jQuery or any js-plugins in your project, consider managing them with [bower](http://bower.io/). Patternlab-scaffolding provides a workflow for this as well.

Let's assume you need [jquery-placeholder](https://github.com/mathiasbynens/jquery-placeholder) in your project. The first step is to install it (via bower):
```
$ bower install jquery-placeholder
```

We now want to get that plugin into our `source/` directory. We need to open `grunt/bowercopy.js`.