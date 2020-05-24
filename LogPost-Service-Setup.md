Here are instructions to setup LogPost SpringBoot Service

1) Make changes in application.properties file as per your environment 

```xml

spring.application.name=logpost-ws
spring.devtools.restart.enabled=true

#enable security as needed
security.basic.enabled=false


#Log file name
logging.file.name=logpost-ws.log

#Change port to any available port. If using discovery service and API gateway, leave this to 0
server.port=0

#Change discovery service URL as per your environment
eureka.client.service-url.defaultZone=http://xxx.xxx.xxx.xxx:45601/eureka/

#maintain below configuration -only if using zipkin
spring.zipkin.base-url=http://xxx.xxx.xxx.xxx:9411
spring.zipkin.sender.type=web
spring.sleuth.sampler.probability=1
#--- end zipkin ---
```


2) Assuming you have LogStash installed and running, configure logstash to pick log output from logpost service. Add below configuration in input and output blocks of logstash.conf file

```xml
input{
	file{
	type=>"logpost-ws-log"
	path=>"<complete-path>/logpost-ws.log"
	}
}

output{
	if [type] == "logpost-ws-log"{
	elasticsearch{
		hosts => ["xxx.xxx.xxx.xxx:9200"]
		index => "logpost-ws-log-%{+YYYY.MM.dd}"
	}
	}
}
```

3) If you wish to host service as a docker container, configure port# in dockerfile as needed. Build using maven and run below command to create image:

```xml
docker build --rm -f "Dockerfile" -t logpost:latest "."`
```
After this you can use docker commands to tag and push to docker registry - if required OR run using docker run command.
_Assuming you have docker engine installed_

4) This project is using Zuul API Gateway and Eureka discovery service. These can be changed easily if using any other API Gateway or discovery service 


[LogPost Overview](https://github.com/dhapola/LogPost/wiki/LogPost-Overview)

[LogPost Service Setup](https://github.com/dhapola/LogPost/wiki/LogPost-Service-Setup)

[Android Client Setup](https://github.com/dhapola/LogPost/wiki/Android-Client-Setup)

[WebClient Setup](https://github.com/dhapola/LogPost/wiki/WebClient-Setup)
