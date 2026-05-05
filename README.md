# CLAUDE.md — Proyecto Nro. 1: Hoja de Cálculo con Matrices Dispersas

## Tu tarea

Implementa una hoja de cálculo simple en **C++17** usando una **matriz dispersa con listas enlazadas cruzadas**. El proyecto debe compilar con Qt5 o Qt6 y estar dividido en módulos con responsabilidades separadas.

---

## Estructura de archivos que debes crear

```
proyecto1/
├── src/
│   ├── main.cpp
│   ├── data/
│   │   ├── Node.h
│   │   ├── SparseMatrix.h
│   │   └── SparseMatrix.cpp
│   ├── logic/
│   │   ├── FormulaEvaluator.h
│   │   └── FormulaEvaluator.cpp
│   └── ui/
│       ├── MainWindow.h
│       ├── MainWindow.cpp
│       └── Theme.h
├── spreadsheet.pro
└── README.md
```

---

## Reglas que debes seguir

- **No uses STL** para la estructura principal. Prohibido `std::map`, `std::unordered_map` y contenedores similares para la matriz. Solo se permite `std::string` para valores de texto.
- **Separa responsabilidades**: `SparseMatrix` no importa nada de Qt. `MainWindow` no implementa lógica de datos, solo llama métodos de `SparseMatrix` y `FormulaEvaluator`.
- **No mezcles lógica con UI** en ningún archivo.
- Implementa todo con **punteros propios**, sin smart pointers.
- **Comenta el código** siguiendo estas reglas:
  - Cada archivo `.h` debe tener un comentario al inicio explicando qué representa ese módulo.
  - Cada clase debe tener un comentario describiendo su responsabilidad.
  - Cada método público debe tener un comentario explicando qué hace, qué recibe y qué retorna.
  - Dentro de los métodos, comenta los bloques no obvios, especialmente la reconexión de punteros en eliminaciones.
  - Usa `//` para explicaciones cortas y `/* */` solo para encabezados de archivo.
  - No comentes lo que ya es evidente por el nombre de la variable o función.

---

## Lo que debe hacer cada archivo

### `data/Node.h`
Define el struct `Node` con:
- `int row`, `int col`
- `std::string value`
- `Node* nextInRow`
- `Node* nextInCol`

### `data/SparseMatrix.h` y `SparseMatrix.cpp`
Implementa la clase `SparseMatrix` con nodos cabecera por fila y por columna activa. Solo existen nodos para celdas con contenido.

Debe tener estos métodos:
- `void insert(int row, int col, std::string value)` — inserta o actualiza sin crear nodo duplicado
- `std::string get(int row, int col)` — retorna el valor o cadena vacía si no existe
- `void deleteCell(int row, int col)` — elimina el nodo y reconecta `nextInRow` y `nextInCol` de los vecinos
- `void deleteRow(int row)` — elimina todos los nodos de la fila actualizando punteros de columna
- `void deleteCol(int col)` — elimina todos los nodos de la columna actualizando punteros de fila
- `void deleteRange(int r1, int c1, int r2, int c2)` — elimina todos los nodos en el rango rectangular
- `double sum(int r1, int c1, int r2, int c2)` — suma valores numéricos del rango
- `double average(int r1, int c1, int r2, int c2)`
- `double max(int r1, int c1, int r2, int c2)`
- `double min(int r1, int c1, int r2, int c2)`

Maneja estos casos borde sin crash:
- Consultar o eliminar celda inexistente
- Eliminar fila o columna vacía
- Agregación sobre rango sin valores numéricos

### `logic/FormulaEvaluator.h` y `FormulaEvaluator.cpp`
Clase `FormulaEvaluator` que recibe un puntero a `SparseMatrix`.

- Si la expresión empieza con `=`, la evalúa
- Resuelve referencias a celdas (ej. `A1`, `B3`) consultando la matriz
- Soporta operaciones `+`, `-`, `*`, `/` entre valores numéricos y referencias
- Ejemplos válidos: `=A1+B1`, `=A1*2`, `=B3-C1/2`

### `ui/MainWindow.h` y `MainWindow.cpp`
Ventana principal Qt. Solo presenta datos y captura eventos del usuario. Delega todo a `SparseMatrix` y `FormulaEvaluator`.

Debe tener:
- `QTableWidget` como cuadrícula principal
- Barra de fórmulas (`QLineEdit`) que muestra el contenido de la celda activa
- Referencia de celda activa (ej. `B3`) junto a la barra de fórmulas
- Panel con botones para: eliminar celda, eliminar fila, eliminar columna, eliminar rango, y ejecutar agregaciones (SUMA, PROMEDIO, MAX, MIN)
- Consola de salida (`QTextEdit`) para mostrar resultados y errores
- Barra de estado con el total de celdas ocupadas

### `ui/Theme.h`
Solo constantes de color y el QString con el stylesheet QSS. Usa estética **Material Design Dark**:
- Fondo principal `#121212`
- Superficie `#1E1E1E`
- Acento primario `#BB86FC` (morado)
- Acento secundario `#03DAC6` (teal)
- Error `#CF6679`
- Texto primario `#FFFFFF`
- Texto secundario `#B0B0B0`

### `main.cpp`
Solo inicializa `QApplication`, aplica el tema desde `Theme.h` y lanza `MainWindow`.

---

## Complejidad esperada

| Operación | Complejidad |
| :--- | :---: |
| Inserción / Consulta / Eliminación de celda | O(k) |
| Eliminación de fila o columna | O(k · m) |
| Operación sobre rango | O(n · k) |

Donde k = elementos en la fila o columna recorrida.

---

## Al terminar genera un `README.md`

Este archivo es para que cualquier persona del equipo entienda cómo funciona el código. Escríbelo en español. Para cada función, muestra el fragmento de código real del proyecto y debajo explica qué hace, por qué se hizo así y cómo afectan los punteros. Sigue este orden:

1. **Por qué lista enlazada y no arreglo bidimensional** — comparación breve de memoria.
2. **El struct `Node`** — muestra el código y explica cada campo y cada uno de los 4 punteros (`right`, `left`, `up`, `down`).
3. **Cabeceras de fila y columna** — muestra el código y explica cómo se encadenan entre sí.
4. **`insert(row, col, value)`** — muestra el código completo con explicación línea a línea de cada reconexión de puntero. Incluye un diagrama ASCII del antes y después.
5. **`get(row, col)`** — muestra el código y explica el recorrido.
6. **`deleteCell(row, col)`** — muestra el código y explica cómo se reconectan los 4 punteros sin romper la estructura.
7. **`deleteRow(row)` y `deleteCol(col)`** — muestra el código y explica qué pasa con las cabeceras cuando quedan vacías.
8. **`deleteRange(r1, c1, r2, c2)`** — muestra el código y explica el recorrido del rango.
9. **`sum`, `average`, `max`, `min`** — muestra el código y explica cómo se recorren solo los nodos existentes.
10. **Compilación y ejecución** — con qmake y cmake al final.
