# Maven Profiles

## Test Profiles
* skip-tests
* unit-tests
* integration-tests
* all-tests

## Repository Layer Profiles
* jpa
* spring-data (default)

## Webapp Profiles
* all-wars
* api-war

# Spring Profiles
* embedded (default profile) (uses an embedded h2 database)
* mysql
* test-data (default profile) (creates sample Flashcards, Tags, User)
* minimal-test-data (creates a User record only)

# Example Maven Commands
## Build commands
* mvn clean install -Pjpa,skip-tests
* mvn clean install -Pspring-data,skip-tests
* mvn clean install -Pspring-data,all-tests
* mvn clean install -Pjpa,all-tests

## Running apps via tomcat7 plugin
* mvn tomcat7:run-war -Pall-wars -Dspring.profiles.active=embedded,test-data
* mvn tomcat7:run-war -Pall-wars -Dspring.profiles.active=embedded,minimal-test-data
* mvn tomcat7:run-war -Papi-war -Dspring.profiles.active=embedded,test-data
* mvn tomcat7:run-war -Papi-war -Dspring.profiles.active=embedded,minimal-test-data
* mvn tomcat7:run-war -Papi-war -Dspring.profiles.active=mysql,test-data

# Webapp context URLs
* http://localhost:8080/api/
* http://localhost:8080/gwt/
* http://localhost:8080/struts/
* http://localhost:8080/apidocs/