### Directories
Your working directory is `source/`.

`public/` is Pattern Labs destination folder where everything comes in automatically and gets displayed in the browser. **So don't ever touch files in there!**


### Watcher
As long as you have `$ grunt dev` and `$ php core/builder.php -wrp` running in parallel, every change of source code in `source/` is recognized. Consequently, the particular compilation takes effect and the compiled files are copied into `public/`. Ultimately the browser is reloaded automatically.


### Cms path adjustment
When you are working with a content managment system such as WordPress, patternlab-scaffolding provides the feature to copy the CSS/JavaScript automatically to the correspondent path of the cms. Therefore you must adjust that path in `Gruntfile.js`:
```js
cms: {
    css: 'cms/css',
    stylesheet: 'cms/css/style.css',
    js: 'cms/js',
    fonts: 'cms/fonts'
}
```