# Concepts

We use [Sass](https://sass-lang.com/) for CSS pre-processing. The various base files from `node_modules/@shift72/core-template/site/styles` are merged  with any local files in `local/site/styles` to create the final CSS in `output/site/static/styles/main.css`. This is added to the site as a typical stylesheet:

```html
<link rel="stylesheet" href="/styles/main.css">
```

## Variables

There are [a number of variables available](https://github.com/shift72/core-template/blob/develop/site/styles/_variables.scss) to control simple styling tasks. Add a variable to your `local/site/styles/_variables.scss` to modify it.

These 4 core color variables are typically set first, with others modified as needed:

* `$primary`
* `$secondary`
* `$body-bg`
* `$body-color`

## Overriding

Add any further styles to `local/site/styles/local.scss`.

**Warning:** [Forward compatibility](Forward-compatibility)