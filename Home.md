## Welcome to Zetta!

![Zetta logo](http://www.zettajs.com/images/logos/zetta-logo.png)

>**An API-First Platform for the Internet of Things**

### Get started

* **Learn about Zetta**

    * [Official overview](https://github.com/zettajs/zetta/wiki/Overview)
    * [FAQ](https://github.com/zettajs/zetta/wiki/Frequently-Asked-Questions)

* **Start coding now!** 

    * **NEW!** [Zetta tutorials](https://github.com/zettajs/zetta-tutorials)
    * [Hello, World!](https://github.com/zettajs/zetta/wiki/Quick-Start)
    * [Model a simple state machine](https://github.com/zettajs/zetta/wiki/Mock-Device)
    * [Build mock LED device](https://github.com/zettajs/zetta/wiki/LED-Device)

* **Learn from Zetta videos** 

    * **NEW!** [Building with Zetta: Webcast series](https://github.com/zettajs/zetta/wiki/Zetta-Videos)

* **Connect to the Zetta community!**

    * [zetta-discuss](https://groups.google.com/forum/#!forum/zetta-discuss)
    * [Share IoT projects](http://www.zettajs.org/projects/)

### Run everywhere

Zetta is an open source platform built on Node.js for creating Internet of Things servers that run across geo-distributed computers and the cloud. Zetta combines REST APIs, WebSockets and reactive programming – perfect for assembling many devices into data-intensive, real-time applications.

```javascript
var zetta = require('zetta');

zetta()
 .name('beaglebone')
 .link('http://cloud.herokuapp.com')
 .listen(3000);
```

### API every Thing

Zetta turns any device into an API. Zetta servers communicate with microcontrollers like Arduino and Spark Core giving every device a REST API both locally and in the cloud. Zetta's [reactive hypermedia](http://en.wikipedia.org/wiki/Reactive_hypermedia) design marries [reactive programming](http://en.wikipedia.org/wiki/Reactive_programming) with [Siren hypermedia APIs](https://github.com/kevinswiber/siren) so that you can assemble distributed systems of devices that communicate and react via APIs.

```javascript
GET /servers/321/devices/123
Host: cloud.herokuapp.com
Accept: application/vnd.siren+json

{
  "class": [
   "device"
  ],
  "properties": {
   "id": "123",
   "type": "arm",
   "name": "Robot Arm",
   "state": "standby"
  },
  "actions": [{
   "name": "move-claw",
   "method": "POST",

...
```

### Code with Joy

Building Internet of Things systems is complex. Zetta provides helpful abstractions for increased developer productivity while also giving direct access to underlying protocols and conventions allowing you to focus on the big picture without losing track of the details so that you joyfully transform sensors, actuators and controllers into big, creative applications.

```javascript
module.exports = function(server) {
  var alarmQuery = server
    .from('office')
    .where({type: 'alarm'});
  var motionDetectorQuery = server
    .from('warehouse')
    .where({type: 'motionDetector'});

  server.observe([alarmQuery, motionDetectorQuery],
    function(alarm, motionDetector) {
      motionDetector.on('motion', function() {
        alarm.call('activate', function() {});
      });
    });
}
```


