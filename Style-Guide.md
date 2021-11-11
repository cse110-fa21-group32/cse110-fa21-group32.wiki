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

# Formatter and Prettier Setups
Inside VSCode, you can use the Format Document command `Shift+Alt+F` to format the entire file or Format Selection `Ctrl+K Ctrl+F` to just format the selected text. Alternatively, you can enable formatting the entire file whenever you save by going to VSCode Settings > Formatting and enable **Format on Save**.

## HTML
- Install ["HTML CSS Support"](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css) extension on VSCode.

    - Reference: https://code.visualstudio.com/docs/languages/html

## CSS
- Install ["CSS Formatter"](https://marketplace.visualstudio.com/items?itemName=aeschli.vscode-css-formatter) extension on VSCode.

## JavaScript
- Install ["Prettier"](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

## Settings.json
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
"prettier.singleQuote": true
```