# 🤖 AI-Algorithms

> Algoritmos y estructuras de datos en Python con enfoque en Inteligencia Artificial

## 📋 Descripción

Repositorio dedicado a la implementación de **algoritmos clásicos** y **estructuras de datos** fundamentales en Python. Cada implementación está optimizada, documentada y lista para producción.

Perfecto para:
- 📚 Aprender fundamentos de CS
- 🎓 Prepararse para entrevistas técnicas
- 🚀 Referencia rápida de implementaciones
- 🔬 Proyectos de IA y Machine Learning

## 🎯 Contenido Principal

```
AI-Algorithms/
├── algorithms/
│   ├── sorting/          # Algoritmos de ordenamiento
│   ├── searching/        # Búsqueda y búsqueda binaria
│   ├── dynamic_programming/  # Programación dinámica
│   ├── graph/            # Algoritmos de grafos
│   └── greedy/           # Algoritmos voraces
├── data_structures/
│   ├── arrays/
│   ├── linked_lists/
│   ├── stacks/
│   ├── queues/
│   ├── trees/
│   ├── heaps/
│   └── hash_tables/
├── ai_ml/
│   ├── search_algorithms/    # BFS, DFS, A*
│   ├── optimization/         # Algoritmos de optimización
│   └── ml_algorithms/        # Basics de ML
├── tests/
├── docs/
└── examples/
```

## 🚀 Características

- ✅ Implementaciones optimizadas
- ✅ Complejidad de tiempo y espacio documentada
- ✅ Ejemplos de uso detallados
- ✅ Casos de prueba incluidos
- ✅ Código limpio y PEP 8 compliant
- ✅ Documentación exhaustiva

## 📦 Instalación

```bash
git clone https://github.com/DanAle910/AI-Algorithms.git
cd AI-Algorithms
pip install -r requirements.txt
```

## 💡 Ejemplo de Uso

```python
from algorithms.sorting import quick_sort
from data_structures.trees import BinarySearchTree

# Ordenamiento rápido
arr = [64, 34, 25, 12, 22, 11, 90]
sorted_arr = quick_sort(arr)
print(sorted_arr)  # [11, 12, 22, 25, 34, 64, 90]

# Árbol binario de búsqueda
bst = BinarySearchTree()
for val in [50, 30, 70, 20, 40, 60, 80]:
    bst.insert(val)
```

## 📊 Complejidad de Algoritmos

| Algoritmo | Mejor Caso | Promedio | Peor Caso | Espacio |
|-----------|-----------|----------|----------|----------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Binary Search | O(1) | O(log n) | O(log n) | O(1) |

## 📚 Documentación

- [Guía de Algoritmos](docs/ALGORITHMS.md)
- [Estructuras de Datos](docs/DATA_STRUCTURES.md)
- [Patrones de Diseño](docs/PATTERNS.md)
- [Contribuir](CONTRIBUTING.md)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/amazing-algorithm`)
3. Commit tus cambios (`git commit -m 'Add amazing algorithm'`)
4. Push a la rama (`git push origin feature/amazing-algorithm`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la licencia [MIT](LICENSE)

## 📞 Contacto

- **GitHub:** [@DanAle910](https://github.com/DanAle910)
- **Email:** contacto@example.com

---

⭐ Si te fue útil, ¡no olvides dejar una estrella!