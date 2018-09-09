# Overview
This document will point out how this project structure can be interchange between component based project structure and micro-services project structure.
The sample of micro-services project structure developed from this project structure will be attached after finished.

## Component Based Project
This structure is suitable for most of projects since:
1. There is only one web application as final product.
2. Easy to develop or deploy to server.

## Micro-services Project
This structure is suitable for large size or performance optimized project:
1. Each component runs in independent JVM and communicates each other or web application via JMS, e.g. **RabbitMQ** or **ActiveMQ**.
2. The number of instances of each group might be different due to the demands.

# Project Structure
## Component Based Project
This is the example of component based project with 2 components User Management and Authentication.
![Component Based Project Structure](https://drive.google.com/uc?export=view&id=1jJDhzFQluWnLoJ3ESBxFAyynoCblErZl)

There are some main points in this project structure:
1. Normal component contains three sub-projects, **shared** - includes the common models and interfaces, **service** - includes the main business logic and database process and **webapp* - contains the REST API definitions and build service request.
2. **service** and **webapp** depends on shared and do not depend on each other.
3. Main web application will consumes both **service** and **webapp** of all necessary components.

## Micro-services Project


# Workflow
## Component Based Project
![Component Based Workflow](https://drive.google.com/uc?export=view&id=1vH-L0nIJDyLCp9P75xePxKBt4Odw8px7)

## Micro-services Project

