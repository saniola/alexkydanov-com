# alexkydanov-com

Static personal website for alexkydanov.com, built with Gulp, SCSS, and vanilla JavaScript.

## Features

- Single-page static site
- SCSS compiled and minified to a CSS bundle
- JavaScript concatenated and minified
- BrowserSync live reload for local development

## Stack

- Gulp 4 for build automation
- Dart Sass / gulp-sass for SCSS compilation
- BrowserSync for development server

## Project structure

```
client/
  index.html      # page markup
  scss/           # stylesheets
  js/             # JavaScript sources
build/            # compiled output (CSS bundle, JS bundle, HTML)
```

## Run locally

Use Node.js 24 and npm 11.

```bash
npm ci --include=dev
./node_modules/.bin/gulp
```

Starts BrowserSync dev server at http://localhost:3000 with file watching.

## Build

```bash
npm ci --include=dev
./node_modules/.bin/gulp html css js
```
