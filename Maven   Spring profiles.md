# Maven Profiles

## Test Profiles
* skip-tests
* unit-tests
* integration-tests
* all-tests

## Repository Layer Profiles
* jpa
* spring-data

## Webapp Profiles
* all-wars
* api-war

# Spring Profiles
* embedded (default profile)
* mysql
* test-data (default profile)

# Example Maven Commands
* mvn clean install -Pspring-data,all-tests
* mvn tomcat7:run-war -Pspring-data,all-wars -Dspring.profiles.active=embedded,test-data
* mvn tomcat7:run-war -Pspring-data,api-war -Dspring.profiles.active=mysql,test-data

# Webapp context URLs
* http://localhost:8080/api/
* http://localhost:8080/gwt/
* http://localhost:8080/struts/
* http://localhost:8080/apidocs/