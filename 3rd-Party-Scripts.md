If you require 3rd party JavaScript like jQuery or any js-plugins in your project, consider managing them with [bower](http://bower.io/). Patternlab-scaffolding provides a workflow for this as well.

Let's assume you need [jquery-placeholder](https://github.com/mathiasbynens/jquery-placeholder) in your project. The first step is to install it (via bower):
```
$ bower install jquery-placeholder
```

We now want to import that plugin from `bower_components` into our `source/` directory. **But we don't do this by hand!** We need to open `grunt/bowercopy.js`. Uncomment the "plugins" section and add the path to the just downloaded jquery-placeholder plugin:
```js
plugins: {
    src: [
        'jquery-placeholder/jquery.placeholder.min.js'
    ],
    dest: '<%= globalConfig.source.js %>/vendor/plugins'
}
```