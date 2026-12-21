# VKART Development Progress

VKART is a single-vendor, multi-category e-commerce learning project built with React, Java 21, Spring Boot and MySQL.

## Repository
- GitHub repository: `fullstack-ecommerce`
- Main branch: `main`
- Initial commit: `90fb498`

## Day 3: Project Initialization (21 December 2026)

### Status summary
Tasks 1 to 7 are completed. Task 8 (this report) is in progress until this file is pushed. Day 4 has not been started.

### Assigned tasks
| Task | Topic | Status |
|---|---|---|
| 1 | Create the VKART project folder | Completed |
| 2 | Initialize the React frontend with Vite | Completed |
| 3 | Initialize the Spring Boot backend with Spring Tools Suite | Completed |
| 4 | Create the `vkart_db` MySQL database | Completed |
| 5 | Configure Spring Boot and MySQL connectivity | Completed |
| 6 | Run and verify frontend, backend and MySQL together | Completed |
| 7 | Connect the project to GitHub | Completed |
| 8 | Day 3 recap and progress report | In progress |

### Environment
- Java 21, Node.js v24.22.0, npm 11.19.1, MySQL 8.0.46
- Spring Boot 4.2.1 with Maven Wrapper
- React 19 with Vite 8 (JavaScript)

### What exists now
- `frontend/`: Vite React project with dependencies installed.
- `backend/`: Spring Boot project with Spring Web, Spring Data JPA, MySQL Driver and Validation.
- Database `vkart_db` created successfully in MySQL with **zero tables**. Tables are planned for Day 4.
- Shared settings in `backend/src/main/resources/application.properties`.
- Database credentials are stored in `application-local.properties`, which is excluded from Git. A `local` profile is activated through the IDE run configuration.

### Testing results
Performed and passed:
- Frontend development server on port 5173: default page, counter and live reload verified.
- Maven Wrapper compilation completed successfully (BUILD SUCCESS, Java 21).
- Backend starts on port 8080 and connects to `vkart_db` through the `local` profile.
- MySQL (3306), backend (8080) and frontend (5173) ran together successfully. The frontend and backend were then shut down cleanly, while MySQL remained running.
- Git ignore rules verified, 25 files reviewed before the first commit, secret file confirmed absent from GitHub.

Not yet verified:
- Automated tests. The generated test class has not been run.
- REST API endpoints. None are implemented yet.
- Frontend-backend integration. The React app and Spring Boot app run side by side but are not connected yet (Axios and CORS come later).

### Errors and solutions
- "Failed to configure a DataSource": expected before database configuration. Fixed with the `local` profile and datasource settings.
- Two XML validation messages in `pom.xml`: IDE-only, the Maven build succeeds. Unresolved, to be revisited.
- Terminal closed by accident: the Vite server was restarted and all checks passed.

### Security notes
- Database passwords and other secrets must never be committed to GitHub.
- `application-local.properties` is ignored by Git, but it lives in `src/main/resources`. Maven copies that folder into a built JAR, so **a JAR built on a development machine could contain the local database credentials**. Do not share or deploy such a JAR until this is resolved, for example by excluding the file from packaging in `pom.xml` or by supplying credentials through environment variables or an external configuration file.

### Concepts learned
npm, Vite, React, `package.json`, `package-lock.json`, hot module replacement, Maven, Spring Boot starters, `@SpringBootApplication`, embedded Tomcat, JDBC, HikariCP, Spring profiles, `ddl-auto`, `.gitignore` for secrets, Git staging, commits and pushing.

### Day 3 concept assessment
Practice assessment score: 43.5 / 50 (87%).

### Open items
1. Resolve the `pom.xml` XML validation messages (IDE-only).
2. Decide `spring.jpa.open-in-view` on Day 4 or Day 6.
3. Resolve the JAR credential packaging risk before any packaging or deployment.
4. Verify the automated tests. The generated test needs a database and the `local` profile.
5. Optional: add a safe `application-local.properties.example` template.

### Day 3 interview questions
1. What is the difference between `dependencies` and `devDependencies`? Runtime libraries versus development-only tools.
2. What does `@SpringBootApplication` do? It combines configuration, auto-configuration and component scanning.
3. How do you keep a database password out of Git? Use an ignored profile file or environment variables.
4. What is the difference between `git add`, `git commit` and `git push`? Stage changes, save a local snapshot, upload to the remote.
5. What is a connection pool? A set of reusable database connections that avoids opening a new one per request.

### Proposed Day 4
Database tables, entities and relationships. Not started. Waiting for explicit confirmation.