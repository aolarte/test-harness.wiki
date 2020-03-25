# NPM

## Bootstrap project

    npm init
    npm install express --save

## Install packages

Packages are installed based on `package.json`

    npm install

## Running locally installed scripts

    npm install standard --save-dev
    
Reference script from `package.json`:

    {
      "scripts": {
        "code-format": "standard"
      }
    }

Running script:

    npm run code-format

Running script with parameter:

    npm run code-format -- --fix

## Export / Import 

### Exporting routes from a directory

    const glob = require('glob')
    const Router = require('express').Router
    module.exports = () => glob
        .sync('**/*.js', { cwd: `${__dirname}/` })
        .map(filename => require(`./${filename}`))
        .filter(router => Object.getPrototypeOf(router) == Router)
        .reduce((rootRouter, router) => rootRouter.use(router), Router({ mergeParams: true }))

[Source](https://medium.com/@carlos.illobre/nodejs-express-how-to-organize-your-routes-in-very-big-applications-and-why-controllers-are-evil-e202eea497f4)