# Xeon JS Frontend Configuration.

Xeon JS is to be configured in the xeon entry file.
The whole xeon workflow can be configured using ```xeon.config();``` function.
```js
xeon.config(<xeon-element>, <target-element>);
```
```<xeon-element>``` is the element that will be rendered to the ```<target-element>```.

The ```<target-element>``` is a single html parent element which will be selected by document selector functions like ```document.getElementById("id");```.

The ```<xeon-element>``` can be a XEON element or HTML Element or a Xeon XSET(Xeon Stack Element Tree).

### Some Basic Example :
```js
/**
 * Xeon Config using xeon element.
 */
xeon.config(
    xeon.createElement("div", {}, "Hello World"),
    document.getElementById("root")
);

/**
 * Xeon Config using xeon XSET.
 */
xeon.config(
    xeon.createElement("div", {}, xeon.XSET({
        h1: {
            text: "Hello World"
        }
    })),
    document.getElementById("root")
);
```
The ```<xeon-element>``` can also be an object if you are using routing module (pre-included).
```js
/**
 * Xeon Config using Routing Module.
 */
xeon.config([
        // { path: <URL-path-with-parameters>, src: <absolute-path-to-the-file> },
        { path: "/", src: "/src/index.js" },
        { path: "/about", src: "/src/about.js" },
    ],
    document.getElementById("root")
);
```

# Xeon JS Backend Configuration.
The Backend service can also be configured.
The configurations will stay at the ```package.json``` file. Create a new entry named ```xeon-config``` in the ```package.json``` file, and make it an object.

### * All configured items are shown bellow.
```json
{
  "name": "xeon_app",
  "version": "1.0.0",
  "description": "",
  "main": "",
  "scripts": {
    "start": "xeon-script start",
    "prod": "xeon-script start -prod"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "xeonjs": ""
  },

  // Configuration goes here.
  "xeon-config": {
    "HOST": "localhost",
    "PORT": 5000,
    "ASSETS_DIR": "./assets",
    "SOURCE_DIR": "./src",
    "PROTECTED_ROUTES": "./src/protected",
    "XEON_ENTRY_FILE": "./index.js",
    "HTML_FILE": "./index.html",
    "IGNORED_FILES": []
  }
}

```







