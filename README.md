# E-commerce micro-services with Spring Cloud

An e-commerce back end split into independent Spring Boot services: customers, products and bills, with service discovery, centralized configuration and an API gateway.

**Stack:** Java 21 · Spring Boot 3.5 · Spring Cloud (Eureka, Config Server, Gateway, OpenFeign) · Spring Data JPA · Spring Data REST · H2

## Architecture

| Service | Port | Role |
|---|---|---|
| `discovery-service` | 8761 | Eureka server: services register here and find each other |
| `config-service` | 9999 | Spring Cloud Config Server, serves the files of `config-repo/` in this repository (dev and prod profiles) |
| `customer-service` | 8081 | Customers, exposed as a REST API with Spring Data REST and projections |
| `inventory-service` | 8082 | Products, exposed as a REST API with Spring Data REST |
| `billing-service` | 8083 | Bills and bill items; calls the customer and inventory services through OpenFeign to return a complete bill |
| `gateway-service` | 8888 | Spring Cloud Gateway, routes requests to services found in Eureka |

Each business service has its own H2 database and loads sample data at startup.

## Run it

Start the services in this order (each one with `mvn spring-boot:run` from its folder, or from your IDE):

1. `discovery-service`
2. `config-service`
3. `customer-service`
4. `inventory-service`
5. `billing-service`
6. `gateway-service`

Then:

- Eureka dashboard: `http://localhost:8761`
- Customers: `http://localhost:8081/api/customers`
- Products: `http://localhost:8082/api/products`
- A full bill with its customer and products: `http://localhost:8083/bills/1`

## Screenshots

![Eureka](images/eureka.PNG)
![Customers](images/cl1.PNG)
![Products](images/products.PNG)
![Bill](images/fact1.PNG)
