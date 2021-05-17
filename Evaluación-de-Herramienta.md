# Evaluación de ResembleJS
### Pros

- No está atada a una herramienta para tomar screenshots.
- Permite configurar para evaluar solo una parte de la imágen, reduciendo el area de evaluación.
- Permite detectar cambios a nivel de pixeles.

### Contras

- No cuenta con un reporte HTML automático.
- Dado la falta de una herramienta visualización, toca al desarrollador crear el reporte.
- Los screenshots a evaluar deben de tener los mismos datos bajo pruebas, eliminando la facilidad de crear escenarios con herramientas aleatorias como faker.
- Hemos vistos casos donde los mismos valores son reportados como cambios.

# Evaluación de BackstopJS
### Pros

- No necesitas crear screenshots previamente.
- Te permite hacer una prueba directamente sobre un URL.
- No es necesario crear un reporte HTML dado que esta herramienta te da uno.
- Puedes cambiar los URL por paths a imagenes.
- Permite configurar el "misMatchThreshold" por cada escenario.

### Contras

- Depende solo de un archivo de configuración.
- Automatizar para generar multiples reportes al mismo tiempo se nos hizo imposible.
- Los reportes dependen de estar cambiando constantemente el archivo backstop.json
-