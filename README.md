[README (8).md](https://github.com/user-attachments/files/35572674/README.8.md)
# Inventory Management System – Lab 4

A Java-based inventory and purchasing management application that separates administrator employee management from employee inventory and customer transaction operations. Data is stored in local text files.

## Overview

The project models a small retail or stock-management workflow. An administrator can add and remove employee records. An employee can manage products, process customer purchases, accept eligible returns, and apply payments to purchase operations.

The design uses a common `Record` interface and an abstract `Database` class to share record persistence and lookup behavior.

## Features

### Administrator operations

- Add employee records.
- Prevent duplicate employee IDs.
- List all employees.
- Remove employees by ID.
- Save employee data on logout.

### Employee and inventory operations

- Add products with product ID, name, manufacturer, supplier, quantity, and price.
- Prevent duplicate product IDs.
- List products.
- List customer purchasing operations.
- Check product availability before purchase.
- Decrease stock quantity after a successful purchase.
- Record customer SSN, product ID, and purchase date.
- Return eligible products within a 14-day period.
- Increase stock quantity after a successful return.
- Reject returns outside the allowed period or before the purchase date.
- Mark purchase operations as paid.
- Save product and transaction records on logout.

### Persistence and design

- Abstract file-backed database implementation.
- Record serialization through line representations.
- Search records by unique keys.
- Separate database classes for employees, products, and customer purchases.
- Test/demo classes for exercising the application logic.

## Technology stack

- Java
- Java date/time API (`LocalDate`)
- Java file I/O and collections
- Object-oriented programming
- Apache NetBeans project structure
- Apache Ant

The project archive includes sample text data and NetBeans build configuration. Check the project properties for the configured Java platform before building.

## Project structure

```text
Lab4/
├── Employees.txt
├── Products.txt
├── CustomersProducts.txt
├── build.xml
├── manifest.mf
├── nbproject/
└── src/
    └── lab4/
        ├── AdminRole.java
        ├── EmployeeRole.java
        ├── EmployeeUser.java
        ├── EmployeeUserDatabase.java
        ├── Product.java
        ├── ProductDatabase.java
        ├── CustomerProduct.java
        ├── CustomerProductDatabase.java
        ├── Database.java
        ├── Record.java
        ├── Test.java
        └── InventorySystemExtendedTest.java
```

## Architecture

### Core abstractions

| Class | Responsibility |
|---|---|
| `Record` | Defines the common `lineRepresentation()` and `getSearchKey()` methods. |
| `Database` | Provides common file loading, lookup, insertion, deletion, and saving operations. |
| `EmployeeUser` | Represents an employee record. |
| `Product` | Represents a product and its stock quantity and price. |
| `CustomerProduct` | Represents a customer's purchase of a product on a date, including payment status. |

### Database implementations

- `EmployeeUserDatabase` manages employee records.
- `ProductDatabase` manages inventory records.
- `CustomerProductDatabase` manages purchasing operations.

Each specialized database converts a stored text line into the corresponding record type.

### Business roles

`AdminRole` wraps employee database operations. `EmployeeRole` coordinates product and customer-purchase operations, including stock changes, returns, and payment updates.

## Data files

The project uses three text files:

| File | Contents |
|---|---|
| `Employees.txt` | Employee records. |
| `Products.txt` | Product inventory records. |
| `CustomersProducts.txt` | Customer purchase operations and payment status. |

The `Product` line representation contains:

```text
productID,productName,manufacturerName,supplierName,quantity,price
```

The `CustomerProduct` line representation contains:

```text
customerSSN,productID,dd-MM-yyyy,paid
```

The employee record format is defined by `EmployeeUser.lineRepresentation()`.

Back up these files before running operations that modify the sample data.

## Requirements

- JDK compatible with the project's NetBeans settings.
- Apache NetBeans recommended.
- Apache Ant for command-line builds.

## Setup

1. Clone or download the repository.
2. Open the `Lab4` directory as an existing NetBeans Java project.
3. Select an installed JDK compatible with the project properties.
4. Ensure the three text data files are in the working directory used by the application.
5. Clean and build the project.

## Run and test

The archive includes `Test.java` and `InventorySystemExtendedTest.java`, which exercise the role and database operations.

In NetBeans:

1. Open the project.
2. Locate the desired test/demo class.
3. Run that class.
4. Review console output and the updated text data files.

If running from the command line, build with:

```bash
ant clean
ant jar
```

The project uses an Ant/NetBeans structure; the configured main class and output artifact should be checked in `nbproject/project.properties` and `manifest.mf`.

## Business rules

### Product purchase

1. The product ID must exist.
2. The product must have available stock.
3. Stock quantity is reduced by one.
4. A customer purchase record is created.

### Product return

A return is accepted only if:

- The matching purchase operation exists.
- The product exists.
- The return date is not before the purchase date.
- The return date is no later than 14 days after the purchase date.

When accepted, the product quantity is increased and the purchase record is removed. The method returns the product price on success and `-1` for the failure conditions represented in the implementation.

### Payment

The payment operation searches for a purchase matching the customer SSN and purchase date. If it is found and is not already paid, the record is marked as paid.

## Current limitations

- Data is stored in flat text files rather than a database server.
- There is no transaction or rollback mechanism if a multi-step operation fails midway.
- The project is primarily a role/database logic exercise and does not include a full graphical interface in the supplied source.
- The sample tests print results to the console rather than using a dedicated automated test framework.
- Text-file formats rely on delimiter-separated fields and should validate or escape delimiter characters in user-entered values.

## Future improvements

- Add a Swing or JavaFX user interface.
- Add automated unit tests.
- Add stronger input validation and exception handling.
- Use a database such as SQLite or PostgreSQL.
- Add transaction history and return status instead of deleting returned purchase records.
- Add employee authentication and role authorization.
- Add reports for stock levels, sales, and unpaid purchases.

## License

No license file is included. Add a license before distributing the project.

## Author

Developed as a Java inventory-management project. Add contributor names and links here.
