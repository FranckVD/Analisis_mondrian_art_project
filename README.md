# El Arte como Datos — Proyecto Mondrian

## Descripción

Este proyecto explora las pinturas del artista neerlandés Piet Mondrian (1920–1940) desde una perspectiva de ciencia de datos. Las características visuales de sus cuadros (rectángulos, líneas, colores) se representan como datos tabulares, lo que permite analizar la evolución de su estilo artístico y detectar posibles falsificaciones.

## Objetivos del proyecto

- Representar cuadros de Mondrian como datos tabulares y visualizarlos con Python.
- Explorar y comparar la complejidad visual entre distintas pinturas.
- Cuantificar la complejidad de cada cuadro contando sus características.
- Analizar cómo cambia la complejidad a lo largo del tiempo.
- Usar análisis de datos para evaluar si una pintura es posiblemente falsa.

## Archivos necesarios

| Archivo | Descripción |
|--------|-------------|
| `mondrian-painting-features.csv` | Características digitalizadas (rectángulos, líneas, colores) de 136 cuadros |
| `mondrian-painting-info.csv` | Información general de cada cuadro (ID, año de creación) |
| `fp26-features.csv` | Características de un cuadro de autoría dudosa atribuido a 1926 |

## Requisitos

- Python 3.x
- pandas
- matplotlib

Instalación de dependencias:

```bash
pip install pandas matplotlib
```

## Estructura del notebook

1. **Carga de datos** — Importar y explorar las características de los cuadros.
2. **Consulta por ID** — Extraer todas las características de un cuadro específico.
3. **Información de cuadros** — Cargar datos con el año de creación de cada pintura.
4. **Visualización** — Dibujar cuadros de Mondrian a partir de los datos usando la función `draw_mondrian()`.
5. **Comparación de complejidad** — Comparar visualmente dos cuadros con distinto nivel de complejidad.
6. **Cuantificación** — Contar el número de características por cuadro usando `groupby()`.
7. **Combinación de datos** — Unir la complejidad con la información temporal de cada cuadro.
8. **Gráfica temporal** — Visualizar cómo cambia la complejidad de las pinturas a lo largo de los años.
9. **Detección de falsificación** — Comparar un cuadro de autoría dudosa con el patrón histórico de Mondrian.

## Resultados principales

- Los cuadros de Mondrian aumentan en complejidad a partir de 1935, lo que refleja un cambio en su estilo artístico.
- Un cuadro atribuido a 1926 presenta una complejidad de 54, muy por encima del rango típico para ese período, lo que sugiere que podría ser una falsificación.

## Extensiones sugeridas

1. **Analizar dimensiones a lo largo del tiempo** — Graficar la longitud, el ancho o el área de cada cuadro frente a su fecha de creación para identificar tendencias.

2. **Rastrear el uso del color azul** — Calcular qué porcentaje del área total de cada cuadro corresponde al color azul y graficarlo a lo largo del tiempo. Repetir el análisis con otros colores (rojo, amarillo, blanco, negro, gris).

## Uso en Google Colab

Si usas Google Colab, descomenta el bloque de código de carga de archivos al inicio del notebook y sube los archivos CSV cuando se solicite.
