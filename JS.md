# Concepts

You can add custom JavaScript to `local/site/static/js/local.js` to be included with your site.

**Warning:** [Forward compatibility](Forward-compatibility)

# How Tos

## Know when the platform is ready

```html
document.addEventListener('s72loaded', e => {
  console.log('s72loaded', e);
});
```