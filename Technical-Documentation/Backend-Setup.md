## Installation
Change directory to `backend`
```
cd backend
```
Install pip dependencies from `requirements.txt`
```
pip install -r requirements.txt
```

## Developing

Please setup black formatting before committing to the project. pip will install the black package you need for formatting, please install the relevant black [extension(vscode)](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter) / [plugin(jetbrains)](https://www.jetbrains.com/help/pycharm/reformat-and-rearrange-code.html#format-python-code-with-black) for your IDE

Turn on formatting on save. Choose the default python formatter as black. Here is an example settings.json for vscode:

```json
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
  },
  "black-formatter.importStrategy": "fromEnvironment",
```