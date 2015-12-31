# Maven Profiles

## Test Profiles
* skip-tests
* unit-tests
* integration-tests
* all-tests

## Webapp Profiles
* all-wars
* api-war

# Spring Profiles
## Database Profiles
* embedded (default profile) (uses an embedded h2 database)
* mysql

## Test Data Profiles
* test-data (default profile) (creates sample Flashcards, Tags, User)
* minimal-test-data (creates a User record only)

## Repository Layer Profiles
* spring-data (default profile)
* jpa
* cassandra

## Security Profiles
* security-http (default profile) (uses Basic Auth)
* security-oauth

# Example Maven Commands
## Build commands
* mvn clean install -Pskip-tests
* mvn clean install -Pall-tests

## Running apps via tomcat7 plugin
### Loads all the wars in Tomcat 
* mvn tomcat7:run-war -Pall-wars

JPA
* mvn tomcat7:run-war -Pall-wars -Pskip-tests -Dspring.profiles.active=embedded,test-data,jpa,security-http
* mvn tomcat7:run-war -Pall-wars -Pskip-tests -Dspring.profiles.active=embedded,minimal-test-data,jpa,security-http

Spring Data
* mvn tomcat7:run-war -Pall-wars -Dspring.profiles.active=embedded,minimal-test-data,spring-data,security-http

Cassandra
* mvn tomcat7:run-war -Pall-wars -Pskip-tests -Dspring.profiles.active=cassandra,security-http

## Loads only the API war in Tomcat
* mvn tomcat7:run-war -Papi-war -Pskip-tests
* mvn tomcat7:run-war -Papi-war -Pskip-tests -Dspring.profiles.active=embedded,test-data,jpa,security-http
* mvn tomcat7:run-war -Papi-war -Pskip-tests -Dspring.profiles.active=embedded,test-data,spring-data,security-oauth
* mvn tomcat7:run-war -Papi-war -Pskip-tests -Dspring.profiles.active=embedded,minimal-test-data,spring-data,security-http
* mvn tomcat7:run-war -Papi-war -Pskip-tests -Dspring.profiles.active=embedded,minimal-test-data,jpa,security-http
* mvn tomcat7:run-war -Papi-war -Pskip-tests -Dspring.profiles.active=mysql,test-data,spring-data,security-http
* mvn tomcat7:run-war -Papi-war -Pskip-tests -Dspring.profiles.active=mysql,test-data,jpa,security-http
* mvn tomcat7:run-war -Papi-war -Pskip-tests -Dspring.profiles.active=cassandra,minimal-test-data,security-http

# Webapp context URLs
* http://localhost:8080/api/
* http://localhost:8080/gwt/
* http://localhost:8080/struts/
* http://localhost:8080/apidocs/