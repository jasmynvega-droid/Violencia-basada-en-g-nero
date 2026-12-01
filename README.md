# Violencia-basada-en-g-nero# Violencia basada en género

## Descripción del proyecto

Este proyecto analiza la violencia basada en género en los estudiantes de la Universidad Nacional de Loja mediante herramientas estadísticas y la elaboración de un libro en Quarto.

## Requisitos para reproducir el proyecto

- R (versión utilizada durante las pruebas: 4.6.1).
- RStudio.
- Quarto CLI.
- Paquete renv.
- TinyTeX o una distribución de LaTeX para generar el PDF.

## Base de datos

La base de datos debe ubicarse en la siguiente ruta relativa:

`datos/originales/V9_VBG_IES_5_UNL.sav`

El script `scripts/cargar_datos.R` centraliza la lectura y validación de la información utilizada en los capítulos.

El acceso y uso de la base de datos debe contar con la autorización correspondiente, respetando la confidencialidad de los participantes.

## Instrucciones de reproducibilidad

1. Descargar o clonar el repositorio.
2. Abrir el archivo del proyecto `.Rproj` en RStudio.
3. Verificar que la base de datos se encuentre en la carpeta indicada.
4. Restaurar las dependencias ejecutando en la consola de R:

   ```r
   renv::restore()
   ```

5. Verificar el estado de las dependencias:

   ```r
   renv::status()
   ```

6. Desde la pestaña Terminal de RStudio, ubicada en la carpeta principal del proyecto, ejecutar:

   ```bash
   quarto render
   ```

## Resultados

Los capítulos utilizan rutas relativas y procedimientos automatizados para generar los resultados estadísticos, tablas, gráficos y cifras incorporadas en el texto.

Los archivos generados del libro se almacenan en la carpeta `_book`.

## Dependencias

El archivo `renv.lock` registra las versiones de los paquetes de R requeridos por el proyecto, facilitando su reproducción en diferentes computadoras.

## Confidencialidad de la información

No se deben publicar ni distribuir datos restringidos o información que permita identificar a los participantes de la encuesta.
