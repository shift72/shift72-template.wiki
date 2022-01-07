# Operating System

The common Shift72 development OS is Unix-based, meaning:

- If you are using Linux or macOS, you should be ready to go.
- If you are using Windows, you'll need to install some extras to get started. Please review [the Windows specific guide](https://github.com/shift72/shift72-template/wiki/New-Developer-Setup-for-Windows).

# Node and NPM

We aim to use the latest LTS versions of Node and NPM and recommend using NVM to manage this. 

## Node Version Manager (NVM)

Use NVM to install and switch between versions of [Node with the correct matching version of NPM](https://nodejs.org/en/download/releases/).

[Install NVM](https://github.com/nvm-sh/nvm).

Install latest Node with `nvm install node` or a specific version (e.g. `nvm install 6.14.4`). You can then list the versions installed with `nvm ls` and switch between them with `nvm use <version>`.

You can verify the version of Node with `node -v` and NPM with `npm -v`.

### .nvmrc

We have [a `.nvmrc` file](https://github.com/shift72/shift72-template/blob/main/.nvmrc) that [specifies the version of Node to use](https://github.com/nvm-sh/nvm#nvmrc). With this file, you can run `nvm use` and it will pick up the version from `.nvmrc` (you will still have to make sure you installed the version first).

If you enable [Deeper Shell Integration](https://github.com/nvm-sh/nvm#deeper-shell-integration), then NVM will automatically install the version (if needed) and switch to it.

## 

# IDE/Text editor

You can bring your own Editor. We recommend [VS Code](https://code.visualstudio.com/).

## Visual Studio Code (VS Code)

### Extensions
- [Jet Template Engine](https://marketplace.visualstudio.com/items?itemName=diogogmt.jet)