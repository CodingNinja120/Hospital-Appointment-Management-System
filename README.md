# Hospital Appointment Management System (advanced)
Java 17+, Spring Boot 4, Spring Security, JPA, H2 or MySQL.

Run: `mvn spring-boot:run`, then open http://localhost:8080

| Login | Password | Rights |
|---|---|---|
| admin | admin123 | everything |
| reception | desk123 | patients and appointments (no adding doctors, no delete) |

MySQL: set your password in application-mysql.properties, then run
`mvn spring-boot:run -Dspring-boot.run.profiles=mysql`

API docs: http://localhost:8080/swagger-ui.html

Features: login with roles, doctor timings and fee, free 30-minute slots, double-booking check,
reschedule (API), cancel, complete, validation, web page.

Demo project: passwords are plain text and CSRF protection is off. Change both before real use.
