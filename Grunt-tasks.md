Patternlab-scaffolding offers a few grunt tasks for you.

### `$ grunt`
`$ grunt` is the main task which provides (amongst others) the following things:

- It cleans the public Pattern Lab folder.
- It looks for new bower components to be injected.
- It copys the images, fonts and JavaScript from `source/` to `public/`.
- It compiles Sass, autoprefixes any vendor-specific properties and lints the compiled CSS.

### `$ grunt dev`
`$ grunt dev` extends the `$ grunt`-task by connecting to a local server ([http://localhost:8000/](http://localhost:8000/)) and watches any changes.

### `$ grunt sync`

### `$ grunt lint`