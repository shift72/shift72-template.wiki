# Concepts

We use [Sass](https://sass-lang.com/) for CSS pre-processing. The various base Sass files from `node_modules/@shift72/core-template/site/styles` are merged  with any local Sass files in `local/site/styles` to create the final CSS in `output/site/static/styles/main.css`. This is then included in they site application template as standard:

```html
<link rel="stylesheet" href="/styles/main.css">
```