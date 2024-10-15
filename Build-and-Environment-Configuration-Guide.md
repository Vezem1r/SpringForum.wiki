# Overview
This guide outlines the steps to build a Spring application and configure its environment, from setting up dependencies to configuring runtime environments. The target audience for this guide includes developers and DevOps engineers responsible for managing the lifecycle of the Spring project

# Prerquisites
* Java Development Kit (JDK) 21
* Apache Maven
* Docker compose

# Build
Run the build command to package your application:
```sh
./mvnw clean package
```

# Environment Configuration
Example environment configuration could be found in `.env.example` file. Common variables include:
```sh
| Name | Explanation |
|----------|:-------------:|------:|
| SPRING_DATASOURCE_USERNAME | Database Username |
| SPRING_DATASOURCE_PASSWORD | Database Password |
| SPRING_DATASOURCE_DB |  Database name |
| SUPPORT_EMAIL |  SMTP App Email |
| APP_PASSWORD | SMTP App Password |
| JWT_SECRET_KEY | Key for Bearer token generation |
| ADMIN_PASSWORD | Password for admin and guest accounts |
```
## SMTP Account
More info on how to create and setup SMTP could be found [here](https://support.google.com/mail/answer/185833?hl=en)

## JWT
JWT secret key could be generated using the following command:
```sh
openssl rand -base64 32
```

# Run
## DB
To bootstrap database execute the following command:
```sh
docker compose up -d
```
Otherwise you can create your database on your local or in cloud of your choise and configure environment variables accordingly.

## Execute
To execute simply execute jar file from target folder
```sh
java -jar target/forum-0.0.1-SNAPSHOT.jar 
```