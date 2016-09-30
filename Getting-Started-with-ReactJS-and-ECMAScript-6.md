## Abstract

ReactJS is a powerful front-end framework. The documentation written for ECMAScript 5 is very usable. However, there is no ECMAScript-6 version which the fifth graders can understand what the hell happens.

As there are lots of poor-written articles/tutorials, this article aims to introduce ReactJS and ECMAScript 6 with explanation in Layman's terms.

## Before doing anything...

First of all, we need to install Node.js packages.

```
npm install \
	node-sass \
	babel-cli \
	babel-preset-react \
	babel-preset-es2015 \
	babel-loader \
	babel-plugin-transform-es2015-modules-amd \
	webpack \
	react \
	react-dom \
	eventemitter3 \
	moment \
	underscore \
	marked \
	jquery
```

where:

* all `babel-*` packages are required for basic compilation just with **Babel**,
* `babel-plugin-transform-es2015-modules-amd` is to allow the AMD pattern (e.g., `require`),
* `webpack` is to deal with easing the compilation process,
* `react` and `react-dom` are required for **ReactJS**.

While using just **Babel** is possible, **Webpack** makes lives easier without involving **Gulp**.

Then, we prepare an initial build procedure. Here is the basic configuration for **Webpack** (`webpack.config.js`).

```js
var webpack = require('webpack');

module.exports = {
    entry: './static/jsx/app.jsx',
    output: {
        path:     './static/js',
        filename: 'app.js',
    },
    module: {
        loaders: [
            {
                test: /\.jsx$/,
                loader: 'babel-loader',
                exclude: /node_modules/,
                query: {
                    presets: ['es2015', 'react']
                }
            }
        ]
    },
    stats: {
        colors: true
    },
    devtool: 'source-map'
};
```

## Let's go with a sample application

#### Step 1: Create a simple HTML page

Let's say we create a HTML file at `./app.html`.

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8"/>
    <title>App</title>
</head>
<body>
    <div id="container"></div>
    <script src="static/js/app.js"></script>
</body>
</html>
```

#### Step 2: Create the entry point

The entry point will be at `./static/jsx/app.jsx`.

```jsx
import React              from 'react';
import ReactDOM, {render} from 'react-dom';
import Main          from './ui/Main.jsx';

ReactDOM.render(<Main />, document.getElementById('container'));
```

Note that this example uses the extension `.jsx` for all **ECMAScript 6** scripts.

#### Step 3: Create the main UI

The entry point will be at `./static/jsx/ui/Main.jsx`.

```jsx
import React from 'react';

export default class Main extends React.Component {
    render () {
        return <p>Sample</p>;
    }
}
```

where `export default <reference>;` is equivalent to `module.exports = <reference>;`.

#### Step 4: Build the code.

Run:

```
node_modules/webpack/bin/webpack.js --progress --watch
```

where `--watch` will recompile when there are changes to watched files.

## Remember these...

* When you pass caller's instance method to the depended object, make sure you bind the reference of that method to the caller object. For example,

```jsx
import React from 'react';

class Person extends React.Component {
    render() {
        return (
            <div className="person" data-house="{this.props.house()}">
                {this.props.name}
            </div>
        );
    }
}

class House extends React.Component {
    constructor(name) {
        super();
        this._name = name;
    }
    name() {
        return this._name; // NOTE without "bind(this)", this "this" will refer to a Person object.
    }
    render() {
        return (<Person house={this.name.bind(this)} name="Lamza"/>);
    }
}
```

* Use jQuery

```jsx
var $ = require('jquery');
```

## More Readings

* [Babel 6](https://babeljs.io/blog/2015/10/29/6.0.0
* [ECMAScript 6 Features](https://github.com/lukehoban/es6features)
* [React and Babel 6](https://babeljs.io/blog/2015/06/07/react-on-es6-plus)
* [React Reusable Components](https://facebook.github.io/react/docs/reusable-components.html)
* [EventEmitter](https://github.com/primus/eventemitter3)