We have a pretty solid toolset with ELK Stack (LogStash, ElasticSearch and Kibana) that we have been using to consolidate logs from multiple sources, index, analyze and providing visualizations. Together, these help in resolving problems in distributed applications or microservices running on Kubernetes clusters. However, collecting and consolidating log information from mobile applications and front-end JavaScript heavy applications remain a challenge. LogPost provides a mechanism to extend ELK stack capabilities for user facing applications. 

LogPost provides a framework to collect and consolidate log messages from different client apps. LogPost leverages ELK stack to index, store, search and visualize these logs to aid in getting insights into application execution flow via log messages posted by apps.

LogPost consists of following components:
* LogPost Service – a microservice implemented using Java Springboot framework. This can be hosted as a docker image using provided dockerfile or otherwise
* Class library for Android native apps using Java
* Class library for iOS using Swift – this is under development
* JavaScript library for web front-end apps

 
**LogPost Architecture**
![LogPost Architecture](https://github.com/dhapola/LogPost/blob/master/images/logpost_arch.png)

**LogPost Android Framework**<br>
LogPost Android framework uses android native Log class to post messages on Logcat and also sends these messages to LogPost services using message queue implemented using Looper, Handler classes in a separate worker thread without blocking UI Thread. 

![LogPost Android Looper Message Queue](https://github.com/dhapola/LogPost/blob/master/images/logpost_android_looper.png)

**JavaScript Library** <br>

JavaScript library uses base XMLHttpRequest (aka XHR) to make AJAX REST POST calls to log messages to logpost service
Important Note - Most modern browsers and web servers prevent cross-orgin requests (CORS). Cross origin calls would need to be enabled at logpost service, API gateway and discovery service levels depending on how you host this service.


[LogPost Overview](https://github.com/dhapola/LogPost/wiki/LogPost-Overview)

[LogPost Service Setup](https://github.com/dhapola/LogPost/wiki/LogPost-Service-Setup)

[Android Client Setup](https://github.com/dhapola/LogPost/wiki/Android-Client-Setup)

[WebClient Setup](https://github.com/dhapola/LogPost/wiki/WebClient-Setup)

