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

