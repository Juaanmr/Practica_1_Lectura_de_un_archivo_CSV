# Notas medias desde un fichero

Programa en Java que lee las notas de unos alumnos en un fichero de texto y calcula la media de cada uno. Es una práctica de Acceso a Datos, de 2.º de DAM (octubre de 2023).

## Qué hace

Lee `archivos/alumnosNotas.txt` línea a línea. Cada línea lleva un nombre y tres notas, separados por dos puntos:

```
pepe:5:4:8
ana:6:7:8
```

Escribe en pantalla la media de cada alumno y se salta las líneas que no tienen esos cuatro datos.

## Cómo probarlo

Abre la carpeta `GenerarArchivoNotasMedias` en NetBeans y ejecuta el proyecto. Está hecho con Java 17. Cambia las notas del fichero para ver otros resultados.

## Qué se puede mejorar

- Si una nota no es un número, el programa termina sin avisar: el error se captura, pero no se muestra.
- El nombre promete un fichero con las medias y, por ahora, solo salen en pantalla.
