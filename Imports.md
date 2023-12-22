```js
const papagoTranslate = require("papago-translate");

console.log(papagoTranslate);
// -> { version: "0.0.1", Papago: <Class> }
```

## `version` Property
It is the version of the NPM package that your program is using e.g. `"0.0.1"`.

## `Papago` Class
### Constructor
```js
papagoTranslate.Papago({
  save_device_id: Boolean = true,
  user_agent: String = "PapagoTranslate NPM (https://www.npmjs.com)"
});
```
`save_device_id`: Boolean (Default = `true`) ~ Whether you want to save the device ID. If `true`, the package will generate the device ID once and will use it for all the requests.  
`user_agent`: String (Default = `"PapagoTranslate NPM (https://www.npmjs.com)"`) ~ User-Agent header that the package will use for all the requests. You can set a custom header in case the default is banned or another reason.
### Properties
```js
Papago.device_id: String | undefined = undefined;
Papago.version: String = "";
Papago.user_agent: String = "PapagoTranslate NPM (https://www.npmjs.com)";
```
`device_id`: String | undefined (Default = `undefined`) ~ If `save_device_id` is set to `true` when initializing Papago class, the value of this property will be the random device ID string generated otherwise always undefined.  
`version`: String (Default = `""`) ~ This is a private property and you should never touch it unless you understand the actual code. This is the version of Papago translator and is usually empty when initialized. This property only gets filled properly when any method that interacts with Naver Papago website (i.e. HTTP method) is used. When any HTTP method is used once and is successful, the package saves the version permanently and it will never try to retrieve the version again from the website since it is saved in the Papago class.  
`user_agent`: String (Default = `"PapagoTranslate NPM (https://www.npmjs.com)"`) ~ User-Agent for all the requests. If no custom User-Agent is provided, the package will resort to Default agent.  