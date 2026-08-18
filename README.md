# Warehouse Inventory Management System

A simple console-based Warehouse Inventory Management System built using Java, JDBC, and MySQL.

## Features

- Add new products
- View all products
- Search products by name or category
- Update product quantity
- Delete products
- View low-stock products
- MySQL database storage
- JDBC CRUD operations

## Technologies

- Java
- JDBC
- MySQL
- VS Code / IntelliJ IDEA / Eclipse

## Project Structure

```text
WarehouseInventoryManagement/
├── src/
│   ├── Main.java
│   ├── DBConnection.java
│   ├── Product.java
│   └── ProductDAO.java
├── database/
│   └── warehouse.sql
├── README.md
└── .gitignore
```

## Requirements

Install:

1. Java JDK 17 or later
2. MySQL Server
3. MySQL Connector/J

## Database Setup

1. Open MySQL Workbench.
2. Open `database/warehouse.sql`.
3. Run the complete SQL script.
4. The database `warehouse_inventory` and `products` table will be created.

## Configure MySQL Password

Open:

`src/DBConnection.java`

Change:

```java
private static final String USER = "root";
private static final String PASSWORD = "root";
```

Set `PASSWORD` to your actual MySQL password.

## Add MySQL Connector/J

Download MySQL Connector/J and add the JAR file to your Java project classpath.

For VS Code, you can place the JAR inside a `lib` folder and configure the Java project accordingly.

Example:

```text
WarehouseInventoryManagement/
├── lib/
│   └── mysql-connector-j-x.x.x.jar
├── src/
└── database/
```

## Compile and Run

From the project folder:

```bash
javac -cp "lib/mysql-connector-j-x.x.x.jar" -d out src/*.java
```

Run:

```bash
java -cp "out;lib/mysql-connector-j-x.x.x.jar" Main
```

On Linux/macOS, use `:` instead of `;`:

```bash
java -cp "out:lib/mysql-connector-j-x.x.x.jar" Main
```

## GitHub Upload

Initialize Git:

```bash
git init
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial commit - Warehouse Inventory Management System"
```

Add your GitHub repository:

```bash
git remote add origin YOUR_GITHUB_REPOSITORY_URL
```

Push:

```bash
git branch -M main
git push -u origin main
```

## Author

Balamurugan S

Department of Artificial Intelligence and Data Science
