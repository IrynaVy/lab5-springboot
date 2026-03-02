# Лабораторна робота №5
## Spring Boot + MySQL + REST API

### Мета
Розробити простий REST API на базі Spring Boot з використанням Spring Data JPA та MySQL. Реалізувати модель сутності, репозиторій та контролер для виконання базових CRUD‑операцій.

---

## Використані технології
- Java 17
- Spring Boot 3.x
- Spring Web
- Spring Data JPA
- MySQL Server 8.0
- Maven

---

## Структура проєкту
src/main/java/com/example/lab5 
├── Lab5Application.java 
├── model 
│    └── User.java 
├── repository 
│    └── UserRepository.java 
     └── controller 
     └── UserController.java

Запуск
Через Maven: mvn spring-boot:run
Через IDE (IntelliJ IDEA) — запуск класу Lab5Application

Додавання користувачів через Postman
Перевірка доданих користувачів на Postman або у браузері
URL: http://localhost:8080/api/users
