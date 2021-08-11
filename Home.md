# Circuit Breaker with java resilience4j
Implementing circuitBreaker pattern


Steps to create a pura java8 application:
1. mvn archetype:generate -DgroupId=stami.ray.ariba
   -DartifactId=CircuitBreakerJava
   -DarchetypeArtifactId=maven-archetype-quickstart
   -DinteractiveMode=false

 2. In the Maven project, you specify the main class details by updating the pom.xml file. The stami.ray.ariba.App class in the project is the main class that will      be executed when you execute the JAR file.

3. mvn clean package

4. Use the Maven Local repository to run your Java SE Maven application:
   - mvn exec:java -Dexec.mainClass="stami.ray.ariba.App"

5. Execute the JAR file with following commands:
   - cd target
   - java -jar CircuitBreakerJava-1.0-SNAPSHOT.jar 

Official link which I have used: https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Maven_SE/Maven.html#overview


#CircuitBreaker with springboot resilience4j
