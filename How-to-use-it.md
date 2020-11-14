# Usage:
* ### As a cli:
```js
"use strict";

let brainfucker = require("./BrainFucker.js");

const src = ">+++++++++[<++++++++>-]<.>+++++++[<++++>-]<+.+++++++..+++.[-]>++++++++[<++++>-]<.>+++++++++++[<++++++++>-]<-.--------.+++.------.--------.[-]>++++++++[<++++>-]<+.";

brainfucker.exec(src, (e, o) => {
    console.log(e || o);
});
```
* ### On Electron.js

Main.js
***
```js
const { app, BrowserWindow } = require('electron')

function createWindow () {
  const win = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      nodeIntegration: true
    }
  })

  win.loadFile('index.html')
  win.webContents.openDevTools()
};
app.whenReady().then(createWindow)
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit()
  }
});
app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow()
  }
});
```
***

index.html

`Note`: To make sure brainfucker.js works, you need to be sure node integration is `true` on Main.js

The `index.html` page looks as follows:
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
    <meta http-equiv="Content-Security-Policy" content="script-src 'self' 'unsafe-inline';" />
</head>
<body>
    <h1><script>
   var bf = require('./src/BrainFucker.js');
   const helloworld = "+[-[<<[+[--->]-[<<<]]]>>>-]>-.---.>..>.<<<<-.<+.>>>>>.>.<<.<-.";

   brainfucker.exec(helloworld, (e, o) => {
    document.write(o);
   });
</script></h1>
</body>
</html>
```

This will return Hello world from brainfuck in <h1> element


and that's it

Bye ![Bye!](https://i.pinimg.com/originals/ca/0a/b7/ca0ab7e1b96e7871eb6d5a34857ed697.gif)


