# Laboratorio Interactivo de Análisis Numérico

Proyecto web educativo desarrollado para la asignatura **Análisis Numérico** del programa de **Ingeniería de Sistemas** de la **Universidad Simón Bolívar, sede Cúcuta**.

El laboratorio permite trabajar métodos numéricos mediante actividades interactivas con entrada de datos, procedimiento paso a paso, tablas de iteración, visualización gráfica e interpretación de resultados.

## Módulos incluidos

1. Interpolación de Lagrange.
2. Interpolación lineal y error porcentual.
3. Método de falsa posición.
4. Aproximación polinomial por mínimos cuadrados.
5. Regresión lineal con coeficiente de correlación y determinación.
6. Acerca de: información del docente, estudiante, asignatura, carrera, universidad y propósito del proyecto.

## Propósito académico

La web fue creada como un recurso de apoyo para fortalecer la comprensión de los métodos numéricos vistos en clase. Su objetivo es permitir que el estudiante observe el desarrollo completo de cada procedimiento, desde los datos iniciales hasta la obtención e interpretación del resultado final.

## Cómo usar

1. Abrir el archivo `index.html` en un navegador web moderno.
2. Seleccionar el módulo que se desea trabajar desde el menú principal.
3. Ingresar o modificar los datos de entrada.
4. Ejecutar el cálculo correspondiente.
5. Revisar el procedimiento, las tablas, la gráfica y la interpretación del resultado.

También puede ejecutarse mediante un servidor local con:

```bash
python -m http.server 8000
```

Luego se abre en el navegador:

```text
http://localhost:8000
```

## Archivos principales

- `index.html`: estructura de la página y contenido de los módulos.
- `styles.css`: estilos visuales, diseño responsivo y presentación de tarjetas, formularios y resultados.
- `app.js`: lógica de navegación, cálculos numéricos, validaciones, tablas, fórmulas y gráficas.
- `resource/`: carpeta de imágenes y documentos de apoyo.

## Nota técnica

La web utiliza MathJax desde CDN para renderizar fórmulas matemáticas. Si se abre sin conexión a internet, las fórmulas pueden mostrarse en formato LaTeX plano.
