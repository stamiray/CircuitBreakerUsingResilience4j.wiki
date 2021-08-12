# Circuit Breaker with java resilience4j
Implementing circuitBreaker pattern


Steps to create a pure java8 application:
1. mvn archetype:generate -DgroupId=stami.ray.ariba
   -DartifactId=CircuitBreakerJava
   -DarchetypeArtifactId=maven-archetype-quickstart
   -DinteractiveMode=false

 2. In the Maven project, you specify the main class details by updating the pom.xml file. The stami.ray.ariba.App class in the project is the main class that will be executed when you execute the JAR file.

3. mvn clean package

4. Use the Maven Local repository to run your Java SE Maven application:
   - mvn exec:java -Dexec.mainClass="stami.ray.ariba.App"

An official link to create java application: https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Maven_SE/Maven.html#overview


# CircuitBreaker with springboot resilience4j
  To run spring-boot project use this command
  - mvn spring-boot:run

Two microservices circuitBreakerDemo calling demoData. CircuitBreaker is implemented in circuitBreakerDemo service.
Make sure 8081,8082 ports are free.

  
## An official link for Circuit Breaker using Resilience4j:https://resilience4j.readme.io/docs/circuitbreaker
