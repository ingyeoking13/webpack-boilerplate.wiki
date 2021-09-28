# babel

command 
```js
npm install @babel/core @babel/cli @babel/preset-env --save-dev
```
후 devDependencies 확인

```js
npx babel [filename]
```

babel-polyfill
```js
npm install --save core-js@3
```

babel.config.json 작성
```json
{
    "presets": [
        [
            "@babel/preset-env",
            {
             "targets" : { 
                 "ie":11
             },
             "useBuiltIns" : "usage",
             "corejs" : {"version": 3, "proposals": true }
            }
        ]
    ],
    "plugins": []
}
```

# webpack

webpack 설치
```js
npm install webpack webpack-cli --save-dev
```

loader 설치
```js
npm install babel-loader css-loader file-loader sass-loader style-loader ts-loader url-loader --save-dev
```

plugin 설치
```
npm install html-webpack-plugin --save-dev
```

typescript 설치 + loader
```
npm install typescript ts-loader --save-dev
```

webpack.config.js
```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin')

module.exports = {
  mode: "development",
  entry: "./app.ts",
  output: {
    path: path.resolve(__dirname, 'dist/'),
    filename: "bundle.js",
  },
  module : {
    rules: [{
            test: /\.tsx?$/,
            use: 'ts-loader',
            exclude: /node_modules/,
        }, {
            test: /\.js$/,
            exclude: /node_modules/,
            use: {
                loader: 'babel-loader'
            }, 
        }, 
        {
        test: /\.s[ac]ss$/i,
        use: [
            // Creates `style` nodes from JS strings
            "style-loader",
            // Translates CSS into CommonJS
            "css-loader",
            // Compiles Sass to CSS
            "sass-loader",
        ],
    }, {
        test: /\.(png|jpe?g)$/,
        loader: 'url-loader',
        options: { 
            limit: 8000,
            name: '[path][hash].[ext]'
        },
        dependency: {not:['url']}, // url keyword enable
    } ,{
        test: /\.(svg)$/i,
        loader: 'file-loader',
        options : {
            name: '[path][name].[ext]',
        },
        dependency: {not:['url']}, // url keyword enable
    }, ], 
    },
    resolve: {
        extensions: ['.tsx', '.ts', '.js'],
    },
    devtool: "inline-source-map",
    plugins : [new HtmlWebpackPlugin(
        { template: 'template/index.html' }
    )]
}
```
