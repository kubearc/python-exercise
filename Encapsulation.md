### Task 1: Student Information

Create a class `Student` with:

* A public variable `name`
* A protected variable `_course`
* A private variable `__marks`

Create a method `display()` to print all three values.

---

### Task 2: Bank Account

Create a class `BankAccount` with:

* Public variable `account_holder`
* Protected variable `_account_type`
* Private variable `__balance`

Create methods:

* `deposit(amount)` → Add money to balance
* `withdraw(amount)` → Withdraw money if sufficient balance
* `show_balance()` → Display the balance

**Example:**

```python
account = BankAccount("Anu", "Savings", 5000)
account.deposit(2000)
account.withdraw(1000)
account.show_balance()
```

Expected output:

```text
Balance: 6000
```

---

### Task 3: Employee Salary

Create a class `Employee` with:

* Public variable `name`
* Protected variable `_department`
* Private variable `__salary`

Create a method `display()` that displays all employee information.

Create another method `increase_salary(amount)` to increase the private salary.

---

### Task 4: Mobile Phone

Create a class `Mobile` with:

* Public variable `brand`
* Protected variable `_model`
* Private variable `__price`

Create methods:

* `display()` → Display mobile details
* `change_price(new_price)` → Change the private price
* `get_price()` → Return the current price

---

### Task 5: Login System 

Create a class `User` with:

* Public variable `username`
* Private variable `__password`

Create methods:

* `set_password(new_password)`
* `check_password(password)`

The password should not be directly accessed outside the class.

**Example:**

```python
user = User("Anu", "abc123")

print(user.check_password("abc123"))
print(user.check_password("wrong"))
```

Expected output:

```text
True
False
```
