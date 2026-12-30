# Car Rental System

A console-based Java project that I built to practise Object-Oriented Programming (OOP) and collections.

## Features

- View available cars
- Rent a car for a number of days
- See the total price before confirming
- Return a rented car

## Concepts Used

| Concept | Where it is used |
|---|---|
| Encapsulation | Private fields in `Car`, `Customer` and `Rental`, accessed through methods |
| Composition | `Rental` links a `Car` and a `Customer` |
| Collections | `ArrayList` stores cars, customers and rentals |

## Class Overview

- `Car`: car details, price calculation and availability
- `Customer`: customer ID and name
- `Rental`: car, customer and number of days
- `CarRentalSystem`: renting, returning and the menu
- `Main`: adds sample cars and starts the menu

## How to Run

Requires JDK 8 or later. With `Main.java` in `src/in/roushan/`, run these from the project root:

```bash
javac -d out src/in/roushan/Main.java
java -cp out in.roushan.Main
```

## Sample Cars

| ID | Car | Price per day |
|---|---|---|
| C001 | Toyota Camry | $60 |
| C002 | Honda Accord | $70 |
| C003 | Mahindra Thar | $150 |

## Planned Improvements

- Validate rental days and non-numeric input
- Add a customer only after the rental is confirmed
- Use `BigDecimal` for prices
- Store data in a database

## Author

**Roushan Kumar**: [GitHub](https://github.com/roushankumar086) | [LinkedIn](https://linkedin.com/in/roushan-kumar-086)
