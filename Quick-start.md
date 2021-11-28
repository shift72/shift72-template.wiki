# Run locally

1. `npm i` to install dependencies.
1. `npm start`

Your site will open in a new browser tab and hot-reload as files are changed. You can stop the server with `Ctrl-C`.

# Make changes

- [HTML](HTML)
- CSS - `local/site/styles`
- Images - `local/site/static/images`
- JS - `local/site/static/js/local.js`

# Deploy to production

1. Bump the `version` in `local/kibble.json` - you can not deploy the same or earlier versions of your site.
1. `npm run publish`
1. Enter your admin credentials when prompted.

# How it works

The base site is supplied by the Shift72 [core-template NPM package](https://www.npmjs.com/package/@shift72/core-template) and is installed to `node_modules/@shift72/core-template`. These core files and any customizations in `local` will be merged to `output`.