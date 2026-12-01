# Catallizo Bank: Console Banking System in C++

A command-line banking app written in C++. Customers register and log in with a phone number and password, then manage their balance.

## Features

- **Register** with a phone number, password and preferred name
- **Log in.** Passwords are hashed before they are stored.
- **Deposit** and **withdraw**, with an insufficient-balance check
- **Check balance**
- Each account is saved as a binary file in `credentials/`

## Build and run

```bash
g++ -std=c++17 init.cpp -o bank
./bank
```

## What I'd improve

`std::hash` is not a password hash: it's fast and easy to reverse with brute force. A real system would use a slow, salted hash such as bcrypt or Argon2, and a database instead of one file per account.

## Tech

C++17 · `<filesystem>` · binary file I/O

## Author

Nahom Temesgen Nadew · [GitHub](https://github.com/chapi1420) · [LinkedIn](https://www.linkedin.com/in/nahom-temesgen-nadew-8b504534b)
