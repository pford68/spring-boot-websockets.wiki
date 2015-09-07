## How to Enable WebSockets with Stomp in A Spring Boot Application

### Steps
1. Add dependencies for stomp and websockets to the build file.
1. Create the value object classes.
1. Create the controller(s).
  * These are endpoints for the publishers and subscribers.
  * I think a method would tend to be both:  you want published messages would have to be broadcast to subscribers.
1. Create a websocket configuration.
1. Create the typical Spring Boot driver class. 


### Dependencies
```gradle
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:1.2.5.RELEASE")
    }
}

...

dependencies {
    compile("org.springframework.boot:spring-boot-starter-websocket")
    compile("org.springframework:spring-messaging")
    ...
}
```

### Controller
* The controller is annotated with ``@Controller``, not ``@RestController``.
* As with REST services, each endpoint is annotated with a path.
   * But in this case, the annotation is ``@MessageMapping`` instead of ``@RequestMapping``.
   * A ``@SendTo`` annotation specifies the channel to publish the message to form the endpoint:
     ``@SendTo("/topic/greetings")``.
   * The return value is the message to be published.
     * As with the RestControllers, it can be a POJO instead a String
     * The framework converts to the POJO to JSON for you.


### WebSocket Configuration
* Create a configuration class (annotated with ``@Configuration``) for the websocket configuration.
* Also annotate it with ``@EnableWebSocketMessageBroker``.
* The class should extend AbstractWebSocketMessageBrokerConfigurer.
  * Override configureMessageBroker() to set the base path for the websocket endpoints.

    ```java
    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic");
        registry.setApplicationDestinationPrefixes("/app");
    }
    ```

  * Override registerStompEndpoints() to set the path to each endpoint. 

    ```java
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/hello").withSockJS();
    }
    ```


