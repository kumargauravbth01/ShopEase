
# 🛒 ShopEase – Java GUI Cart Management System

ShopEase is a Java Swing–based desktop application that provides a complete cart management solution with login, product listing, cart operations, checkout, and MySQL database integration.  
This project demonstrates **OOP**, **Multithreading**, **JDBC**, **Collections**, and **Exception Handling** in a practical e-commerce mini-project.

---

## 🚀 Features

### 🔐 Login & Registration System  
- Secure username/password-based login  
- Register new users directly from the GUI  

### 🛍 Product Management  
- Display product list dynamically from MySQL  
- Real-time stock checking  
- Clean GUI for product selection  

### 🛒 Cart Operations  
- Add to cart  
- Remove/update cart items  
- View cart summary with total cost  

### 💳 Checkout & Orders  
- Save orders into MySQL  
- Reduce product stock after checkout  
- Auto-generated order records  

### 🔄 Background Autosave (Multithreading)  
- Background thread saving cart snapshot periodically  
- Thread-safe operations using synchronization  

### 🧩 OOP Concepts Used  
- Inheritance  
- Polymorphism  
- Interfaces  
- Encapsulation  
- Custom Exception Handling  

### 🗄 JDBC + MySQL  
- DAO pattern (ProductDAO, UserDAO, OrderDAO)  
- Full CRUD operations  
- Safe database transactions  

---

## 📁 Project Structure

```
ShopEase/
  └── src/
      └── shopease/
          • Main.java
          • LoginGUI.java
          • ShopEaseGUI.java
          • Product.java
          • User.java
          • CartItem.java
          • Cart.java
          • CartAutoSaver.java
          • DBConnection.java
          • DAO.java
          • AbstractDAO.java
          • ProductDAO.java
          • OrderDAO.java
          • UserDAO.java
          • AppException.java
          • Utils.java

  └── lib/
      • mysql-connector-j-8.0.xx.jar
```

---

## 🗄 Database Setup (MySQL)

```sql
CREATE DATABASE shopease_db;
USE shopease_db;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100),
  email VARCHAR(150),
  password VARCHAR(255)
);

CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(150),
  price DECIMAL(10,2),
  stock INT
);

CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  total DECIMAL(10,2),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE order_items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  order_id INT,
  product_id INT,
  qty INT,
  price DECIMAL(10,2),
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);

INSERT INTO users(username,email,password)
VALUES ('guest','guest@example.com','guest');

INSERT INTO products (name, price, stock) VALUES
('USB-C Charger', 599, 50),
('Wireless Mouse', 749.5, 40),
('Mechanical Keyboard', 2999, 10),
('Laptop Stand', 1299, 25);
```

---

## ⚙️ How to Run (Eclipse)

1. Open Eclipse → Create New Java Project → Name it **ShopEase**  
2. Create package:  
   ```
   shopease
   ```  
3. Add all `.java` files to the package  
4. Place MySQL connector JAR into `lib/`  
5. Right-click project → Build Path → Add External JAR → select MySQL JAR  
6. Update DB credentials in `DBConnection.java`  
7. Run `Main.java` → Login window appears  

---

## 🧪 Technologies Used

| Technology | Purpose |
|-----------|---------|
| Java Swing | GUI |
| Java Threads | Autosave background process |
| JDBC | DB Connectivity |
| MySQL | Database |
| OOP | Project Architecture |
| DAO Pattern | Data Access Layer |
| Collections & Generics | Cart & DAO structures |

---

## ❤️ Contributors
- **You** – Developer  
- *Chatu (AI buddy 😎)*  

---

## 📜 License
This project is for **educational use** only and may be freely used or modified.
