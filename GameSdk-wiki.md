### 1. base API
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
    - onDone: callback function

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
* **TangSdk.prototype.likeApp**  
  > inc one like for current app

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    likeApp(function(ret) {
        // ret: {code: 0/-1, message: xxxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.cancelLikeApp**  
  > dec one like for current app

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    cancelLikeApp(function(ret) {
        // ret: {code: 0/-1, message: xxxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.unlikeApp**  
  > inc one unlike for current app

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    unlikeApp(function(ret) {
        // ret: {code: 0/-1, message: xxxx}
        console.log(JSON.stringify(ret));
    });
```
* **TangSdk.prototype.getHighScore**  
  > get current rank

  **Params**  
  - onDone: callback function
  - limit: limit return records, default 100 

  **Example**
``` javascript
    getHighScore(function(ret) {
        // ret: {code: 0/-1, message: xxxx, data: {
            userid: 'xxx',
            name: 'xxx',
            imgae: 'xxx',
            gender: '男/女',
            score : 'xxx',
            location: 'user comeing from'
        }}
        console.log(JSON.stringify(ret));
    }, 10);
```
* **TangSdk.prototype.saveScore**  
  > save score

  **Params**  
  - score: game score
  - onDone: callback function

  **Example**
``` javascript
    saveScore(10, function(ret) {
        // ret: {code: 0/-1, message: xxxx}
    });
```
* **TangSdk.prototype.loadScore**  
  > load current user play history

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    loadScore(function(ret) {
        // ret: {code: 0/-1, message: xxxx, data: {
          appid: 'xxx', //current appid
          highScore: 'xxx',
          scores: [{time: xxx, score: xxx}, [time: yyy, score: xxdasd]]
       }}
    });
```
* **TangSdk.prototype.getPlayerStatis**  
  > load current user statis

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    getPlayerStatis(function(ret) {
        // ret: {code: 0/-1, message: xxxx, data: {
        like: 0/1,
        unlike: 0/1,
        star: 0/1,
        favorite: 0/1
       }}
    });
```
* **TangSdk.prototype.addFavorite**  
  > Add current app to user favorites list

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    addFavorite(function(ret) {
        // ret: {code: 0/-1, message: xxxx}
    });
```
* **TangSdk.prototype.removeFavorite**  
  > remove current app from user favorites list

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    removeFavorite(function(ret) {
        // ret: {code: 0/-1, message: xxxx}
    });
```
* **TangSdk.prototype.expired**  
  > determine whether the current link expires

  **Params**  
  - onDone: callback function

  **Example**
``` javascript
    expired(function(ret) {
        if(ret.code !== 0) {
            //error handler
            return;
        }
        if(ret.data === true) {
            //expired
        }
        else {
           //normal 
       }
    });
```
* **TangSdk.prototype.restartGame**  
  > restart game, The server deletes the score and time information on the link 

  **Params**  
  *NONE*

  **Example**
``` javascript
    restartGame();
```
* **TangSdk.prototype.saveTeamScore**  
  > save team score  

  **Params**  
   - score: team score
   - onDone: callback function

  **Example**
``` javascript
    saveTeamScore(1000, function(ret) {
       // ret: {code: 0/-1, message: xxxx}
   });
```
* **TangSdk.prototype.getTeamMaxScore**  
  > get current team highest score  

  **Params**  
   - onDone: callback function

  **Example**
``` javascript
    getTeamMaxScore(function(ret) {
       // ret: {code: 0/-1, message: xxxx, data: 100}
   });
```
* **TangSdk.prototype.listTeamRank**  
  > list team rank  

  **Params**  
   - date: toDateString, etc: Date.toDateString()
   - limit:  limit return number
   - onDone: callback function

  **Example**
``` javascript
    listTeamRank(Date.toDateString(), 10, function(ret) {
       // ret: {code: 0/-1, message: xxxx, data: [
      {userid: 'xxx', name: 'xxx', image: 'xxx', gender: 'xxx', maxScore: 'xxx'}
    ]}
   });
```
# How to use sdk
``` javascript
     var instance = GameSDK.getInstance();
     instance.saveScore(10, function(ret) {
      
     });
     //etc
```