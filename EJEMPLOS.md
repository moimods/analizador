# Ejemplos de Prueba - Analizador Léxico

## Ejemplo 1: Asignación Simple (Básico)

```python
x = 10
```

**Tokens esperados:**
- `x` → VARIABLE (L1:C1)
- `=` → OPERADOR (L1:C3)
- `10` → ENTERO (L1:C5)

**Total:** 3 tokens

---

## Ejemplo 2: Estructura if (Intermedio)

```python
if x > 5:
    print("Mayor")
```

**Análisis:**
- Línea 1: `if` (PALABRA_RESERVADA), `x` (VARIABLE), `>` (OPERADOR), `5` (ENTERO), `:` (CARACTER_ESPECIAL)
- Salto de línea
- Línea 2: `print` (VARIABLE), `(` (CARACTER_ESPECIAL), `"Mayor"` (se tokeniza como palabra/identificador), `)` (CARACTER_ESPECIAL)

**Total:** ~9 tokens

---

## Ejemplo 3: Bucle for (Avanzado)

```python
for i in range(10):
    if i % 2 == 0:
        print(i)
```

**Análisis de tipos:**
- 4 palabras reservadas: for, in, if
- 5 variables: i, range, print
- 2 enteros: 10, 2, 0
- 6 operadores: %, ==
- 6 caracteres especiales: ( ) : ( ) :
- 2 saltos de línea

**Total:** ~25 tokens

---

## Ejemplo 4: Operadores Complejos

```python
x += 5
y = x ** 2
z = (x + y) * 10
```

**Operadores reconocidos:**
- `+=` → OPERADOR (dos caracteres)
- `**` → OPERADOR (exponenciación)
- `+`, `*` → OPERADORES

**Caracteres especiales:**
- `(`, `)` → CARACTER_ESPECIAL

**Total:** ~16 tokens

---

## Ejemplo 5: Error Léxico (Detectar Caracteres Inválidos)

```python
x = 10 @ y
```

⚠️ **Errores:**
- `@` → CARÁCTER NO VÁLIDO en L1:C9

**Tokens válidos antes del error:**
- `x` → VARIABLE
- `=` → OPERADOR
- `10` → ENTERO
- `@` → ERROR (carácter no válido)
- `y` → VARIABLE

**Total:** 5 tokens (1 es ERROR)

---

## Ejemplo 6: Código Funcional Completo

```python
def factorial(n):
    if n <= 1:
        return 1
    else:
        return n * factorial(n - 1)

resultado = factorial(5)
print(resultado)
```

**Estadísticas esperadas:**
- Palabras reservadas: def, if, return, else, return (5)
- Variables: factorial, n, return, factorial, n, resultado, factorial, print, resultado (múltiples)
- Números: 1, 5 (2)
- Operadores: <=, *, - (3)
- Caracteres especiales: ( ) : ( ) ( ) ( ) = ( ) (muchos)
- Saltos de línea: 7

**Total:** ~50-60 tokens

---

## Cómo Usar

### Opción 1: Copiar-Pegar en Interfaz Web
1. Abrir http://localhost:8000/
2. Copiar código de ejemplo en el textarea
3. Click "Analizar Código"
4. Ver resultados en tabla, preview o JSON

### Opción 2: Test Automatizado
```bash
python manage.py test lexer
```

### Opción 3: Usar desde Python Directamente
```python
from lexer.lexer import analyze_code

resultado = analyze_code("x = 10")
print(resultado)
# Output: {'tokens': [...], 'errores': [], 'total_tokens': 3}
```

---

## Palabras Reservadas Soportadas

```
if, else, elif, for, while, def, class, return,
import, from, as, try, except, finally, with,
pass, break, continue, and, or, not, in, is,
True, False, None, lambda, yield, async, await,
global, nonlocal, assert, del, raise
```

---

## Operadores Soportados

**Un carácter:**
```
+ - * / % = < > ! & | ^ ~
```

**Dos caracteres:**
```
== != <= >= += -= *= /= **  //  <<  >>
&= |= ^= >>=  <<=  //=  **=
```

---

## Casos de Uso

### 1. Validación Léxica
Verificar que el código tiene todos los tokens válidos sin caracteres inválidos.

### 2. Estadísticas de Código
Contar tipos de tokens para análisis de complejidad léxica.

### 3. Educación en Compiladores
Demostrar fase lexical de compilación.

### 4. Integración en IDE
Base para syntax highlighting.

---

## Notas

- Los espacios y tabs se ignoran (no generan tokens)
- Las líneas en blanco generan un SALTO_LINEA
- Los caracteres no reconocidos generan ERROR
- Strings no se tokenizaban como unidad (se interpretan como secuencia de caracteres)

---

**Última actualización:** April 2026
