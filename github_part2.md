
# 🌟 PARTE 2 - FLUJO DE TRABAJO PARA ALUMNOS (SIN CONFLICTOS)

---

## 1. 👩‍🏫 Rama base para alumnos

```bash
git checkout master
git pull
git checkout -b exercise-template
mkdir students
touch students/INSTRUCTIONS.md
```

Contenido:

```markdown
# 🧑‍🎓 Student Exercise Instructions
Each student must:
1. Create their own file inside `/students`
2. Implement their own function
3. Never modify main.py
4. Never modify other student files
```

Commit:

```bash
git add students
git commit -m "Add student exercise template structure"
git push -u origin exercise-template
```

---

## 2. 👨‍🎓 Instrucciones para alumnos

### 2.1. 📌 Hacer Fork del repositorio

Desde Github → Fork

### 2.2. 📌 Clonar fork

```bash
git clone https://github.com/{ALUMNO}/python-collab-demo.git
cd python-collab-demo
```

---

### 2.3. 📌 Crear rama personal

```bash
git checkout exercise-template
git checkout -b student-nombre-ejercicio1
```

---

### 2.4. 📌 Crear archivo único

```bash
touch students/nombre_ejercicio.py
```

Ejemplo:

```python
def student_feature():
    """
    Ask for a number and print if it's positive, negative, or zero.
    """
    try:
        value = float(input("Enter a number: "))
    except ValueError:
        print("Invalid input.")
        return

    if value > 0:
        print("Positive.")
    elif value < 0:
        print("Negative.")
    else:
        print("Zero.")
```

---

### 2.5. 📌 Commit & push

```bash
git add students/nombre_ejercicio.py
git commit -m "Add student feature for Nombre"
git push -u origin student-nombre-ejercicio1
```

---

### 2.6. 📌 Crear Pull Request

- Base: `exercise-template`
- Compare: `student-nombre-ejercicio1`

---

## 🔚 Fin de la Parte 2
