# GameOn

### Find your players. Organise the game. Get your game on.

**A sports matchmaking, game organisation and social platform that makes recreational sport easier to arrange.**

[Overview](#overview) · [Features](#features) · [How it works](#how-gameon-works) · [My contributions](#my-contributions) · [Tech stack](#tech-stack) · [Run locally](#getting-started)

---

## Overview

### The problem

Organising a recreational sports game is often harder than playing it. Players may struggle to find enough available teammates or opponents, while organisers rely on scattered messages to find participants, manage responses and determine who will actually show up. Last-minute withdrawals can leave teams incomplete, and there may be no simple way to keep track of games and connect with other players afterward.

### The solution

**GameOn** is a web-based sports matchmaking and management platform designed to bring this process into one place. Organisers create game listings specifying the sport, format, skill level, time, venue and available places. Players discover suitable games, request to join and confirm their attendance. The platform manages participation through deadlines, notifications and a last-call process that helps fill places before a game begins.

Beyond organising games, GameOn offers player profiles, social posts, follows, comments and match results so that players can stay connected through their shared interest in sport.

### The value

By connecting game discovery, participation management and social interaction, GameOn reduces the manual coordination involved in arranging games, helps organisers respond to changes in availability and gives players a single platform for finding and participating in local sports activities.

**Project status:** Completed university capstone project (2026) · Four-person team · Functional academic prototype. This repository is a personal fork of the team project.

## Features

| Area | Capabilities |
| - | - |
| **Game discovery & creation** | Create and browse listings by sport and format, with venue, timing, capacity and position details. |
| **Joining & invitations** | Request to join games, review incoming requests, and invite mutual followers. |
| **Attendance management** | Confirm participation before deadlines; automatically release unconfirmed spots and finalise listings. |
| **Last-call system** | Notify eligible pending players of openings shortly before lock-in, allowing available spots to be claimed. |
| **Game lifecycle** | Time-driven transitions between open, confirmed, cancelled and completed listings, governed by attendance, capacity and deadlines. |
| **Notifications** | Event-driven and scheduled reminders for requests, invitations, confirmations, last-call, results and other activity. |
| **Social experience** | Profiles, following, posts, likes, comments, post visibility controls and blocking. |
| **Results & profiles** | Record match results and maintain sport-specific player records. |
| **Maps & weather** | Venue map, weather forecast and playability information using public services. |
| **Moderation** | Reporting, moderation actions and account controls. |

## How GameOn works

A typical game follows this flow:

1. **Create:** An organiser selects a sport and format, schedules a venue and time, and sets the relevant positions and player capacity.

2. **Discover and join:** Players browse eligible listings, submit join requests, and can be accepted by the organiser.

3. **Confirm attendance:** Accepted players confirm that they will attend during the defined confirmation window. Scheduled processes handle reminders and missed deadlines.

4. **Fill remaining places:** Unconfirmed spots are released. The last-call process helps organisers offer remaining places to eligible pending players.

5. **Lock in:** The application checks participation and finalises the listing as confirmed or cancelled according to its business rules.

6. **Play and share:** After a game, the organiser can record the result and participants can continue interacting through the social feed.

The core workflows include safeguards for capacity, overlapping games, attendance deadlines and player eligibility.

## My contributions

As part of GameOn's four-person development team, I was primarily responsible for the core game-management use cases, spanning listing creation, discovery, participation, attendance confirmation and game finalisation. My work focused on translating functional requirements into consistent business rules, integrated workflows and tested application behaviour.

- **Core Game Management:** Developed and refined key workflows, including game listing creation, discovery, join requests, scheduling conflicts, invitations and participant management.

- **Game Lifecycle & Last-Call:** Designed and implemented attendance confirmation, deadline enforcement, participant replacement and automatic listing finalisation, including handling exceptions and edge cases.

- **Requirements & System Integration:** Translated functional specifications into application behaviour, resolved inconsistencies in business rules and aligned workflows across the frontend, backend and SQL Server database.

- **Notifications & Automation:** Improved event-driven notifications, scheduled reminders, contextual messaging and navigation between related features.

- **Testing & Validation:** Tested business rules, identified edge cases and validated end-to-end workflows through automated tests and practical demonstrations.

- **AI-Assisted Development:** Used **Amazon Kiro** and **ChatGPT** to support implementation, debugging and testing, while defining requirements, reviewing outputs and validating functionality.

These are contributions within a collaborative group project, not a claim of sole authorship of the complete application.

## Tech stack

| Layer | Technology |
| - | - |
| Backend | **Java 21**, **Spring Boot 3.2.5**, Spring MVC |
| Web UI | Thymeleaf, HTML, CSS, JavaScript, Bootstrap |
| Data access | Spring Data JPA / Hibernate, HikariCP |
| Database | Microsoft SQL Server locally; Azure SQL used as a shared database during team development and testing |
| Schema management | Flyway SQL migrations |
| Authentication and access | Spring Security 6 |
| Maps and weather | Leaflet / OpenStreetMap and Open-Meteo integration |
| Testing | JUnit, Spring Boot Test, Mockito |
| Build | Maven Wrapper |
| Development workflow | Git/GitHub, with AI-assisted development using Amazon Kiro and ChatGPT |

GameOn follows a layered Spring Boot structure: controllers handle web requests, services implement business rules, repositories manage data access, and scheduled tasks automate time-sensitive processes. The application lives in the `gameon/` directory, with SQL Server schema migrations under `gameon/src/main/resources/db/migration/`.

For a detailed breakdown, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Getting started

### Requirements

- **JDK 21**

- **Microsoft SQL Server** (Developer or Express edition is suitable for local evaluation)

- A SQL Server administration tool, such as **SQL Server Management Studio (SSMS)**

- Git

- Internet access for the initial Maven dependency download and external map/weather services

The repository includes the Maven Wrapper, so a separate Maven installation is normally unnecessary.

### Local SQL Server setup

The original project used a local SQL Server database named `GameOnOfficial`. A shared **Azure SQL** database was also used for group integration and testing during development, but the setup below does **not** depend on that environment.

**1. Clone the repository and enter the application folder**

```bash
git clone https://github.com/lihlumelomgijima-glitch/GameOn-CodeSphere.git
cd GameOn-CodeSphere/gameon
```

**2. Create a local database**

Connect to your local SQL Server instance in SSMS and create a database:

```sql
CREATE DATABASE GameOnOfficial;
```

The application includes versioned database migrations in `src/main/resources/db/migration/`. The development profile enables **Flyway** for schema setup. Use an account with appropriate permission to create/alter tables during initial setup.

**3. Configure the SQL Server connection**

The `dev` profile reads the following environment variables. In PowerShell, for example:

```powershell
$env:SPRING_PROFILES_ACTIVE = "dev"
$env:SPRING_DATASOURCE_URL = "jdbc:sqlserver://localhost:1433;databaseName=GameOnOfficial;encrypt=true;trustServerCertificate=true"
$env:SPRING_DATASOURCE_USERNAME = "<your-sql-server-username>"
$env:SPRING_DATASOURCE_PASSWORD = "<your-sql-server-password>"
```

Replace the placeholders with your **own local SQL Server credentials**. The example URL assumes SQL Server accepts TCP connections on port `1433`; named instances or other ports require adjusting the URL. If you use Windows Authentication, you will need an appropriate JDBC configuration rather than the username/password example shown here.

**4. Start the application**

From the `gameon/` directory, run:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS/Linux, use `./mvnw spring-boot:run` with equivalent environment variables and a reachable SQL Server instance.

Open [**http://localhost:8080/login**](http://localhost:8080/login) when startup completes. The shared group demo database and its sample game records are not bundled with this repository.

> **Security:** Never commit personal SQL Server credentials, connection secrets, `.env` files or access tokens. Do not use the repository's example credentials for a real deployment.

### Run tests

From `gameon/`:

```powershell
.\mvnw.cmd test
```

On macOS/Linux, use `./mvnw test`.

## Notes and limitations

- **Academic prototype:** GameOn was built and demonstrated as a capstone project, not deployed as a public production service. Its checked-in authentication configuration uses a plaintext password encoder and requires security hardening before use with real accounts.

- **External dependencies:** Maps and weather information rely on public third-party services and an internet connection.

- **Uploaded files:** Images are stored on the application filesystem; persistent storage paths need configuration for any deployment.

## Team and acknowledgements

**GameOn — CodeSphere, university capstone project (2026)**

Developed collaboratively by **Lihlumelo Mgijima, Robert Lloyd, Gerard Mc Loughlin and Zane Griesel**.

- [Original team repository](https://github.com/CodeSphereNMU/GameOn-CodeSphere)

- This repository is a personal fork highlighting my involvement in the project.

---


**Get your game on.**

