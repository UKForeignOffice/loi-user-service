# LOI User Service

Please refer to https://github.com/UKForeignOffice/loi-application-service for setup instructions

## Node.js

Use Node.js **26.13.1**, pinned in `.nvmrc` and used by CI:

```sh
nvm install
nvm use
npm ci --no-audit --no-fund
```

Docker uses `node:26-alpine` and installs its own dependencies.

## About

This repo complements the LOI Application Service by adding a user portal

## Generating css

Run the following to convert sass to css if you are making any styling updates

```./node_modules/sass/sass.js --no-source-map --style=compressed ./sass/importer.scss ./public/importer.css```