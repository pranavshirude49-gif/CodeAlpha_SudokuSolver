# CodeAlpha_LoginRegistrationSystem

Login and Registration System built in C++ for the CodeAlpha C++ Programming Internship (Task 2).

## Features (per task requirements)
- Registration function: takes username and password as input
- Validates inputs (no empty/spaced usernames, minimum password length, password confirmation)
- Checks for duplicate usernames before allowing registration
- Stores credentials in a file (`users.txt`), password is hashed (not plain text)
- Login function reads the file and verifies username + password
- Clear success/error messages for every scenario

## How to run in VS Code
1. Open this folder in VS Code (`code .`)
2. Make sure the C/C++ extension (Microsoft) is installed
3. Open a terminal (Ctrl+`) and run:
   ```
   g++ -std=c++17 -Wall -o login_system.exe main.cpp
   .\login_system.exe
   ```
   On Mac/Linux: `g++ -std=c++17 -Wall -o login_system main.cpp && ./login_system`
4. Use the menu:
   - Option 1: Register a new user
   - Option 2: Login with an existing user
   - Option 3: Exit

A file called `users.txt` will be created automatically in the same folder to store
registered users (as `username:hashedpassword`).

## Next steps for submission
1. Create a GitHub repo named `CodeAlpha_LoginRegistrationSystem` and push this code.
2. Record a short video walking through the code and a demo run (register + login).
3. Post on LinkedIn tagging @CodeAlpha with the GitHub link.
4. Submit via the CodeAlpha submission form.
