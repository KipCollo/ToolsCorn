# Express

Express is a minimal and flexible Node.js web application framework that provides a robust set of features to develop web and mobile applications. It facilitates the rapid development of Node-based Web applications. Following are some of the core features of Express framework:

1. Allows to set up middlewares to respond to HTTP Requests.
2. Defines a routing table which is used to perform different actions based on HTTP Method and URL.
3. Allows to dynamically render HTML Pages based on passing arguments to templates.

It is based on Node js Http module and connect components.Those components are are Middlewares.Can be used to build Web Apps and web services.

**Installing Express** - Install the Express framework globally using NPM so that it can be used to create a web application using node terminal.

1. Use the npm init command to create a package.json file for your application.This command prompts you for a number of things, such as the name and version of your application. You can simply hit RETURN to accept the defaults for most of them.
2. Now, install Express in the myapp directory and save it in the dependencies list.

```bash
npm init
npm install express
```

To install Express temporarily and not add it to the dependencies list:

```sh
npm install express --no-save
```

_TypeScript_ - Express is written in JavaScript and does not bundle its own type definitions. To use it with TypeScript, install TypeScript together with the community-maintained types for Express and Node.js (from DefinitelyTyped) as development dependencies:

```sh
npm install --save-dev typescript @types/express @types/node
```

## Creating WEB SERVER

```js
const express = require ("express");
const app = express();
const port =8000;

app.listen(port,callback function)
```

- NODEMON(Node Monitor): Helps in auto-updating changes in files.Should be installed globally.

```bash
sudo npm i -g nodemon
```

Instead of staring app with node you start with nodemon.i.e

```bash
nodemon index.js
```

### Request and Response

```js
app.get("/home", (req, res) => {
  console.log(req);
});
```

TODO Check on open ports:-

```bash
sudo lsof -i -P -n | grep LISTEN
```

```powershell
netstat -ano | findstr "LISTENING"
```
