# Ordenamiento con memoria limitada (PagedArray)

Tarea del curso Algoritmos y Estructuras de Datos II, Instituto Tecnológico de Costa Rica. El programa ordena archivos grandes de enteros como si la computadora tuviera muy poca memoria.

## Cómo funciona

- `PagedArray` se usa como un arreglo normal, pero solo mantiene en memoria 6 páginas de 256 enteros.
- Cuando necesita otra página, saca la menos usada recientemente (LRU). Si esa página fue modificada, la escribe antes a disco.
- Ordena con QuickSort e Insertion Sort directamente sobre el `PagedArray`.
- Convierte el archivo de texto a binario para trabajar y lo devuelve a texto al terminar.
- `test.cpp` tiene las pruebas unitarias con GoogleTest.
- Los archivos de entrada de prueba van de 1 KB a 36 KB (`1KB.txt` … `36KB.txt`).

## Cómo compilarlo

```
cmake -B build
cmake --build build
./build/runUnitTest
```

## Equipo

Ismael473 y Randall-BL.
