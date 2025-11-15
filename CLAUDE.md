# CLAUDE.md - AI Assistant Guide for Algoritmos_UChile Repository

## Repository Overview

This repository contains coursework for **CC3001: Algoritmos y Estructuras de Datos** (Algorithms and Data Structures) at Universidad de Chile. The course is taught by professors Patricio Poblete, Valentina Aravena, and Nelson Baloian.

**Owner:** Carlospcorreai
**Primary Language:** Python
**Environment:** Google Colab / Jupyter Notebooks
**Course Period:** Primavera 2025 (Spring 2025)

## Repository Purpose

This is a **student coursework repository** containing:
- Course assignments (Tareas)
- Tutorial materials (Auxiliares)
- Practice exercises (Ejercicios)
- Algorithm implementations and proofs

All work is designed to be completed in Jupyter notebooks and submitted via Google Colab sharing links.

## Codebase Structure

```
Algoritmos_UChile/
├── .git/                           # Git version control
├── .gitattributes                  # Git LF normalization config
├── CC3001_2025_2_Tarea_1.ipynb    # Assignment 1: WORDLE game
├── Auxiliar_0_Rellenable.ipynb    # Tutorial 0: Python/NumPy/Colab basics
└── Ejercicios/                     # Practice exercises folder
    ├── 01_Ejercicios.ipynb         # Exercise set 1 (comprehensive)
    └── 01_Ejercicio_1.2.ipynb      # Exercise 1.2 (Lomuto partition)
```

### File Naming Conventions

- **Tareas (Assignments):** `CC3001_YYYY_S_Tarea_N.ipynb` where YYYY=year, S=semester, N=number
- **Auxiliares (Tutorials):** `Auxiliar_N_[Description].ipynb`
- **Ejercicios (Exercises):** `NN_[Description].ipynb` in the Ejercicios/ folder

## Content Themes and Topics

### Current Coverage

1. **Python Fundamentals**
   - Google Colab environment
   - NumPy arrays vs Python lists
   - Iterative vs optimal implementations

2. **Algorithm Design Techniques**
   - Invariants and loop correctness
   - Iterative algorithms
   - Recursive algorithms
   - Algorithm optimization

3. **Specific Algorithms**
   - Searching (min/max finding, matrix search)
   - Partitioning (Hoare, Lomuto)
   - String processing (palindromes, CamelCase)
   - Permutations and combinations
   - Binary number generation
   - Horner's rule for polynomial evaluation

4. **Data Structures**
   - Arrays (NumPy)
   - Matrices
   - Strings

5. **Projects**
   - WORDLE game implementation (Tarea 1)

## Development Workflows

### Working with Notebooks

1. **Primary Environment:** Google Colab
   - All notebooks have "Open in Colab" badges
   - Notebooks are designed to run in cloud environment
   - May download external data files via `wget`

2. **Local Development:**
   - Notebooks can be edited locally but may have dependencies on Colab features
   - Requires Jupyter notebook or JupyterLab
   - NumPy is a core dependency

3. **File Format:**
   - All code files are `.ipynb` (Jupyter notebooks)
   - Mix of Markdown cells (instructions) and code cells (implementation)
   - Output is saved in notebooks

### Typical Assignment Structure

Each assignment notebook follows this pattern:

```
1. Problem statement (Markdown)
2. Background/theory (Markdown, may include LaTeX)
3. Code templates (Code cells with TODOs)
4. Test cases (Code cells)
5. Submission instructions (Markdown)
```

### Student Workflow

1. Open notebook in Google Colab
2. Save copy to personal Google Drive
3. Complete code in designated cells
4. Run test cases to verify correctness
5. Share link with instructors (read-only)
6. Download `.ipynb` file for submission

## Key Conventions for AI Assistants

### When Helping with This Repository

#### DO:

1. **Respect the pedagogical structure**
   - Understand this is for learning algorithms
   - Explain the reasoning behind solutions
   - Reference invariants and correctness proofs
   - Discuss time/space complexity

2. **Follow the notebook structure**
   - Only modify code cells marked for student work
   - Preserve test cases and verification code
   - Keep markdown explanations intact
   - Maintain cell execution order

3. **Use appropriate Python style**
   - Follow the existing coding style in the notebook
   - Use descriptive variable names (prefer Spanish when matching context)
   - Add comments explaining algorithm steps
   - Use NumPy arrays instead of Python lists when appropriate

4. **Provide educational value**
   - Explain invariants for iterative algorithms
   - Show base cases and recursive cases clearly
   - Discuss algorithm efficiency
   - Compare alternative approaches when relevant

5. **Test thoroughly**
   - Run all provided test cases
   - Add edge case tests when appropriate
   - Verify output format matches expected results

#### DON'T:

1. **Don't just give answers**
   - Avoid providing complete solutions without explanation
   - Don't skip the learning process
   - Don't use overly advanced techniques not covered in course

2. **Don't modify infrastructure**
   - Don't change test cases or verification functions
   - Don't alter problem statements
   - Don't remove instructor-provided code

3. **Don't ignore constraints**
   - Don't use prohibited libraries or techniques
   - Don't bypass algorithmic requirements (e.g., must be iterative/recursive)
   - Don't ignore complexity requirements

4. **Don't break Colab compatibility**
   - Avoid local-only dependencies
   - Don't assume file system paths beyond what notebooks use
   - Keep external data fetching as-is (wget commands)

### Code Quality Standards

#### Python Style

```python
# Good: Clear variable names, comments explaining algorithm
def particionLomuto(a, p):
    """Particiona el arreglo a usando el algoritmo de Lomuto"""
    n = len(a)
    i, j = 0, 0  # i: elementos menores que p, j: elementos procesados

    while j < n:
        if a[j] < p:
            a[i], a[j] = a[j], a[i]  # intercambio
            i += 1
        j += 1

    return (p, i, a)
```

#### NumPy Usage

```python
# Prefer NumPy operations over loops when appropriate
import numpy as np

# Good: Vectorized operation
arreglo = arreglo * 3

# Less optimal but acceptable for learning: Explicit loop
for i in range(len(arreglo)):
    arreglo[i] = arreglo[i] * 3
```

#### Invariant Documentation

Always document loop invariants:

```python
def busqueda(x, A):
    """Busca x en matriz A con filas y columnas ordenadas"""
    # Invariante: x puede estar en filas [0..i] y columnas [j..n-1]
    while condicion:
        # ... algorithm
        pass
```

### Language Considerations

- **Comments and documentation:** May be in Spanish (matching course language)
- **Variable names:** Follow the convention in the notebook (often Spanish)
- **Print statements:** Should match expected output language
- **Function names:** Use the names provided in the assignment

### Common Patterns in This Repository

#### 1. Invariant-Based Algorithms

The course emphasizes proving correctness through invariants:

```python
# Template pattern:
def algoritmo(datos):
    # Inicialización para establecer invariante
    inicializar_variables()

    # Invariante: [descripción de qué es verdad al inicio de cada iteración]
    while condicion:
        # Cuerpo que mantiene el invariante
        actualizar_variables()

    # Al terminar, el invariante + condición de término = resultado correcto
    return resultado
```

#### 2. Partition Algorithms

Multiple partition algorithms are taught (Hoare, Lomuto):

```python
def particion(a, p):
    # Retorna: (punto_corte, numero_elementos_menores, lista_particionada)
    return (p, m, a)
```

#### 3. Recursive Algorithms

Clear base case and recursive case:

```python
def recursiva(parametros):
    if caso_base:
        return resultado_directo
    else:
        # Llamadas recursivas sobre problemas más pequeños
        return combinar_resultados(recursiva(subproblema))
```

## Testing and Verification

### Test Case Patterns

Assignments include verification functions:

```python
# Pattern 1: Assert-based tests
assert funcion(entrada) == salida_esperada
assert not funcion(entrada_falsa)

# Pattern 2: Verification functions
def verifica_particion(t):
    (p, m, a) = t
    print("Partición OK" if condiciones else "Error")

# Pattern 3: Example runs
print(funcion([25, 42, 93, 17, 54, 28]))  # Should print specific result
```

### When Implementing Solutions

1. Run all provided test cases
2. Check edge cases (empty input, single element, etc.)
3. Verify output format matches expectations
4. Test with various input sizes
5. Confirm algorithm complexity matches requirements

## Git Practices

### Current Patterns

Based on commit history:
- Commits often made directly from Google Colab ("Created using Colab")
- Simple commit messages
- Direct commits to main branch
- Occasional merges when working from multiple locations

### Recommended for AI Assistants

When making changes:

1. **Branch naming:** Use the provided branch format `claude/claude-md-*`
2. **Commit messages:** Be descriptive about which exercise/assignment was modified
   - Good: "Complete Ejercicio 1.2: Implement Lomuto partition algorithm"
   - Good: "Fix WORDLE clasifica function to handle duplicate letters"
   - Poor: "Update code"

3. **Commit scope:** One exercise or logical unit per commit
4. **Push workflow:** Follow the instructions about pushing to claude/* branches

## External Dependencies

### Required Libraries

```python
import numpy as np          # Array operations, matrices
import colorama            # Terminal color output (WORDLE)
from colorama import Fore, Back, Style
from random import randint # Random number generation
```

### External Data Files

Some assignments download data:
```python
!wget https://dcc.uchile.cl/nbaloian/cc3001/palabras5letras.txt
!wget https://dcc.uchile.cl/nbaloian/cc3001/palabras_posibles.txt
```

These are typically word lists or datasets for assignments.

## Assignment-Specific Notes

### Tarea 1: WORDLE Game

**Key Requirements:**
- Implement `clasifica(guess, enigma)` - returns "v", "a", "g" classification
- Implement `filtra(lista, guess, tf)` - filters word list based on classification
- Implement `jugar(enigma, L=[])` - main game loop
- Must handle both keyboard and list input
- Case-insensitive (convert to uppercase)
- Maximum 6 attempts
- Color output using colorama

**Important Details:**
- Words must be from provided word lists
- Invalid words don't count against attempt limit
- Filter word list after each guess
- Function must work with list input for testing/grading

### Auxiliar 0: Python/NumPy Tutorial

**Learning Objectives:**
- Google Colab environment
- Jupyter notebook features
- NumPy array operations
- Invariant-based algorithm design
- Recursion fundamentals

**Key Exercises:**
- Array manipulation
- Palindrome detection (invariant-based)
- Dutch National Flag problem
- Matrix creation and manipulation

### Ejercicios Set 1

**Topics Covered:**
1.1: Min/Max finding (optimization)
1.2: Lomuto partition algorithm
1.3: Horner's rule for polynomials
1.4: Sorted matrix search
1.5: CamelCase string transformation
1.6: Generating permutations (recursive)
1.7: Generating binary numbers (recursive)

## How AI Assistants Should Approach Tasks

### For Code Implementation Requests

1. **Analyze the problem statement**
   - Identify the algorithm type (iterative/recursive)
   - Note any invariant requirements
   - Check complexity requirements
   - Understand input/output format

2. **Plan the solution**
   - Determine the invariant (for iterative)
   - Identify base/recursive cases (for recursive)
   - Consider edge cases
   - Plan variable initialization

3. **Implement with explanation**
   - Write clean, commented code
   - Explain the invariant or recursion strategy
   - Show why the algorithm is correct
   - Discuss time/space complexity

4. **Test thoroughly**
   - Run provided test cases
   - Add additional edge case tests
   - Verify output format
   - Check error handling

### For Code Review Requests

1. **Check correctness**
   - Verify invariant is maintained
   - Check base cases in recursion
   - Look for off-by-one errors
   - Test edge cases

2. **Check style**
   - Consistent with notebook style
   - Appropriate comments
   - Clear variable names
   - Proper NumPy usage

3. **Check efficiency**
   - Meets complexity requirements
   - Uses appropriate data structures
   - Avoids unnecessary operations

### For Explanation Requests

1. **Explain at appropriate level**
   - Assume familiarity with basic Python
   - Focus on algorithm concepts
   - Reference course terminology (invariants, etc.)
   - Use examples from the notebooks

2. **Use course context**
   - Reference related exercises
   - Connect to covered topics
   - Use Spanish terms when appropriate
   - Cite professors' explanations when relevant

## Common Pitfalls to Avoid

### 1. Index Errors
```python
# Common mistake: Wrong range
for i in range(len(a)):
    if a[i] < a[i+1]:  # Error at last element!

# Correct:
for i in range(len(a)-1):
    if a[i] < a[i+1]:
```

### 2. NumPy vs List Confusion
```python
# Wrong: Treating NumPy array like list
a = np.array([1, 2, 3])
a.append(4)  # Error! NumPy arrays don't have append

# Right: Use NumPy functions
a = np.append(a, 4)
```

### 3. Invariant Violations
```python
# Wrong: Invariant not maintained
while i < j:
    i += 1  # Forgot to update j, infinite loop possible

# Right: Both variables updated to maintain invariant
while i < j:
    i += 1
    j -= 1
```

### 4. Case Sensitivity
```python
# WORDLE specific: Must normalize case
guess = input("Palabra: ")
guess = guess.upper()  # Don't forget this!
```

## Repository-Specific Commands

### Running Notebooks Locally

```bash
# Install dependencies
pip install numpy colorama jupyter

# Start Jupyter
jupyter notebook

# Open specific notebook
jupyter notebook CC3001_2025_2_Tarea_1.ipynb
```

### Verifying Git Status

```bash
# Check current branch
git branch

# View recent commits
git log --oneline -5

# Check for uncommitted changes
git status
```

## Contact and Resources

**Course Resources:**
- Course website: dcc.uchile.cl
- GitHub materials: github.com/ivansipiran/AED-Apuntes

**Professors:**
- Sección 1: Patricio Poblete
- Sección 2: Valentina Aravena / Nelson Baloian

**Teaching Assistants (Auxiliares):**
- Valentina Alarcón
- Javier Contreras
- Cristián Llull
- Antonia Del Castillo

## Version History

**Last Updated:** 2025-11-15
**Repository State:** Active coursework (Primavera 2025)
**Current Branch:** claude/claude-md-mi0uf4yyjias8bbu-01MeEBguHinjNRuXfMwC7cuz

## Summary for AI Assistants

This repository is an **active student learning environment** for an algorithms course. When assisting:

1. **Prioritize learning** over just getting correct answers
2. **Explain algorithms** with invariants, complexity analysis, and correctness arguments
3. **Follow notebook conventions** and don't modify infrastructure
4. **Test thoroughly** and handle edge cases
5. **Respect academic integrity** - guide rather than just solve
6. **Use course terminology** and maintain consistency with teaching materials
7. **Consider the educational context** - this is about learning algorithms, not just coding

The goal is to help the student learn algorithms and data structures, not just complete assignments. Focus on understanding, explanation, and correct algorithmic thinking.
