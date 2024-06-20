## Dependencies 
Make sure you have [node.js](https://nodejs.org/en/download) installed. Run `npm -v` to verify it's installed.

## Installation 

From project root, change directory to `frontend`
```
cd frontend
```

install project packages using `npm`
```
npm install
```

install `include-media`
```
npm install include-media --save-dev
```

## Developing  

Please setup the linter before committing to the project. 
NPM will install the esLint package you need for linting the package, please install the relevant eslint [extension(vscode)](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) / [plugin(jetbrains)](https://www.jetbrains.com/help/idea/eslint.html#ws_js_eslint_activate) for your IDE

Turn on formatting on save. Choose the default formatter as esLint.
Here is an example settings.json for vscode:
```json
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
```

## Run

To run the project 
```
npm run electron:serve
```

From the last step you can either use the electron app or open the browser to [localhost:8080](http://localhost:8080)