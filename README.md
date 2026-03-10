# 🤖 Juego de Adivinanzas: Árbol Lógico con Aprendizaje

Este proyecto es un motor de adivinanzas basado en un **Árbol de Decisión Binario**. El programa intenta adivinar un objeto mediante preguntas de sí/no y, lo más importante, **aprende nuevos conceptos** cuando comete un error.



---

## 🧠 ¿Cómo funciona la "Mente" del Juego?

El juego organiza el conocimiento en una estructura de **nodos**:
1.  **Nodos de Pregunta:** Contienen una pregunta y dos caminos posibles (`si` o `no`).
2.  **Nodos de Adivinanza:** Son las "hojas" del árbol donde el juego intenta decir el nombre del objeto.

### El proceso de aprendizaje
Cuando el juego falla, ejecuta la función `aprender_en_nodo()`. Esto transforma una respuesta simple en una **nueva pregunta**, expandiendo el árbol infinitamente.

---

## 🛠️ Estructura del Código

| Componente | Descripción |
| :--- | :--- |
| **`RUTA_BD`** | Define dónde se guarda el archivo `arbol_juego.json`. |
| **`cargar_arbol()`** | Intenta leer el archivo JSON. Si no existe, usa una base de datos inicial. |
| **`jugar_partida()`** | Recorre el árbol preguntando al usuario hasta llegar a una adivinanza. |
| **`aprender_en_nodo()`** | Solicita al usuario el objeto correcto y una pregunta para diferenciarlo. |
| **`guardar_arbol()`** | Escribe los cambios en el disco duro al cerrar el programa. |

---

## 📂 Formato de Datos (JSON)

El conocimiento se guarda de forma jerárquica. Aquí un ejemplo de cómo se ve tras aprender un nuevo objeto:

```json
{
  "pregunta": "¿Es un animal?",
  "si": {
    "pregunta": "¿Ladra?",
    "si": { "adivinanza": "perro" },
    "no": { "adivinanza": "gato" }
  },
  "no": {
    "adivinanza": "piedra"
  }
}