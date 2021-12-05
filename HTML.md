# Concepts

## Templates

[Kibble](https://github.com/shift72/kibble/) is our static site generator: it combines a set of templates with your data to produce the HTML pages for your site.

Kibble uses the [Jet Template Engine for Go](https://github.com/CloudyKit/jet) and will process any file ending in `.jet`. If you have used other templating systems (e.g. Mustache, Handlebars, etc.), the syntax should be familiar:

```html
<!-- Assuming you have access to a film object. -->
<h1>{{film.Title}}</h1>
```

## Overriding

Typical approach is to find the base template in `node_modules/@shift72/core-template/site` and copy it to a similar folder structure in `local`. You can then make modifications that will override the base template.

**Warning:** [Forward compatibility](Forward-compatibility)

# How Tos

## Use a custom field

If you have custom fields enabled and have added data to them, you can access them like this:

```html
<!-- The second argument is the default value to return if the custom field is missing. -->
<p>Stars: {{film.CustomFields.GetString("film_rating", "Unrated - be the first!")}}</p>
```
