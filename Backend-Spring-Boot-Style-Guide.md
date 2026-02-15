# Spring Boot Backend Style Guide

This guide outlines standards for developing Spring Boot microservices and APIs. The goal is to enforce a clean separation of concerns, consistent API design, and testable code.

## Table of Contents
1. [Project Structure](#1-project-structure)
2. [Naming Conventions](#2-naming-conventions)
3. [Dependency Injection](#3-dependency-injection)
4. [Controller Layer](#4-controller-layer)
5. [Service Layer & Transactions](#5-service-layer--transactions)
6. [DTOs vs Entities](#6-dtos-vs-entities)
7. [Exception Handling](#7-exception-handling)

---

## 1. Project Structure

We follow a standard **Layered Architecture**. Do not put all logic in the Controller.

### Recommended Tree
```text
src/main/java/com/company/app/
├── config/           # Security, Swagger, CORS, AppConfig
├── controller/       # REST Controllers (Handling HTTP requests)
├── dto/              # Data Transfer Objects (Requests/Responses)
├── entity/           # JPA Entities (Database mapping)
├── exception/        # Custom exceptions & Global Handler
├── repository/       # Interfaces extending JpaRepository
├── service/          # Business logic
└── Application.java  # Main entry point
```

---

## 2. Naming Conventions

| Entity | Convention | Example |
| :--- | :--- | :--- |
| **Classes** | PascalCase | `UserService`, `ProductController` |
| **Variables/Methods** | camelCase | `findUserById`, `isValid` |
| **Constants** | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| **Interfaces** | Standard Name | `UserRepository` (Avoid `IUserRepo`) |
| **DB Tables** | snake_case | `user_orders`, `products` |
| **REST URLs** | kebab-case (Plural) | `/api/v1/user-profiles` |

### REST Endpoint Naming
Do not use verbs in URLs. Use HTTP methods to describe the action.

*   **❌ Bad:** `POST /api/createUser`
*   **✅ Good:** `POST /api/users`
*   **❌ Bad:** `GET /api/getAllProducts`
*   **✅ Good:** `GET /api/products`

---

## 3. Dependency Injection

### Constructor Injection Only
Avoid `@Autowired` on fields. Constructor injection makes testing easier (you can pass mocks) and ensures dependencies are immutable.

**❌ Bad (Field Injection):**
```java
@Service
public class UserService {
    @Autowired // Hard to test, allows state mutation
    private UserRepository userRepository;
}
```

**✅ Good (Constructor Injection):**
```java
@Service
public class UserService {
    
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

**✅ Good (Lombok Shortcut):**
```java
@Service
@RequiredArgsConstructor // Generates constructor for final fields
public class UserService {
    private final UserRepository userRepository;
}
```

---

## 4. Controller Layer

### 4.1 Keep Controllers "Thin"
Controllers should only handle:
1.  Parsing the request.
2.  Calling the Service.
3.  Returning the response.

**No business logic (calculations, validations) in Controllers.**

### 4.2 Use `ResponseEntity`
Always return `ResponseEntity<T>` to strictly control HTTP status codes.

```java
@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService productService;

    @GetMapping("/{id}")
    public ResponseEntity<ProductDTO> getProduct(@PathVariable Long id) {
        ProductDTO product = productService.getById(id);
        return ResponseEntity.ok(product);
    }

    @PostMapping
    public ResponseEntity<ProductDTO> createProduct(@RequestBody ProductDTO request) {
        ProductDTO created = productService.create(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }
}
```

---

## 5. Service Layer & Transactions

### 5.1 Business Logic Here
All validation, complex calculations, and multiple database calls happen here.

### 5.2 Transaction Management
Use `@Transactional` on methods that modify data (create, update, delete). Use `@Transactional(readOnly = true)` for fetch operations to improve performance.

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;

    @Transactional(readOnly = true)
    public List<Order> getAllOrders() {
        return orderRepository.findAll();
    }

    @Transactional
    public Order placeOrder(OrderDTO orderDto) {
        // Logic...
        return orderRepository.save(newEntity);
    }
}
```

---

## 6. DTOs vs Entities

**Never expose your JPA Entities directly in the Controller.**
Using Entities in the API creates a tight coupling between your database schema and your API contract. It can also lead to formatting issues (infinite recursion in JSON) and security leaks (exposing passwords).

**❌ Bad:**
```java
// Exposes DB structure directly
@GetMapping("/{id}")
public UserEntity getUser(@PathVariable Long id) { ... }
```

**✅ Good:**
```java
// Maps to a clean object
@GetMapping("/{id}")
public UserResponseDTO getUser(@PathVariable Long id) { ... }
```

Use a mapper library (like **MapStruct**) or manual mapping methods within the DTO class.

---

## 7. Exception Handling

### Global Exception Handler
Do not clutter controllers with `try-catch` blocks. Use `@RestControllerAdvice` to handle errors globally.

**❌ Bad:**
```java
@GetMapping("/{id}")
public ResponseEntity<?> getUser(@PathVariable Long id) {
    try {
        return ResponseEntity.ok(service.get(id));
    } catch (UserNotFoundException e) {
        return ResponseEntity.status(404).body(e.getMessage());
    }
}
```

**✅ Good:**

*1. Create a Custom Exception:*
```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String msg) { super(msg); }
}
```

*2. Throw it in Service:*
```java
public UserDTO get(Long id) {
    return repo.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("User not found"));
}
```

*3. Catch it Globally:*
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(HttpStatus.NOT_FOUND.value(), ex.getMessage());
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }
}
```

---

## 8. Logging

Use **SLF4J** (via Lombok `@Slf4j`) rather than `System.out.println`.

```java
@Service
@Slf4j
public class PaymentService {
    
    public void process() {
        log.info("Starting payment processing...");
        try {
            // logic
        } catch (Exception e) {
            log.error("Payment failed", e);
        }
    }
}
```