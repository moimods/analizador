# Analizador Léxico en Django

Sistema académico de análisis léxico (tokenización) con interfaz web. Reconoce tokens como palabras reservadas, variables, operadores, números enteros, caracteres especiales y saltos de línea.

## Arquitectura

```
automatas/
├── manage.py                    # Script de management de Django
├── automatasproject/            # Configuración del proyecto
│   ├── settings.py             # Configuración general
│   ├── urls.py                 # URLs principales
│   ├── asgi.py y wsgi.py       # Configuración ASGI/WSGI
├── lexer/                       # App Django principal
│   ├── lexer.py               # ⭐ Módulo de análisis léxico (independiente)
│   ├── views.py               # Vistas Django
│   ├── urls.py                # URLs de app
│   └── models.py, admin.py, apps.py
├── templates/lexer/
│   └── index.html             # Interfaz principal
├── static/
│   ├── css/style.css          # Estilos + syntax highlighting
│   └── js/script.js           # Lógica interactiva + AJAX
├── db.sqlite3                 # Base de datos (no usada aquí)
└── requirements.txt           # Dependencias Python
```

## Componentes Clave

### 1. Módulo Analizador Léxico (`lexer/lexer.py`)

**Independiente de Django**, puede usarse en cualquier proyecto Python.

```python
from lexer.lexer import analyze_code

resultado = analyze_code("x = 10")
# Retorna: {
#   "tokens": [
#     {"tipo": "VARIABLE", "valor": "x", "linea": 1, "columna": 1},
#     {"tipo": "OPERADOR", "valor": "=", "linea": 1, "columna": 3},
#     {"tipo": "ENTERO", "valor": "10", "linea": 1, "columna": 5}
#   ],
#   "errores": [],
#   "total_tokens": 3
# }
```

**Tipos de Tokens Reconocidos:**
- `PALABRA_RESERVADA`: if, else, for, while, def, class, return, etc.
- `VARIABLE`: identificadores válidos [a-zA-Z_][a-zA-Z0-9_]*
- `ENTERO`: números enteros [0-9]+
- `OPERADOR`: +, -, *, /, =, ==, !=, <, >, <=, >=, etc.
- `CARACTER_ESPECIAL`: ( ) { } [ ] ; , . :
- `SALTO_LINEA`: \n
- `ERROR`: caracteres no reconocidos

### 2. Backend Django

#### `lexer/views.py`
- `index(request)`: GET - Renderiza template HTML
- `analyze_lexer(request)`: POST - Recibe JSON con código, retorna JSON con tokens

#### `lexer/urls.py`
```python
urlpatterns = [
    path('', views.index, name='index'),           # GET /
    path('analyze/', views.analyze_lexer, name='analyze'),  # POST /analyze/
]
```

### 3. Frontend

#### `templates/lexer/index.html`
- Textarea para escribir código
- Botón "Analizar Código"
- Tabs con 3 vistas:
  1. **Tabla**: Columnas [#, Tipo, Valor, Línea, Columna]
  2. **Preview**: Código coloreado con syntax highlighting
  3. **JSON**: Vista raw del JSON retornado
- Sección de errores léxicos
- Estadísticas de tokens por tipo

#### `static/css/style.css`
- Diseño responsive con gradientes
- Colores específicos para cada tipo de token
- Syntax highlighting con esquema oscuro (dark mode)
- Responsive para móvil

#### `static/js/script.js`
- Comunicación AJAX con backend
- Renderizado dinámico de tabla, preview, JSON
- Manejo de tabs
- Generación de estadísticas

## Instrucciones de Ejecución

### 1. Instalación

```bash
# Navegar al directorio del proyecto
cd c:\Users\moise\OneDrive\Desktop\automatas

# Instalar dependencias
pip install -r requirements.txt

# O instalar Django directamente
pip install django
```

### 2. Ejecutar el servidor

```bash
python manage.py runserver
```

Salida esperada:
```
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

### 3. Acceder a la interfaz

Abrir navegador en: **http://localhost:8000/**

### 4. Usar el analizador

1. Escribir código en el textarea
2. Click en botón "Analizar Código"
3. Ver resultados en 3 vistas:
   - Tabla de tokens (recomendado para verificar tipos)
   - Preview coloreado (visualización tipo editor)
   - JSON raw (para integración)

## Ejemplo de Entrada y Salida

### Entrada (Código)
```python
x = 10
if x > 5:
    print("Hola")
```

### Salida (Tokens)

| # | Tipo | Valor | Línea | Columna |
|----|------|-------|-------|---------|
| 1 | VARIABLE | x | 1 | 1 |
| 2 | OPERADOR | = | 1 | 3 |
| 3 | ENTERO | 10 | 1 | 5 |
| 4 | SALTO_LINEA | \n | 1 | 7 |
| 5 | PALABRA_RESERVADA | if | 2 | 1 |
| 6 | VARIABLE | x | 2 | 4 |
| 7 | OPERADOR | > | 2 | 6 |
| 8 | ENTERO | 5 | 2 | 8 |
| 9 | CARACTER_ESPECIAL | : | 2 | 9 |
| 10 | SALTO_LINEA | \n | 2 | 10 |
| 11 | VARIABLE | print | 3 | 5 |
| 12 | CARACTER_ESPECIAL | ( | 3 | 10 |
| 13 | VARIABLE | "Hola" | 3 | 11 |
| 14 | CARACTER_ESPECIAL | ) | 3 | 17 |
| 15 | SALTO_LINEA | \n | 3 | 18 |

### Estadísticas
- **Total Tokens**: 15
- **Palabras Reservadas**: 1
- **Variables**: 3
- **Números**: 2
- **Operadores**: 2
- **Caracteres Especiales**: 3
- **Saltos de Línea**: 3

## Pruebas

Ejecutar suite de tests:

```bash
python manage.py test lexer
```

## Mejoras Opcionales (Roadmap)

### 1. Análisis Sintáctico (PLY)

Implementar analizador sintáctico usando PLY (Python Lex-Yacc):

```python
# pip install ply
import ply.lex as lex
import ply.yacc as yacc

# Definir tokens y reglas gramaticales
# Generar árbol sintáctico (AST)
```

### 2. Generación de AST (Abstract Syntax Tree)

```python
class ASTNode:
    def __init__(self, tipo, valor=None, hijos=None):
        self.tipo = tipo
        self.valor = valor
        self.hijos = hijos or []

# Renderizar árbol en interfaz con visualización gráfica
```

### 3. Validación de Errores Sintácticos

Después del análisis léxico:
- Verificar estructura de paréntesis/corchetes
- Validar precedencia de operadores
- Detectar bloques mal cerrados

### 4. Exportación y Análisis

- Exportar tokens a CSV/JSON/XML
- Análisis de frecuencia de tokens
- Estadísticas detalladas por línea

### 5. Soporte Multilenguaje

- Agregar palabras reservadas de distintos lenguajes (C, Java, JavaScript)
- Permitir seleccionar lenguaje en interfaz

### 6. Temas y Personalización

- Selector de tema (claro/oscuro)
- Personalizar colores de tokens
- Exportar tema

## Estructura de Peticiones AJAX

### Request (POST /analyze/)
```json
{
    "codigo": "x = 10\nif x > 5:\n    print(x)"
}
```

### Response
```json
{
    "tokens": [
        {
            "tipo": "VARIABLE",
            "valor": "x",
            "linea": 1,
            "columna": 1
        },
        {
            "tipo": "OPERADOR",
            "valor": "=",
            "linea": 1,
            "columna": 3
        }
    ],
    "errores": [],
    "total_tokens": 15
}
```

## Notas Académicas

### Conceptos Implementados

1. **Autómata Finito**: El analizador léxico actúa como un DFA (Deterministic Finite Automaton)
2. **Expresiones Regulares**: Utilizadas para reconocer patrones de tokens
3. **Compilación**: Fase lexical de un compilador
4. **Manejo de Estados**: Posición actual en el código (línea, columna)

### Patrones Regex Utilizados

- **Variable**: `[a-zA-Z_][a-zA-Z0-9_]*`
- **Entero**: `\d+`
- **Operador de 2 caracteres**: `==|!=|<=|>=|//|\*\*|\+=|-=|/=|\*=`
- **Operador simple**: `[+\-*/%=<>!&|^~]`

## Solución de Problemas

### "ModuleNotFoundError: No module named 'django'"
```bash
pip install django
```

### Puerto 8000 ya en uso
```bash
python manage.py runserver 8001
```

### Cambios en código no se reflejan
```bash
# Reiniciar servidor (Ctrl+C, luego):
python manage.py runserver
```

### CSRF token error
Verificar que el token se envía correctamente en JS (`getCookie('csrftoken')`)

## Contacto y Soporte

Para dudas sobre autómatas, lenguajes formales o compiladores, revisar:
- Teoría de autómatas: Hopcroft & Ullman
- Compiladores: Dragon Book (Aho, Sethi, Ullman)
- Django: https://docs.djangoproject.com/

---

**Última actualización**: April 2026  
**Estado**: ✅ Funcional | Listo para exposición académica
