# Migration Checklist 4.x to 5.x
## Configuration

* projectConfig.json rename to projectConfig.js and export data with module.exports = {}
* projectConfig.js unnecessary remove " around properties and rename all remaining from double to single quotation
* change gulpfile.js to [link to repo]
* package.json "gulp-build-framework"-Pfad anpassen (aktuellste Version setzen!): "build-framework": "https://github.com/frontend-framework/build-framework.git#5.x.x",

## Folders
* /app nach /src umbenennen
* /layout nach /layouts umbennen
* create /src/pages and move all pages (except index.html) there
* move /components, /layouts, /scaffolding to /src


## Template Engine
* rename /src/index.html to /src/index.hbs and copy new indexr source from repo (or edit file if Indexr was customized)

## Scripts

## SASS