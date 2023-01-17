Application code is divided into two
* Spring Boot (Java)
* Angular 8

## Spring Boot 
Divided into two parts (Authentication and API's)

Project package structure:
* config: Configuration for Security, Aysnc, Scheduler, Cors etc..
* authorization: Role based authorization check for users
* controller: Request mapping for API's
* service: Logic implementation for the requests
* entity: DB table doa classes
* repository: DB query implementation
* model: Classes for custom request and response
* jwt: This package deals with Authentication of user and security
* startup: This will check for all the required db entries required for application, inserts if not available
* dummyData: This package contains logic for creating sample data
  
I have used **Spring Security with JWT**  
* Every time request enters it passes through Security configuration for check if URL pattern requires authentication (WebSecurityConfig.class)
* Request Filter: This screens every request and check if the token is valid (JwtRequestFilter.class)

**AuthenticationEventListener** is configured to work asynchronously in background to check if password entered by user is invalid, if so the **user is locker after 3 wrong tries**.

I have configured application to be **resilience in case the DB failure**, even though the db connection is not established\failed the application will try to make a connection until 30 seconds even after that if attempts are unsuccessful error is thrown.

**log4j** is configured for logging with cyclic files after certain size, configuration available under **resources** folder.

All application properties are available in **application.yml** under **resources** folder.

## Angualr 8

Project package structure:
* components: Contains commonly used UI elements across pages
* model: Response doa classes for accessing response objects
* Pages: Contain Pages that are used in UI
* service: Contains API's for accessing micro-services, request interceptor and global service used to enable\disable navbar
* assets: This folder contains all images that are used in application

**API's host url can be configured from globalVariables.ts** 