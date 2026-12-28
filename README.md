# RESTAURANT-MANAGEMENT-SYSTEM
A desktop application in Java (Swing and AWT) for browsing menus, choosing a branch, ordering food and going through a payment screen. The payment screen is a demo and does not move money.

## How to run
Needs Java 17 or newer, on Windows. In this folder:

```
javac *.java
java Start
```

Register an account first, then log in.

## Notes
- Accounts are saved in `data/data.txt` on your own computer. That folder is created when you register and is not uploaded to GitHub.
- Passwords are saved as salted PBKDF2 hashes (`PasswordUtil.java`), never as plain text.
- The pictures in `image/` are simple placeholders. Replace them with real photos of the same file name and size.
