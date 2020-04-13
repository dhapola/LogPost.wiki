We have a pretty solid toolset with LogStash, ElasticSearch and Kibana that are used for consolidating logs from multiple sources, indexing them and providing visualizations that help in resolving problems in distributed applications. However, collecting and consolidating log information from mobile applications and front-end JavaScript heavy applications is challenging. 

LogPost provides a framework to collect and consolidate log messages from different client apps. LogPost leverages ELK stack to index, store, search and visualize these logs to aid in getting insights into application execution flow via log messages posted by apps.

LogPost consists of following components:
* LogPost Service – a microservice implemented using Java Springboot framework. This can be hosted as a docker image using provided dockerfile or otherwise – this is published
* Class library for Android native apps using Java – this is published
* Class library for iOS using Swift – this is under development
* JavaScript file – this is under development

 
Architecture of LogPost
![LogPost Architecture](https://github.com/dhapola/LogPost/blob/master/images/logpost_arch.png)


LogPost Android framework uses android native Log class to post messages on Logcat and also sends these messages to LogPost services using message queue implemented using Looper, Handler classes in a separate worker thread without blocking UI Thread. 

![LogPost Android Looper Message Queue](https://github.com/dhapola/LogPost/blob/master/images/logpost_android_looper.png)