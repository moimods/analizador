# Guía de Inicio Rápido - Analizador Léxico en Django

## ✅ Requisitos Previos

- Python 3.8+ (verificar: `python --version`)
- pip instalado (verificar: `pip --version`)
- Navegador web moderno (Chrome, Firefox, Edge, Safari)

## 📋 Estructura del Proyecto

```
automatas/
├── manage.py                    # Script principal de Django
├── README.md                    # Documentación completa
├── EJEMPLOS.md                  # Ejemplos de uso
├── INICIO_RAPIDO.md            # Este archivo
├── requirements.txt            # Dependencias
├── automatasproject/           # Configuración Django
├── lexer/                       # Aplicación principal
├── templates/                   # HTML
└── static/                      # CSS y JavaScript
```

## 🚀 Pasos para Ejecutar

### Paso 1: Descargar/Acceder al Proyecto

```bash
cd c:\Users\moise\OneDrive\Desktop\automatas
```

### Paso 2: Instalar Dependencias

```bash
# Opción A: Usar requirements.txt (recomendado)
pip install -r requirements.txt

# Opción B: Instalar Django directamente
pip install django
```

**Salida esperada:**
```
Successfully installed django-6.0.4 asgiref-3.11.1 sqlparse-0.5.5
```

### Paso 3: Preparar Base de Datos (Opcional)

```bash
python manage.py migrate --run-syncdb
```

**Salida esperada:**
```
Operations to perform:
  Synchronize unmigrated apps: lexer
  Apply all migrations: auth, contenttypes, sessions
...
OK
```

### Paso 4: Iniciar Servidor

```bash
python manage.py runserver
```

**Salida esperada:**
```
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

### Paso 5: Abrir en Navegador

```
http://localhost:8000/
```

✅ **¡Interfaz lista!**

---

## 📝 Usar el Analizador

### Interfaz Web (Recomendado)

1. **Escribir código** en el textarea
2. **Click en "Analizar Código"**
3. **Ver resultados** en 3 vistas:
   - 📋 **Tabla**: Estructura clara de tokens
   - ✨ **Preview**: Código coloreado
   - { } **JSON**: Formato raw para integración

### Terminal/Python

```python
# Test desde Python
from lexer.lexer import analyze_code

resultado = analyze_code("x = 10\nprint(x)")
print(resultado)
```

### Test Automatizado

```bash
python manage.py test lexer
```

---

## 🔧 Solución de Problemas

### Error: "ModuleNotFoundError: No module named 'django'"

**Solución:**
```bash
pip install django
```

### Puerto 8000 ya en uso

**Opción 1:** Usar otro puerto
```bash
python manage.py runserver 8001
# Luego abrir: http://localhost:8001/
```

**Opción 2:** Liberar puerto (en otra terminal como admin)
```powershell
netstat -ano | findstr :8000
taskkill /PID <PID> /F
```

### Cambios en código no se reflejan

**Solución:**
```bash
# Presionar Ctrl+C en la terminal del servidor
# Luego:
python manage.py runserver
```

### CSRF Token Missing Error

Verificar que JavaScript está habilitado y que no hay errores en consola (F12 → Console).

---

## 🎓 Ejemplos Rápidos para Probar

Copiar y pegar en el textarea de la interfaz:

### Ejemplo 1: Variable
```python
x = 5
```
Expected: 3 tokens

### Ejemplo 2: If Statement
```python
if x > 10:
    print("Mayor")
```
Expected: ~9 tokens

### Ejemplo 3: Operadores Complejos
```python
y = x ** 2
z = (x + y) / 2
```
Expected: ~11 tokens

### Ejemplo 4: Error Léxico (@ no reconocido)
```python
x = 10 @ 5
```
Expected: Error léxico detectado

Ver archivo [EJEMPLOS.md](EJEMPLOS.md) para más ejemplos.

---

## 📊 Características de la Interfaz

✅ **Análisis Léxico Completo**
- Reconoce 7 tipos de tokens
- Posición exacta (línea, columna)
- Detección de errores léxicos

✅ **3 Vistas de Resultados**
- Tabla estructurada
- Preview con colores
- JSON raw

✅ **Estadísticas Automáticas**
- Conteo de tokens por tipo
- Resumen de análisis

✅ **Responsive Design**
- Funciona en desktop, tablet, móvil
- Dark mode por defecto

✅ **Interfaz Profesional**
- Gradientes y animaciones
- UX amigable
- Mensajes de error claros

---

## 🔍 Arquitectura

```
┌─────────────────────────────────────────────────┐
│         Frontend (JavaScript/HTML/CSS)          │
│  - Textarea, Botón "Analizar"                   │
│  - 3 Tabs (Tabla, Preview, JSON)                │
│  - Estadísticas en tiempo real                  │
└──────────────────┬──────────────────────────────┘
                   │ POST /analyze/ (JSON)
                   ↓
┌─────────────────────────────────────────────────┐
│        Backend (Django - views.py)              │
│  - Recibe código en JSON                        │
│  - Llama al analizador léxico                   │
│  - Retorna JSON con tokens + errores            │
└──────────────────┬──────────────────────────────┘
                   │ JSON Response
                   ↓
┌─────────────────────────────────────────────────┐
│   Analizador Léxico (lexer.py - módulo puro)   │
│  - Tokenización con regex                       │
│  - Manejo de errores                            │
│  - Posición exacta (línea, columna)             │
└─────────────────────────────────────────────────┘
```

---

## 📚 Estructura de Respuesta JSON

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
        },
        {
            "tipo": "ENTERO",
            "valor": "10",
            "linea": 1,
            "columna": 5
        }
    ],
    "errores": [],
    "total_tokens": 3
}
```

---

## 🛠️ Personalización

### Agregar Palabras Reservadas

**Archivo:** `lexer/lexer.py` → línea ~38

```python
PALABRAS_RESERVADAS = {
    'if', 'else', 'for', 'while',  # Existentes
    'nuevapalabra',                 # Agregar aquí
}
```

### Cambiar Colores de Tokens

**Archivo:** `static/css/style.css` → línea ~7

```css
:root {
    --token-keyword: #ec4899;    /* Cambiar color aquí */
    --token-variable: #3b82f6;   /* O aquí */
    ...
}
```

### Cambiar Operadores Soportados

**Archivo:** `lexer/lexer.py` → línea ~47

```python
OPERADORES = {
    '+', '-', '*', '/',  # Existentes
    '///',               # Agregar operador nuevo
}
```

---

## 📖 Recursos Adicionales

- **README.md**: Documentación técnica completa
- **EJEMPLOS.md**: Casos de uso y ejemplos
- **lexer/lexer.py**: Código fuente comentado del analizador
- **Django Docs**: https://docs.djangoproject.com/

---

## 🐛 Reporte de Problemas

Si encuentras un problema:

1. Verificar que Django está instalado: `pip list | grep django`
2. Revisar consola del navegador (F12)
3. Verificar que el servidor está corriendo
4. Leer README.md para troubleshooting

---

## ✨ Próximos Pasos

Después de familiarizarte:

- [ ] Ejecutar pruebas: `python manage.py test lexer`
- [ ] Revisar código fuente de lexer.py
- [ ] Personalizar colores CSS
- [ ] Agregar más palabras reservadas
- [ ] Explorar mejoras opcionales (PLY, AST)

---

**Estado:** ✅ Listo para usar  
**Última actualización:** April 2026  
**Versión de Django:** 6.0.4
