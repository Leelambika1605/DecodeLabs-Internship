# Password Strength Checker 🔐

A simple Java program that checks the strength of a password based on its length and the use of uppercase letters, lowercase letters, numbers, and special characters.

## 📌 Project Overview

The Password Strength Checker evaluates a password and classifies it as:

* **Weak**
* **Medium**
* **Strong**

It also provides suggestions to improve the password if any required criteria are missing.

## ✨ Features

* Checks whether the password has at least 8 characters
* Checks for uppercase letters
* Checks for lowercase letters
* Checks for numbers
* Checks for special characters
* Calculates a password strength score
* Displays password strength
* Provides suggestions for improving weak passwords

## 🛠️ Technologies Used

* **Java**
* **Java Scanner**
* **Java Character Class**

## 📊 Password Strength Criteria

The program checks five conditions:

| Criteria              | Score |
| --------------------- | ----: |
| At least 8 characters |     1 |
| Uppercase letter      |     1 |
| Lowercase letter      |     1 |
| Number                |     1 |
| Special character     |     1 |

### Strength Classification

* **0–2 points:** Weak
* **3–4 points:** Medium
* **5 points:** Strong

## 📂 Project Structure

```text
DecodeLabs-Internship/
│
├── PasswordStrength.java
├── PasswordStrength.class
└── README.md
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Leelambika1605/DecodeLabs-Internship.git
```

### 2. Open the project folder

```bash
cd DecodeLabs-Internship
```

### 3. Compile the Java program

```bash
javac PasswordStrength.java
```

### 4. Run the program

```bash
java PasswordStrength
```

## 💻 Example

```text
Enter your password: Hello123

Password Strength: Medium
- Add at least one special character.
```

For a stronger password:

```text
Enter your password: Hello@123

Password Strength: Strong
```

## 🎯 Learning Outcomes

This project demonstrates:

* Java string handling
* Conditional statements
* Loops
* Character checking
* Boolean variables
* User input using Scanner
* Basic cybersecurity concepts
* Password security fundamentals

## 🔐 Security Note

This project is created for educational purposes. It provides a basic password-strength check and should not be considered a complete password-security solution.

## 👩‍💻 Author

**Leelambika R**

GitHub: [Leelambika1605](https://github.com/Leelambika1605)
