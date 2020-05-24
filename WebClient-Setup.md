Here is setup guide for Web client using JavaScript:

1) Checkout logpost.js file
2) Edit logpost.js to change logpost service url
```xml
var BASE_SERVICE_URL = 'http://xxx.xxx.xxx.xxx:45600/';
```
3) Include logpost.js file in your web application 
```xml
<script type="text/javascript" src="logpost.js"></script>
```
4) Log messages to logpost services by calling below methods:
```xml
logInfo('info log message')
logWarn('warning log message')
logError('error log message')
```


[LogPost Overview](https://github.com/dhapola/LogPost/wiki/LogPost-Overview)

[LogPost Service Setup](https://github.com/dhapola/LogPost/wiki/LogPost-Service-Setup)

[Android Client Setup](https://github.com/dhapola/LogPost/wiki/Android-Client-Setup)

[WebClient Setup](https://github.com/dhapola/LogPost/wiki/WebClient-Setup)
