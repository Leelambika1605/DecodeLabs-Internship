# Project 2 — Caesar Cipher 🔐

## 📌 Project Overview

The Caesar Cipher is a basic encryption and decryption technique where each letter in a message is shifted by a fixed number of positions in the alphabet.

This Java program allows the user to enter a message and a shift value. It then encrypts the message and decrypts it back to the original text.

## ✨ Features

* Accepts a message from the user
* Accepts a shift value
* Encrypts the message using the Caesar Cipher
* Decrypts the encrypted message
* Supports uppercase and lowercase letters
* Preserves spaces and other non-letter characters
* Displays encrypted and decrypted text

## 🛠️ Technologies Used

* Java
* Scanner
* String handling
* Character manipulation
* Loops
* Conditional statements

## 🔄 How Caesar Cipher Works

Each letter is shifted by a fixed number of positions.

For example, with a shift value of `3`:

```text
A → D
B → E
C → F
D → G
```

For encryption:

```text
Original + Shift = Encrypted Text
```

For decryption:

```text
Encrypted Text - Shift = Original Text
```

## ▶️ How to Run

### Compile

From the repository folder:

```bash
javac "Project 2/CaesarCipher.java"
```

### Run

```bash
java -cp "Project 2" CaesarCipher
```

## 💻 Example

```text
Enter the message: Hello World
Enter shift value: 3

Encrypted text: Khoor Zruog
Decrypted text: Hello World
```

## 📂 Project Structure

```text
Project 2/
├── CaesarCipher.java
├── CaesarCipher.class
└── README.md
```

## 🎯 Learning Outcomes

This project demonstrates:

* Basic cryptography concepts
* Encryption and decryption
* Java string handling
* Character manipulation
* Loops and conditional statements
* User input using Scanner
* Modular arithmetic

## ⚠️ Security Note

The Caesar Cipher is an educational encryption technique and is **not secure for protecting sensitive or confidential information**. It is mainly useful for understanding the basic concepts of encryption and substitution ciphers.

## 👩‍💻 Author

**Leelambika R**
