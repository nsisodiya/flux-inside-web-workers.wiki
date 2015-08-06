Origin
=======
Large frontend codebase is difficult to manage. We can separate frontend code into UI Layer and BL Layer. I have wrote a long blogpost on this topic - https://medium.com/@nsisodiya/flux-inside-web-workers-cc51fb463882, Business Layer (BL) layer can be executed inside Web workers. BL Layer and UI Layer need a medium of communication.

BL Layer and UI Layer can communicate with each other using postMessage API. This is ok, but what about the browsers who do have support of Web workers. In this case, BL Layer and UI Layer can communicate using a "shared event bus or message broker".

Lets have a 3rd case, when BL Layer is executing on server. Then BL Layer and UI Layer can communicate using XMLHTTPRequest or WebSocket.

So we now have 4 methods of communication. 

"Bridge" is a wrapper over all 4 methods. In this blog, we will be examining minimum API needed for this communication.

Basic Idea
==========
"Bridge" is basically a communication API for so that - One JavaScript Code can communicate to another JavaScript Code running in same or different environment.

"Bridge" is basically a communication wrapper over some isolated code. This isolated code can present anywhere. An Application can have multiple Bridge.

Usage
=====
Bridge is created mainly for UI-BL Layer communication, but It can be useful in many places. The baseline idea is one JavaScript code can communicate to another JavaScript code.

Implementation 
==============
current master branch contains partial implementation.
* Worker - done - https://github.com/nsisodiya/flux-inside-web-workers/blob/master/js/common/BLLayerLoader.js
* Local - done - https://github.com/nsisodiya/flux-inside-web-workers/blob/master/js/common/BLLayerLoader.js
* WebSocket - TODO

API
====
I am currently working on its implementation. Comment/Suggest any changes. https://github.com/nsisodiya/flux-inside-web-workers/issues/2

                UI-BL Layer Bridge

     UI Layer      <------------->          BL Layer


* Bridge will use == "websocket or XMLHTTPRequest" when BL is executing on Server
* Bridge will use == "postMessage API" when BL is executing in WebWorker
* Bridge will use == "internal pubsub" when BL is executing directly on UI Thread.

```js
import BLLayerLoader from 'BLLayerLoader';

var bridge = BLLayerLoader.load({
  url: 'http://cdnserver.com/dist/worker.bundle.js',
  method: "Local"
});

var bridge = BLLayerLoader.load({
  url: './dist/worker.bundle.js',
  method: "Local"
});

var bridge = BLLayerLoader.load({
  url: 'http://cdnserver.com/dist/worker.bundle.js',
  method: "Worker"
});

or

var bridge = BLLayerLoader.load({
  url: 'ws://apiserver.com/app',
  method: "WebSocket"
});

or

var bridge = BLLayerLoader.load({
  url: 'https://apiserver.com/api',
  method: "XMLHttpRequest"
});
```
### .getBLBridge
UI Layer call ```BLLayerLoader.load``` method to load BLLayer. It return bridge variable which will be used in UI Layer. BL Layer also need ```bridge``` variable. In order to get ```bridge``` variable, you need use ```.getBLBridge``` method.

```js
//ON BL Layer
var bridge = BLLayerLoader.getBLBridge();
```

### .isBridgeReady
Because we need to load remote script, we cannot use bridge in sync way. ```isBridgeReady``` is a parameter which can check that bridge is ready to use or not.

```js
bridge.isBridgeReady // boolean - true/false
```

### .onReady method
It accept callback and fire when bridge is ready, if bridge is already ready then it fire immediately
```js
bridge.onReady(callback)
```
if bridge is not ready, you can subscribe but you cannot publish anything.
bridge may or may not hold messages in queue. [To be decided]


### .on method

```on``` method is used to subscribe events. Please note that this is not equivalent to EventBus. In EventBus, you can publish or subscribe events. but In ```bridge``` we have two ends. Message published at one end will be delivered to other end.

BL Layer may subscribe to some events with some callbacks but your BL layer cannot publish those event, It is UI Layer who will publish those events. 

Similarly UI Layer may subscribe to some events with some callback but your UI layer cannot publish those events, It is the BL Layer who will publish those events.

```js
var id = bridge.on("*", function(payload, sendBack){
  var newData = process(payload);
  sendBack(newData);
});
```

id will be used to unsubscribe.

```bridge.on(path, callback)``` it accept callback, whenever any message comes, it will be fired.
"*" means, get all messages !

### .post method
.post term is derived from .postMessage
```js
bridge.post(path, payload, callback)
```
* path is like /actions/Store/etc, string
* payload is any object
* callback - executed when other layer sendBack some data.

### .off method

```js
bridge.off(id)
```
Unsubscribe, receiving message !

### Example 1 = UI Layer need some process on BL Layer
//On UI Layer
```js
bridge.post("/actions/add", {first: 3, second: 5}, function(data){
  console.log("Sum is - " + data);
});
```
//On BL Layer
```js
var id = bridge.on("/actions/add", function(payload, sendBack){
  var r = payload.first + payload.second; 
  sendBack(r);
});
```

### Example 2 = BL Layer need to send some data to UI Layer

//On UI Layer
```js
var id = bridge.on("/models/usersModel", function(payload , sendBack){
  console.log("User Information got Changed - ", payload);
  //sendBack is optional, sometimes we do not need to send anything to server.
});
```
//On BL Layer
```js
//Some code which deals with User Model, it may be anything.

function ChangeEmail(userModel, newEmail){
    userModel.email = userModel;
    bridge.post("/models/usersModel", userModel);
    //Third Parameter is not needed because client is not send anything back.
}
```

### Example 3 = UI Layer ask for Current State of Data on BL Layer

//On UI Layer
```js
bridge.post("/models/usersModel/get", {}, function(data){
  console.log("Current User Information is - ", data);
});
```
//On BL Layer
```js
bridge.on("/models/usersModel/get", function(payload, sendBack){
    var userModel = SomeAPI.GetUserModel();
    sendBack(userModel)
});
```


### Example 4 = Real Time Chat

//On UI Layer
```js
bridge.on("/message/chat", function(payload, sendBack){
  console.log(payload.user + ":" +  payload.text);
});

$("#sendButton").click(function(){
    var text = $("input#message").val();
    bridge.post("/server/message", text);
});
```

//On BL Layer on Server
```js
bridge.on("/server/message", function(payload, sendBack){
   bridge.post("/message/chat", {
         user: userInfo.userName,
         text: payload
    });
});
```


### Subscribing multiple paths

```js
bridge.on("/actions/*", function(payload, sendBack){
  var newData = process(payload);
  sendBack(newData);
});
```
### Questions.

* What happens when there are multiple subscriptions and every subscription want to send something.
  *  To Be Decided
* How this code will get to know that what is path it captured
```js
bridge.on("/actions/*", function(payload, sendBack){ 
//How this code will get to know that what is path it captured ?
// is it /actions/addTodo or /actions/removeTodo
});
```


Suggestions/Comment
======================

* https://github.com/nsisodiya/flux-inside-web-workers/issues/2