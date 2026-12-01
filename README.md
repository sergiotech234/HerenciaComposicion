# Herencia y composición

## Descripción
Ejercicio de Java para identificar y aplicar relaciones de herencia («es un») y composición («tiene un») entre clases.

## Funcionamiento
Se analizan las relaciones entre:
- Gato y Animal: herencia.
- Biblioteca y Libro: composición.
- Gerente y Empleado: herencia.
- Bicicleta y Rueda: composición.
- Estudiante y Asignatura: composición.

Cada relación se justifica mediante un comentario en el código.

## Composiciones implementadas
- `Bicicleta` contiene una marca y dos objetos `Rueda`, uno delantero y otro trasero. `Rueda` valida que su diámetro sea mayor que 0.
- `Biblioteca` contiene un array de 5 objetos `Libro`. El método `agregarLibro()` devuelve `false` cuando no quedan espacios y `mostrarLibros()` muestra los libros almacenados.

## Prueba
La clase `Main` crea una bicicleta y una biblioteca. Se añaden seis libros para comprobar que el sexto no puede almacenarse porque el array está lleno.

## Conceptos importantes
Herencia, composición, encapsulamiento, arrays de objetos y validación de datos.

## Conclusión
El ejercicio permite diferenciar cuándo utilizar herencia y cuándo composición, además de practicar la creación y gestión de objetos relacionados.
