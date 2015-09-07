## How to Enable WebSockets with Stomp in A Spring Boot Application

### Steps
1. Add dependencies for stomp and websockets to the build file.
1. Create the value object classes.
1. Create the controller(s).
  * These are endpoints for the publishers and/or subscribers.
  * In the example, the same endpoint is used for both publishing and subscribing.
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
