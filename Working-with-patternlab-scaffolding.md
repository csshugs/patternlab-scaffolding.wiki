### Directories
Your working directory is `source/`.

`public/` is Pattern Labs destination folder where everything comes in automatically and gets displayed in the browser. **So don't ever touch files in there!**


### Watcher
As long as you have `$ grunt dev` and `$ php core/builder.php -wrp` running in parallel, every change of source code in `source/` is recognized. Consequently, the particular compilation takes effect and the compiled files are copied into `public/`. Ultimately the browser is reloaded automatically.