# Concepts

You can add custom JavaScript to `local/site/static/js/local.js` to be included with your site.

**Warning:** [Forward compatibility](Forward-compatibility)

# How Tos

## Know when the platform is ready

```js
document.addEventListener('s72loaded', e => {
  // Do something.
});
```

## Subscribe to platform events

Example of knowing when a user has added an item to their wishlist ("My list"):

```js
document.addEventListener('s72loaded', e => {
  let app = e.detail.app;
  app.messagebus.subscribe('wishlist-item-added', message => {
    console.log('wishlist-item-added', message);
  });
});
```

Available events:

- `cookie-consent-set`
- `pricing-currency-default`
- `wishlist-item-added`
- `wishlist-item-removed`
- `shopping-process-errored`
- `shopping-process-started`
- `shopping-session-canceled`
- `shopping-session-completed`
- `shopping-session-created`
- `user-library-refreshed`
- `user-signed-in`
- `user-signed-out`
- `user-signed-up`