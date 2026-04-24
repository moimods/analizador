# Mejoras Opcionales - Analizador Léxico

## 1. Análisis Sintáctico con PLY (Python Lex-Yacc)

### Descripción
Implementar analizador sintáctico que valide la estructura gramatical del código, no solo los tokens.

### Implementación

```python
# lexer/parser.py

import ply.lex as lex
import ply.yacc as yacc
from lexer.lexer import LexicalAnalyzer

# Instalación: pip install ply

class SyntaxAnalyzer:
    def __init__(self):
        self.analyzer = LexicalAnalyzer()
        self.parser = yacc.yacc()
    
    def parse(self, codigo):
        """Analizar sintaxis del código"""
        tokens, errores = self.analyzer.tokenize(codigo)
        
        try:
            # Validaciones sintácticas
            self.validate_parentheses(tokens)
            self.validate_structure(tokens)
            return {'valid': True, 'errors': []}
        except SyntaxError as e:
            return {'valid': False, 'errors': [str(e)]}
    
    def validate_parentheses(self, tokens):
        """Validar coincidencia de paréntesis, corchetes, llaves"""
        stack = []
        pairs = {'(': ')', '[': ']', '{': '}'}
        
        for token in tokens:
            if token.valor in pairs:
                stack.append(token.valor)
            elif token.valor in pairs.values():
                if not stack or pairs[stack.pop()] != token.valor:
                    raise SyntaxError(f"Paréntesis no coinciden en L{token.linea}")
        
        if stack:
            raise SyntaxError(f"Paréntesis sin cerrar: {stack}")
```

### Vista Django Modificada

```python
# lexer/views.py

def analyze_syntax(request):
    """Análisis léxico + sintáctico"""
    try:
        data = json.loads(request.body)
        codigo = data.get('codigo', '')
        
        from .parser import SyntaxAnalyzer
        analyzer = SyntaxAnalyzer()
        resultado_sintaxis = analyzer.parse(codigo)
        
        resultado_lexico = analyze_code(codigo)
        
        return JsonResponse({
            'tokens': resultado_lexico['tokens'],
            'sintaxis_valida': resultado_sintaxis['valid'],
            'errores_sintaxis': resultado_sintaxis['errors'],
            'errores_lexicos': resultado_lexico['errores'],
        })
    except Exception as e:
        return JsonResponse({'error': str(e)}, status=500)
```

---

## 2. Generación de Árbol Sintáctico (AST)

### Descripción
Crear representación en árbol de la estructura sintáctica del código.

### Implementación

```python
# lexer/ast_builder.py

class ASTNode:
    def __init__(self, tipo, valor=None, hijos=None, linea=None, columna=None):
        self.tipo = tipo
        self.valor = valor
        self.hijos = hijos or []
        self.linea = linea
        self.columna = columna
    
    def add_child(self, child):
        self.hijos.append(child)
    
    def to_dict(self):
        """Serializar AST a diccionario"""
        return {
            'tipo': self.tipo,
            'valor': self.valor,
            'linea': self.linea,
            'columna': self.columna,
            'hijos': [child.to_dict() for child in self.hijos]
        }


class ASTBuilder:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0
    
    def build(self):
        """Construir AST a partir de tokens"""
        root = ASTNode('PROGRAMA')
        
        while self.pos < len(self.tokens):
            stmt = self.parse_statement()
            if stmt:
                root.add_child(stmt)
            self.pos += 1
        
        return root
    
    def parse_statement(self):
        """Parsear una instrucción"""
        token = self.current_token()
        
        if token.tipo == 'PALABRA_RESERVADA':
            if token.valor == 'if':
                return self.parse_if_statement()
            elif token.valor == 'for':
                return self.parse_for_statement()
            # ... más casos
        
        return self.parse_assignment()
    
    def current_token(self):
        if self.pos < len(self.tokens):
            return self.tokens[self.pos]
        return None
    
    def parse_if_statement(self):
        """Parsear: if <condición>: <bloque>"""
        node = ASTNode('IF_STMT', linea=self.current_token().linea)
        self.pos += 1  # skip 'if'
        
        # Parsear condición
        condition = self.parse_expression()
        node.add_child(ASTNode('CONDICION', hijos=[condition]))
        
        return node
```

### Visualización en Frontend

```javascript
// static/js/ast-visualizer.js

function renderAST(astData, containerId) {
    const container = document.getElementById(containerId);
    
    function buildTree(node, level = 0) {
        const nodeEl = document.createElement('div');
        nodeEl.className = 'ast-node';
        nodeEl.style.marginLeft = (level * 30) + 'px';
        nodeEl.textContent = `${node.tipo}${node.valor ? ': ' + node.valor : ''}`;
        
        container.appendChild(nodeEl);
        
        node.hijos.forEach(child => buildTree(child, level + 1));
    }
    
    buildTree(astData);
}
```

---

## 3. Validación de Errores Sintácticos Avanzada

### Descripción
Detección de errores más específicos: variables sin definir, tipos incompatibles, etc.

### Implementación

```python
# lexer/validator.py

class SemanticValidator:
    def __init__(self):
        self.variables_declaradas = set()
        self.errores = []
    
    def validate(self, tokens):
        """Validación semántica del código"""
        for i, token in enumerate(tokens):
            if token.tipo == 'VARIABLE':
                # Detectar uso antes de declaración
                if self.es_asignacion(tokens, i):
                    self.variables_declaradas.add(token.valor)
                elif token.valor not in self.variables_declaradas:
                    if not self.es_palabra_clave(token.valor):
                        self.errores.append(
                            f"Variable '{token.valor}' no definida en L{token.linea}"
                        )
        
        return {'errores': self.errores}
    
    def es_asignacion(self, tokens, pos):
        """Verificar si el token es parte de una asignación"""
        if pos + 1 < len(tokens):
            return tokens[pos + 1].tipo == 'OPERADOR' and tokens[pos + 1].valor == '='
        return False
```

---

## 4. Exportación de Resultados

### Formatos Soportados

```python
# lexer/exporters.py

import csv
import json
import xml.etree.ElementTree as ET

class TokenExporter:
    @staticmethod
    def to_csv(tokens, filename):
        """Exportar tokens a CSV"""
        with open(filename, 'w', newline='') as f:
            writer = csv.writer(f)
            writer.writerow(['Tipo', 'Valor', 'Línea', 'Columna'])
            for token in tokens:
                writer.writerow([
                    token.tipo.value,
                    token.valor,
                    token.linea,
                    token.columna
                ])
    
    @staticmethod
    def to_json(tokens, filename):
        """Exportar tokens a JSON"""
        with open(filename, 'w', encoding='utf-8') as f:
            json.dump([t.to_dict() for t in tokens], f, indent=2)
    
    @staticmethod
    def to_xml(tokens, filename):
        """Exportar tokens a XML"""
        root = ET.Element('analisis')
        tokens_elem = ET.SubElement(root, 'tokens')
        
        for token in tokens:
            token_elem = ET.SubElement(tokens_elem, 'token')
            ET.SubElement(token_elem, 'tipo').text = token.tipo.value
            ET.SubElement(token_elem, 'valor').text = token.valor
            ET.SubElement(token_elem, 'linea').text = str(token.linea)
            ET.SubElement(token_elem, 'columna').text = str(token.columna)
        
        tree = ET.ElementTree(root)
        tree.write(filename, encoding='utf-8')
```

### Vista para Descargar

```python
def export_tokens(request):
    """Descargar tokens en formato especificado"""
    formato = request.GET.get('format', 'json')  # json, csv, xml
    codigo = request.POST.get('codigo')
    
    tokens, _ = analyzer.tokenize(codigo)
    
    filename = f'tokens.{formato}'
    
    if formato == 'csv':
        exporter.to_csv(tokens, filename)
    elif formato == 'json':
        exporter.to_json(tokens, filename)
    elif formato == 'xml':
        exporter.to_xml(tokens, filename)
    
    with open(filename, 'rb') as f:
        response = HttpResponse(f.read(), 
                               content_type='application/octet-stream')
        response['Content-Disposition'] = f'attachment; filename="{filename}"'
        return response
```

---

## 5. Análisis Estadístico Avanzado

### Implementación

```python
# lexer/statistics.py

from collections import Counter
from typing import Dict, List

class CodeStatistics:
    def __init__(self, tokens: List):
        self.tokens = tokens
    
    def calcular_estadisticas(self) -> Dict:
        """Calcular estadísticas detalladas"""
        tipos = [t.tipo.value for t in self.tokens]
        valores = [t.valor for t in self.tokens]
        
        return {
            'total_tokens': len(self.tokens),
            'tokens_unicos': len(set(valores)),
            'distribucion_tipos': dict(Counter(tipos)),
            'frecuencia_palabras': dict(Counter(valores)),
            'lineas_totales': max(t.linea for t in self.tokens) if self.tokens else 0,
            'promedio_tokens_por_linea': len(self.tokens) / (
                max(t.linea for t in self.tokens) if self.tokens else 1
            ),
            'complejidad_lexica': self._calcular_complejidad(),
        }
    
    def _calcular_complejidad(self) -> float:
        """Calcular índice de complejidad léxica"""
        # Más operadores = más complejo
        operadores = sum(1 for t in self.tokens if t.tipo.value == 'OPERADOR')
        return operadores / len(self.tokens) if self.tokens else 0
```

---

## 6. Soporte Multilenguaje

### Implementación

```python
# lexer/languages.py

LENGUAJES_SOPORTADOS = {
    'python': {
        'palabras_reservadas': {
            'if', 'else', 'elif', 'for', 'while', 'def', 'class', ...
        },
        'operadores': {'+', '-', '*', '/', ...}
    },
    'javascript': {
        'palabras_reservadas': {
            'if', 'else', 'for', 'while', 'function', 'const', 'let', ...
        },
        'operadores': {'+', '-', '*', '/', '=>', ...}
    },
    'java': {
        'palabras_reservadas': {
            'if', 'else', 'for', 'while', 'public', 'static', 'void', ...
        },
        'operadores': {'+', '-', '*', '/', ...}
    },
    'c': {
        'palabras_reservadas': {
            'if', 'else', 'for', 'while', 'int', 'void', 'char', ...
        },
        'operadores': {'+', '-', '*', '/', '&', '|', ...}
    }
}

class MultiLanguageAnalyzer(LexicalAnalyzer):
    def __init__(self, lenguaje='python'):
        super().__init__()
        self.lenguaje = lenguaje
        self.PALABRAS_RESERVADAS = LENGUAJES_SOPORTADOS[lenguaje]['palabras_reservadas']
        self.OPERADORES = LENGUAJES_SOPORTADOS[lenguaje]['operadores']
```

---

## 7. Integración con IDE (VSCode Extension)

### Concepto
Crear extensión de VSCode que use el servidor Django para análisis en tiempo real.

```typescript
// vscode-extension/extension.ts

import * as vscode from 'vscode';

export function activate(context: vscode.ExtensionContext) {
    const disposable = vscode.commands.registerCommand(
        'analizador-lexico.analyze',
        async () => {
            const editor = vscode.window.activeTextEditor;
            if (!editor) return;
            
            const codigo = editor.document.getText();
            
            // Enviar al servidor Django
            const response = await fetch('http://localhost:8000/analyze/', {
                method: 'POST',
                body: JSON.stringify({ codigo })
            });
            
            const data = await response.json();
            
            // Mostrar decoraciones
            mostrarTokens(editor, data.tokens);
        }
    );
}
```

---

## 8. Renderización de Diagrama de Autómatas

### Implementación con Graphviz

```python
# lexer/automata_visualizer.py

import graphviz

class AutomataVisualizer:
    def generar_automata_finito(self):
        """Generar visualización del autómata finito"""
        dot = graphviz.Digraph(comment='Autómata Finito Determinista')
        
        # Estados
        dot.node('q0', label='q0', shape='circle')
        dot.node('q1', label='q1', shape='circle')
        dot.node('q2', label='q2', shape='doublecircle')  # Estado aceptador
        
        # Transiciones
        dot.edge('q0', 'q1', label='[a-zA-Z_]')
        dot.edge('q1', 'q1', label='[a-zA-Z0-9_]')
        dot.edge('q1', 'q2', label='EOF')
        
        return dot.render('automata', format='svg')
```

---

## 9. Testing Avanzado

```python
# lexer/test_advanced.py

class PerformanceTestCase(TestCase):
    def test_large_file_performance(self):
        """Probar rendimiento con archivo grande (10000 líneas)"""
        import time
        
        codigo = "x = 1\n" * 10000
        
        start = time.time()
        resultado = analyze_code(codigo)
        end = time.time()
        
        # Debe completarse en < 1 segundo
        self.assertLess(end - start, 1.0)
        self.assertEqual(len(resultado['tokens']), 30000)

class EdgeCaseTestCase(TestCase):
    def test_empty_code(self):
        resultado = analyze_code("")
        self.assertEqual(len(resultado['tokens']), 0)
    
    def test_only_whitespace(self):
        resultado = analyze_code("   \n\t\n   ")
        self.assertEqual(len(resultado['tokens']), 2)  # 2 saltos de línea
    
    def test_unicode_characters(self):
        resultado = analyze_code("x = '你好'")
        # Las comillas son caracteres especiales, no el contenido
```

---

## 10. API REST Completa

```python
# lexer/api_views.py

from rest_framework import viewsets, serializers
from rest_framework.response import Response
from rest_framework.decorators import action

class TokenSerializer(serializers.Serializer):
    tipo = serializers.CharField()
    valor = serializers.CharField()
    linea = serializers.IntegerField()
    columna = serializers.IntegerField()

class AnalyzerViewSet(viewsets.ViewSet):
    @action(detail=False, methods=['post'])
    def tokenize(self, request):
        """POST /api/tokenize/"""
        codigo = request.data.get('codigo')
        resultado = analyze_code(codigo)
        serializer = TokenSerializer(
            [t for t in resultado['tokens']],
            many=True
        )
        return Response(serializer.data)
    
    @action(detail=False, methods=['get'])
    def statistics(self, request):
        """GET /api/statistics/"""
        codigo = request.query_params.get('codigo')
        resultado = analyze_code(codigo)
        stats = CodeStatistics(resultado['tokens']).calcular_estadisticas()
        return Response(stats)
```

---

## Prioridad de Implementación

1. **Alta**: Validación de paréntesis (5 líneas)
2. **Media**: AST completo (50 líneas)
3. **Baja**: Extensión VSCode (200 líneas)

---

**Última actualización:** April 2026
