Welcome to the Movie-Ticket-Management-System wiki!

# Movie Ticket Notification Service

This is a simple service with a single method inside the controller to return a string as a notification to other services that are communicating with this service.

* URL 

    localhost:8081/notification

* Port
     
     8081


* application.properties file

```
spring.application.name = movie-ticket-notification

server.port = 8081
```


# Movie Ticket Eureka Server

This is the Eureka Server used for the Service Discovery

* URL 

	localhost:8761

* Port 

	8761
	
* application.properties

	```
	spring.application.name = naming-server
	server.port = 8761
	eureka.client.register-with-eureka=false
	eureka.client.fetch-registry=false
	```
