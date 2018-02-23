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