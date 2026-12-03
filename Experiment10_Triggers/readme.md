# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

---

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view. Triggers can be used for enforcing business rules, auditing changes, or automatic updates.

### Types of Triggers:
- **Before Trigger**: Executes before the operation (INSERT, UPDATE, DELETE).
- **After Trigger**: Executes after the operation.
- **Row-level Trigger**: Executes for each affected row.
- **Statement-level Trigger**: Executes once for the triggering statement.

**Basic Syntax:**
```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE ON table_name
[FOR EACH ROW]
BEGIN
   -- trigger logic
END;
```

## 1. Write a trigger to log every insertion into a table.

## PROGRAM
```
CREATE OR REPLACE TRIGGER trg_after_employee_insert
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log (emp_id, name, position, salary)
    VALUES (:NEW.emp_id, :NEW.name, :NEW.position, :NEW.salary);
END;
/
SELECT table_name FROM user_tables WHERE table_name IN ('EMPLOYEES', 'EMPLOYEE_LOG');
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    name VARCHAR2(100),
    position VARCHAR2(100),
    salary NUMBER(10, 2)
);
CREATE OR REPLACE TRIGGER trg_after_employee_insert
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log (emp_id, name, position, salary)
    VALUES (:NEW.emp_id, :NEW.name, :NEW.position, :NEW.salary);
END;
/
INSERT INTO employees (emp_id, name, position, salary)
VALUES (1, 'Alice', 'Engineer', 75000);
SELECT * FROM employee_log;
```

**Expected Output:**

![image](https://github.com/user-attachments/assets/cf784a26-031d-4297-acdd-c00325826c7f)

---

## 2. Write a trigger to prevent deletion of records from a sensitive table.

## PROGRAM
```
CREATE OR REPLACE TRIGGER prevent_sensitive_data_deletion
BEFORE DELETE ON sensitive_data
FOR EACH ROW
BEGIN
    RAISE_APPLICATION_ERROR(-20001, 'Deletion not allowed on this table.');
END;
```
**Expected Output:**

![image](https://github.com/user-attachments/assets/2cad86cd-de05-4289-a04c-76815ed818c0)

---

## 3. Write a trigger to automatically update a `last_modified` timestamp.

## PROGRAM
```

CREATE TABLE products (
    product_id NUMBER PRIMARY KEY,
    product_name VARCHAR2(255),
    -- other columns...
    last_modified TIMESTAMP
);
CREATE OR REPLACE TRIGGER update_products_timestamp
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    :NEW.last_modified := SYSTIMESTAMP;
END;
/
````
UPDATE products SET product_name = 'New Product Name' WHERE product_id = 123;
SELECT product_id, product_name, last_modified FROM products WHERE product_id = 123;

**Expected Output:**

![image](https://github.com/user-attachments/assets/df495c47-c3ac-4e38-9b70-59e164ca3282)

---

## 4. Write a trigger to keep track of the number of updates made to a table.

## PROGRAM
```
CREATE TABLE customer_orders (
    order_id NUMBER PRIMARY KEY,
    customer_id NUMBER,
    order_date DATE,
    order_total NUMBER,
    -- Add other relevant columns as needed
    order_status VARCHAR2(20) -- Added a sample column
);
CREATE TABLE audit_log (
    table_name VARCHAR2(255),
    update_count NUMBER
);

INSERT INTO audit_log (table_name, update_count) VALUES ('customer_orders', 0);
CREATE OR REPLACE TRIGGER customer_orders_update_audit
AFTER UPDATE ON customer_orders
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1
    WHERE table_name = 'customer_orders';
END;
/
UPDATE customer_orders SET order_status = 'Shipped' WHERE order_id = 1;
SELECT update_count FROM audit_log WHERE table_name = 'customer_orders';
```

**Expected Output:**

![image](https://github.com/user-attachments/assets/ecc87ff2-45bf-4704-a810-cb7cc1237562)

---

## 5. Write a trigger that checks a condition before allowing insertion into a table.

## PROGRAM
```

CREATE OR REPLACE TRIGGER trg_employees_salary_check
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF :NEW.SALARY <= 3000 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Salary must be greater than 3000.');
    END IF;
END;
/


INSERT INTO employees (EMP_ID, EMP_NAME, DESIGNATION, SALARY, DEPT_NO)
VALUES (101, 'John Doe', 'Manager', 5000, 10);

INSERT INTO employees (EMP_ID, EMP_NAME, DESIGNATION, SALARY, DEPT_NO)
VALUES (102, 'Jane Smith', 'Analyst', 6000, 20);

```

**Expected Output:**

<img width="555" height="144" alt="image" src="https://github.com/user-attachments/assets/3282af6f-dd17-44c8-b416-28a2c0901d70" />


## RESULT
Thus, the PL/SQL trigger programs were written and executed successfully.

