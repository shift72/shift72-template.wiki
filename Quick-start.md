# Run locally

1. `npm i` to install dependencies.
1. `npm start` - your site will open in a new browser tab.

# Make changes

Your site will hot-reload as files are changed.

- [HTML](HTML)
- [CSS](CSS)
- [Images](Images)
- [JS](JS)

# Deploy to production

1. Bump the `version` in `local/kibble.json` - you can not deploy the same or earlier versions of your site.
1. `npm run publish`
1. Enter your admin credentials when prompted.

# How it works

The base site is supplied by the Shift72 [core-template NPM package](https://www.npmjs.com/package/@shift72/core-template) and is installed to `node_modules/@shift72/core-template`. These core files and any customizations in `local` will be merged to `output`.