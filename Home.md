# GameSdk wiki

### 1. UTILS API
* **TangSdk.prototype.appendURI**  
  > append one param to URL

  **Params**  
    - url: source url
    - key: params key
    - value: params value

  **Example**
``` javascript
   var key = 'foo';
   var value= 'bar';
   var baseURL = 'www.example.com';
   var retURL = appendURI(baseURL, key, value);
   retURL: 'www.example.com?foo=bar';
```
* **TangSdk.prototype.makeQuery**  
  > querystring one object

  **Params**  
    - object: Object to be converted

  **Example**
``` javascript
    var obj = {foo: 1, bar: 2};
    var ret = makeQuery(obj);
    ret: 'foo=1&bar=2';
```
* **TangSdk.prototype.parseQuery**  
  > parse url

  **Params**  
    - url: src url, if url is empty. parse window.location.href

  **Example**
``` javascript
    var url = 'www.example.com?a=1&b=2';
    var ret = parseQuery(url);
    ret: {a: 1, b: 2};
```
* **TangSdk.prototype.getUUID**  
  > create one UUID

  **Params**  

  **Example**
``` javascript
    var ret = getUUID();
    ret: 'xxxxxxx';
```
### 2. SNS API
   **Notice**
   *When you log in, the page needs a redirect. So can not get userInfo from onDone callback*
   *You need call isLogined interface to Judging whether the user is logged in by the return value*
* **TangSdk.prototype.wechatLogin**  
  > wechat login interface

  **Params**  
  - onDone: callback function
  - stub:   object: {appid: xxx, secret: xxx}, just for phoneGap APP

  **Example**
``` javascript
    wechatLogin(function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.weiboLogin**  
  > weibo login interface

  **Params**  
  - onDone: callback function
  - stub:   object: {appid: xxx}, just for phoneGap APP

  **Example**
``` javascript
    weiboLogin(function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.qqLogin**  
  > QQ login interface

  **Params**  
  - onDone: callback function
  - stub:   object: {appid: xxx}, just for phoneGap APP

  **Example**
``` javascript
    qqLogin(function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.shareWechat**  
  > Wechat share interface
  > just for phoneGap App

  **Params**  
  - title: share title.
  - desc: describe what you did.
  - thumbnail: share thumbnail
  - onDone: callback function
  - stub:   object: {appid: xxx}

  **Example**
``` javascript
    shareWechat('test title', 'test description', 'http://www.tangide.com/thumbnail.png', 
    function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    }, {appid: xxx});
```
* **TangSdk.prototype.shareWeibo**  
  > Weibo share interface

  **Params**  
  - message: describe what you did.
  - thumbnail: share thumbnail
  - onDone: callback function
  - stub:   object: {appid: xxx}, just for phoneGap App

  **Example**
``` javascript
    shareWeibo("I've got 100 points and you're here to try.", 'http://www.tangide.com/Game-screen screenshot.png', 
    function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.shareQzone**  
  > Qzone share interface

  **Params**  
  - summary:   describe what you did.
  - title:     share title
  - thumbnail: one pic URL
  - onDOne:    callback function
  - stub:   object: {appid: xxx}, just for phoneGap App

  **Example**
``` javascript
    shareQzone("I've got 100 points and you're here to try.", 'tangram GameCenter',
 'http://www.tangide.com/Game-screen screenshot.png', 
    function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.isLogined**  
  > Judging whether the user is logged in

  **Params**  
    NONE

  **Return**
```javascript
    //success
    {code: 0, message: 'success', data: {
      id: 'xxxx',
      name: 'xxx',
      image: 'http://xxxxx.png',
      provider: '',  //wechat/wechat-mobile/weibo/qq
      gender: 'xxx'//男/女
    }};
    //fail
    {code: -1, message: err}
```

  **Example**
``` javascript
    isLogined( function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
```
### 3. APPS API
* **TangSdk.prototype.saveAppData**  
  > save appdata for current user, limit size:10KB

  **Params**  
  - data:   data you want to save
  - onDone: callback function

  **Example**
``` javascript
    saveAppData({foo: 'xxx', bar: 'yyy'}, function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.loadAppData**  
  > load current appdata for current user

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    saveAppData({foo: 'xxx', bar: 'yyy'}, function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
    loadAppData(function(ret) {
        // ret: {code: 0/-1, message: xxx, data: {foo: 'xxx', bar: 'yyy'}}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.loadAppData**  
  > load current appdata for current user

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    saveAppData({foo: 'xxx', bar: 'yyy'}, function(ret) {
        // ret: {code: 0/-1, message: xxx, data: xxx}
        console.log(JSON.stringify(ret));
    });
    loadAppData(function(ret) {
        // ret: {code: 0/-1, message: xxx, data: {foo: 'xxx', bar: 'yyy'}}
        console.log(JSON.stringify(ret));
    });
```

### 4.

