## System
* Update to node.js > 8 (if possible install node version manager like https://github.com/tj/n)

## Configuration

* projectConfig.json rename to projectConfig.js and export data with module.exports = {}
* projectConfig.js unnecessary remove " around properties and rename all remaining from double to single quotation
* edit /gulpfile.js (according to https://github.com/frontend-framework/frontend-framework/blob/master/gulpfile.js)
* package.json "gulp-build-framework"-Pfad anpassen (aktuellste Version setzen!): "build-framework": "https://github.com/frontend-framework/build-framework.git#5.x.x",
=> /node_modules löschen und `yarn install` ausführen 

## Folders
* /app nach /src umbenennen
* /layout nach /layouts umbennen
* create /src/pages and move all pages (except index.html) there
* move /components, /layouts, /scaffolding to /src

## Files
* change all *.html extensions to *.hbs in /pages, /components, /layouts, /layouts/includes, /pages (Mac Tool: https://mrrsoftware.com/namechanger/) (Windows ???)

## Template Engine
* rename /src/index.html to /src/index.hbs and copy new indexr source from repo (or edit file if Indexr was customized)
* rename all /pages to *.hbs and refactor content to match YAML structure and change partial include to HBS, see https://github.com/frontend-framework/frontend-framework/blob/master/src/pages/01layout.01grid.hbs for a demo
* rename all HTML files from /layouts, /pages, /components into *.hbs

## Search & Replace 

Order of exceution is critical!!!!! Not done yet. Ask @janrembold

* Search & Replace Zetzer includes to HBS partials (WITH variables)
```
REPLACE: \{\{= *ftf\.include\( *"(\.\/)?(.*)\.html"([ ,]*(\{.*\}))? *\) *\}\}
INTO: {{include "$2" script='$4'}}
```
* Search & Replace Zetzer includes to HBS partials (WITHOUT variables)
```
REPLACE: \{\{= *ftf\.include\( *"(\.\/)?(.*)\.html" *\) *\}\}
INTO: {{> $2 }}
```
* Search & Replace Zetzer to HBS expressions
```
REPLACE: \{\{ *\= *ftf\.(.*\S) *\}\}
INTO: 
```

## Scripts

## SASS