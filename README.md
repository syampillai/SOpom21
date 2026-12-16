# SOpom21
## A simple base POM file for Java 21 projects.

This doesn't include any jar dependencies, but this can be used as a parent POM in your Java 21 projects.  
It defines a set of properties to make sure that latest maven plugins are used.  
It also provides the basic set up required to publish your project to Maven Central.  

Just use this as the parent POM like:
```xml
  <parent>
    <groupId>com.storedobject</groupId>
    <artifactId>so-pom21</artifactId>
    <version>2.0.0</version>
    <relativePath/>
  </parent>
```