# NextStop – Tourism Web Platform

A web application for browsing and booking tours, built with **Java 21**, **Spring Boot 3** and **PostgreSQL**.
The project focuses on clean architecture: separate layers, SOLID principles and design patterns applied to real problems of the domain.

## Features

- **Tour catalog** with filtering done directly in the database, and detail pages showing the weather forecast for the destination.
- **Bookings**: create and cancel bookings, with a history on the user's dashboard.
- **Dynamic pricing**: early bird, group and seasonal discounts, selected automatically for each booking.
- **Tour add-ons**: guide, insurance and meals.
- **Notifications** triggered by booking events.
- **Admin panel**: create, edit, clone, activate/deactivate and delete tours.
- **Accounts and roles**: registration, login, and separate access for tourists and administrators.

## Tech stack

| Area | Technologies |
|---|---|
| Backend | Java 21, Spring Boot 3.3, Spring MVC, Spring Data JPA, Bean Validation |
| Security | Spring Security 6, BCrypt password hashing, CSRF protection, role-based authorization |
| Database | PostgreSQL 16, versioned migrations with Flyway |
| UI | Thymeleaf (server-side rendering) |
| Infrastructure | Docker Compose (PostgreSQL + pgAdmin), Maven |

## Architecture and design patterns

The application is organized in layers: `web` (controllers, DTOs) → `domain` (services, models, repositories) → database.

| Pattern | Where it is used |
|---|---|
| **Strategy** | Price calculation: standard, early bird, group discount, seasonal |
| **Observer** | Booking events trigger notifications and update the available seats |
| **Command** | Creating and cancelling bookings as separate operations |
| **Decorator** | Add-ons on top of a tour (guide, insurance, meals) and their price |
| **Facade** | `BookingFacade` hides the steps of a booking behind a single method |
| **Composite** | The tour itinerary, made of activities and groups of activities |
| **Adapter** | Integration with the OpenWeather weather service |
| **Factory Method / Abstract Factory** | Creating tour types (adventure, beach, cultural) and notifications |
| **Prototype** | Cloning an existing tour from the admin panel |
| **Singleton** | Application configuration |

## Running locally

You need **Java 21**, **Maven** and **Docker**.

```bash
# 1. Start the database (PostgreSQL on port 5433 and pgAdmin on 5050)
docker compose up -d

# 2. Start the application (Flyway migrations run automatically)
mvn spring-boot:run
```

The application runs at http://localhost:8080.
Test accounts are created by the migration `src/main/resources/db/migration/V2__seed_data.sql`.

Configuration can be changed through environment variables (see `.env.example`). The default values are meant for local development only.

## Project structure

```
src/main/java/com/tourism/
├── config/        # Spring Security configuration
├── domain/        # models, repositories and services
├── patterns/      # design patterns, grouped by category
├── security/      # loading users for authentication
└── web/           # controllers and DTOs
src/main/resources/
├── db/migration/  # Flyway migrations
└── templates/     # Thymeleaf pages
```
