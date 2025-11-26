
# 🌟 PARTE 1 - GUÍA COMPLETA PARA COLABORACIÓN EN GITHUB
**Objetivo:** Mostrar la colaboración a un repositorio público en Github mediante un ejercicio básico de python.

---

## 🔧 Requerimientos

- Tener **Git instalado**
- Tener **Python instalado**
- Tener una **cuenta de GitHub**
- Usar **Git Bash / Terminal**
- Proyecto llamado: **python-collab-demo**

---

## 1. 🛠️ Configurar Git

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu_correo@example.com"
git config --global --list
```

---

## 2. 📁 Crear carpeta e iniciar Git

```bash
cd ~/Documents
mkdir python-collab-demo
cd python-collab-demo
git init
git status
```

---

## 3. 🐍 Crear `main.py`

```bash
touch main.py
```

Código completo:

```python
import random

# ANSI color codes
COLOR_RESET = "\033[0m"
COLOR_GREEN = "\033[32m"
COLOR_RED = "\033[31m"
COLOR_YELLOW = "\033[33m"
COLOR_CYAN = "\033[36m"

def greet():
    """Ask for user's name and greet them."""
    name = input("What's your name? ")
    print(f"{COLOR_CYAN}Hello, {name}! Welcome to the GitHub collaboration demo.{COLOR_RESET}")

def guess_the_number():
    """Simple number guessing game with 3 attempts."""
    print(f"{COLOR_YELLOW}I'm thinking of a number from 1 to 10. You have 3 tries.{COLOR_RESET}")
    secret_number = random.randint(1, 10)
    attempts = 3

    while attempts > 0:
        try:
            attempt = int(input("Enter a number: "))
        except ValueError:
            print(f"{COLOR_RED}Please enter a valid number.{COLOR_RESET}")
            continue

        if attempt == secret_number:
            print(f"{COLOR_GREEN}Correct! You guessed the number.{COLOR_RESET}")
            return
        elif attempt < secret_number:
            print("The secret number is higher.")
        else:
            print("The secret number is lower.")

        attempts -= 1
        print(f"You have {attempts} attempts left.\n")

    print(f"{COLOR_RED}Out of attempts! The number was {secret_number}.{COLOR_RESET}")

def show_menu():
    """Display main menu."""
    while True:
        print("\n=== MAIN MENU ===")
        print("1. Greet")
        print("2. Guess the number")
        print("3. Exit")

        choice = input("Choose an option (1-3): ")

        if choice == "1":
            greet()
        elif choice == "2":
            guess_the_number()
        elif choice == "3":
            print("Goodbye!")
            break
        else:
            print(f"{COLOR_RED}Invalid option. Try again.{COLOR_RESET}")

if __name__ == "__main__":
    show_menu()
```

Ejecutar:

```bash
python main.py
```

---

## 4. 💾 Primer commit

```bash
git add main.py
git commit -m "Add basic Python menu and number guessing game"
```

---

## 5. 🌐 Subir a GitHub

```bash
git remote add origin https://github.com/{TuUsuario}/python-collab-demo.git
git push -u origin master
```

---

## 6. 🌿 Crear rama para colaboración

```bash
git checkout -b feature-info-program
```

Agregar nueva función:

```python
def show_program_info():
    """Show information about the program."""
    print(f"{COLOR_GREEN}=== Program Information ==={COLOR_RESET}")
    print("Project: GitHub Collaboration Demo")
    print("Description: A basic project for practicing branches and pull requests.")
    print("Author: Your Name")
```

Modificar menú:

```python
print("3. Program Info")
print("4. Exit")
```

Agregar opción:

```python
elif choice == "3":
    show_program_info()
elif choice == "4":
    print("Goodbye!")
    break
```

Commit & push:

```bash
git add main.py
git commit -m "Add program info option and menu entry"
git push -u origin feature-info-program
```

Crear Pull Request.

---

## 7. 📥 Actualizar master

```bash
git checkout master
git pull
```

---

## 8. 📘 Crear README llamativo

```bash
touch README.md
```

```markdown
# 🌟 Python Collaboration Demo Project

Welcome to the **Python GitHub Collaboration Demo!**
This repository is designed for beginners who want to learn:

- ✔️ How to work with Git & GitHub
- ✔️ How to create branches
- ✔️ How to practice pull requests
- ✔️ How to contribute simple Python features

---

## 🐍 Project Features

- Basic menu system
- Simple number guessing game
- Greeting function
- Program info display
- Colorful console output

---

## 🤝 How to Contribute

1. Fork the repository
2. Create a new branch
3. Add your feature
4. Commit your changes
5. Create a Pull Request

---

## 💡 Contribution Ideas (20 ideas)

1. Add difficulty levels
2. Add user statistics
3. Improve menu validation
4. Add rock-paper-scissors game
5. Add username customization
6. Add more console colors
7. Add attempt tracking
8. Show game history
9. Add clear screen function
10. Add config menu
11. Move colors to file
12. Add utils
13. Improve error handling
14. Add contributor section
15. Add decorative separators
16. Make program bilingual
17. Add lucky number feature
18. Add manual tests
19. Expand README
20. Add demo mode

---

## 🚀 Run the Program

```bash
python main.py

Commit & push:

```bash
git add README.md
git commit -m "Add colorful README with contribution ideas"
git push
```



## 9. 🤖 Añadir ejercicios automáticos

```python
EXERCISES = [
    "Add difficulty levels to the guessing game.",
    "Track how many games the user has played.",
    "Improve input validation in the main menu.",
    "Add a rock-paper-scissors mini-game.",
    "Allow the user to change their username.",
    "Add more console colors for different message types.",
    "Track how many attempts the user needed to guess correctly.",
    "Show a short history of the last game results.",
    "Add a clear_screen() helper function and use it.",
    "Create a configuration menu for game options.",
    "Move color constants to a separate file.",
    "Create a utils.py file with helper functions.",
    "Improve error messages to be more user-friendly.",
    "Add an 'About contributors' screen.",
    "Add decorative separators between sections.",
    "Make the program bilingual.",
    "Add a 'lucky number of the day' feature.",
    "Add manual testing instructions.",
    "Expand the README.",
    "Add an automatic demo mode."
]

def show_random_exercise():
    """Show a random exercise idea from the list."""
    print(f"{COLOR_GREEN}=== Random Exercise Idea ==={COLOR_RESET}")
    print(f"{COLOR_CYAN}{random.choice(EXERCISES)}{COLOR_RESET}")
```

---

## 🔚 Fin de la Parte 1