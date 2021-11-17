# Naming Guide

## HTML
- Use double quotes.
- All id's should start with "#". Class/id names should be lowercased with hyphens between words. (Example: `variable-name`)

## CSS
- Add semicolons after every property, including the last one.

## JavaScript
- Use single quotes.
- Variable names should be camel-cased. (Example: `variableName`)
- AirBnB Style Guide: https://github.com/airbnb/javascript
- Comment Javadoc Guide: https://en.wikipedia.org/wiki/JSDoc (only use @param and @return tags where applicable for functions)

# Formatter and Prettier Setups
## Installing VSCode Extensions
Please install the following VSCode extensions using the provided links or by searching in the extensions tab.
- HTML: ["HTML CSS Support"](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css)
    - Reference: https://code.visualstudio.com/docs/languages/html

- CSS: ["CSS Formatter"](https://marketplace.visualstudio.com/items?itemName=aeschli.vscode-css-formatter)

- JavaScript: ["Prettier"](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

## Settings.json
To find the `settings.json` file, in VSCode press `Ctrl + Shift + P` and search for "Preferences: Open Settings (JSON)". This should bring up an editing window for `settings.json`. If you still have trouble, then the path to `settings.json` can be found [here](https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations), since it depends on your OS.

Copy and paste the below into your `settings.json` file. This should trigger the formatting whenever you save your file, and also sets the default formatters to the extensions we want to use. By default, Prettier uses double quotes for JavaScript (which conflicts with ESLint's AirBNB style) therefore we change Prettier to use single quotes.
```
"editor.formatOnSave": true,
"[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[html]": {
    "editor.defaultFormatter": "vscode.html-language-features"
},
"[css]": {
    "editor.defaultFormatter": "aeschli.vscode-css-formatter"
},
"[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"files.insertFinalNewline": true,
```