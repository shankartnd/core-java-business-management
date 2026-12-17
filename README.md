# Core Java OOP, Collections Framework & Exception Hierarchy

A Java 17 business-management engine demonstrating object-oriented design, records,
inheritance, abstract classes, generic collections, sorting/filtering with Streams
and Lambdas, custom checked/unchecked exceptions, and JUnit 5 tests.

## Domain
The sample application manages products and customer orders for a small store.
It deliberately keeps the business rules small and readable so each requested
Java concept is easy to identify.

## Requirements
- JDK 17+
- Maven 3.8+

## Run
```bash
mvn clean test
mvn package
java -cp target/classes in.rabtech.business.App
```

## Project structure
- `model`: abstract entity, product hierarchy, immutable records
- `repository`: generic in-memory repository and product/order repositories
- `service`: business rules and operations
- `exception`: checked and unchecked domain exceptions
- `App.java`: runnable demonstration
- `src/test`: JUnit 5 unit tests

## Concepts demonstrated
1. **Encapsulation:** private fields and validated constructors/setters.
2. **Inheritance:** `Product` and `ServiceProduct` extend `AbstractEntity`.
3. **Abstraction:** `AbstractEntity` defines the common entity contract.
4. **Records:** `Customer` and `OrderLine` are immutable data carriers.
5. **Collections:** generic `Repository<T, ID>` stores entities in a `LinkedHashMap`.
6. **Streams/Lambdas:** filtering, sorting, mapping, and aggregate calculations.
7. **Exceptions:** checked `InsufficientStockException`; unchecked
   `InvalidBusinessRuleException` and `EntityNotFoundException`.
8. **JUnit 5:** tests verify stock, validation, repository, and order rules.

## Example output
The demo creates products, searches the catalogue, and places an order.
