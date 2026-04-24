# Parámetros del analizador léxico robusto

## Parámetros internos obligatorios

1. `linea`
- Inicia en `1`.
- Se incrementa al detectar `\n`.

2. `columna`
- Inicia en `1`.
- Se incrementa por cada carácter consumido.
- Se reinicia a `1` al pasar a una nueva línea.

3. `indice`
- Recorre el string de entrada carácter por carácter.

4. `SALTO_LINEA`
- Se genera token `SALTO_LINEA` con valor `"\\n"` al encontrar `\n`.

## Orden estricto de reconocimiento

1. `SALTO_LINEA`
2. `ESPACIOS/TABS`
3. `COMENTARIOS`
4. `STRINGS`
5. `PALABRA_RESERVADA / VARIABLE / BOOLEANO / NULL`
6. `NÚMEROS` (`ENTERO` y `FLOAT`)
7. `OPERADORES` (multi-caracter primero)
8. `CARACTER_ESPECIAL`
9. `ERROR`

## Tokens soportados

- `PALABRA_RESERVADA`
- `VARIABLE`
- `ENTERO`
- `FLOAT`
- `STRING`
- `OPERADOR`
- `CARACTER_ESPECIAL`
- `COMENTARIO`
- `SALTO_LINEA`
- `ESPACIO` (opcional)
- `BOOLEANO`
- `NULL`
- `ERROR`

## Configuración multi-lenguaje

El analizador usa `LANG_CONFIG` con:
- `python`
- `java`
- `javascript`

Cada lenguaje define:
- palabras reservadas
- booleanos
- nulls
- comentarios de línea y bloque
- operadores
- caracteres especiales

## Errores léxicos avanzados

- carácter inválido
- string sin cerrar
- comentario multilínea sin cerrar
- número mal formado

## Salida JSON compatible con Django

La función pública `analyze_code(codigo, lenguaje="python", incluir_espacios=False)` retorna:

```json
{
  "tokens": [
    {
      "tipo": "VARIABLE",
      "valor": "x",
      "linea": 1,
      "columna": 1
    }
  ],
  "errores": [],
  "total_tokens": 1
}
```

## Ejemplo funcional

Entrada:

```text
x = 10
msg = "hola"
# comentario
pi = 10.5
flag = True
n = None
```

Salida esperada (resumen de tipos):
- `VARIABLE`
- `OPERADOR`
- `ENTERO`
- `STRING`
- `COMENTARIO`
- `FLOAT`
- `BOOLEANO`
- `NULL`
- `SALTO_LINEA`
