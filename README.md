# CEL-001 · Procesamiento reproducible

Publicado en el **Boletín Técnico N.° 1 del Colegio de Economistas de Lima** (2026). El artículo comienza en la página 22 del PDF. [Consultar el boletín en el Observatorio Económico del CEL](https://www.cel.org.pe/observatorioeconomicocel).

**Ejecución presupuestaria de una muestra operativa de inversiones hospitalarias públicas en el Perú, 2021–2025**

Jeancarlo Geldres Vásquez
Economista – Universidad ESAN
Colegio de Economistas de Lima
Colegiatura CEL N.° 11039

Este repositorio contiene el notebook que procesa los archivos originales del MEF (conjunto «Seguimiento de Proyectos de Inversión», Plataforma Nacional de Datos Abiertos) y el libro Excel de respaldo metodológico del estudio. Las bases originales no se incluyen por su tamaño (alrededor de 300 MB cada una).

## Contenido

| Archivo | Descripción |
|---|---|
| `CEL001_Procesamiento_Reproducible_FINAL.ipynb` | Notebook de procesamiento: lectura, reglas de identificación S1–S5 y exclusión X1–X3, clasificación, resultados, controles, sensibilidad, contraste de cierre, exportación y figura. |
| `CEL001_Respaldo_Metodologico_2021-2025.xlsx` | Respaldo estático del estudio (17 hojas). **No se regenera íntegramente mediante el notebook.** |
| `manifiesto_fuentes.csv` | Nombres, tamaños y SHA-256 originales de los archivos fuente, extraídos sin cambios de la hoja «Fuentes» del Excel. |
| `requirements.txt` | Dependencias de Python. |
| `data/` | Carpeta donde se colocan los CSV del MEF (no se versionan). |

## Instalación

```bash
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Las dependencias no tienen versiones fijadas porque el entorno de la ejecución original no está documentado; los metadatos del notebook solo registran la versión de Python del kernel.

## Insumos

Coloque los archivos en `data/` (o en la carpeta indicada por `CEL001_DATA`). El notebook busca cada año con el patrón `{año}-Seguimiento-PI*.csv`, se detiene si falta alguno de los obligatorios y rechaza más de una coincidencia para un mismo año.

### Obligatorios (2021–2025)

| Año | Nombre original | Bytes |
|---|---|---|
| 2021 | `2021-Seguimiento-PI__1_.csv` | 291 757 115 |
| 2022 | `2022-Seguimiento-PI__1_.csv` | 310 630 209 |
| 2023 | `2023-Seguimiento-PI__1_.csv` | 308 672 223 |
| 2024 | `2024-Seguimiento-PI__1_.csv` | 333 192 635 |
| 2025 | `2025-Seguimiento-PI__1_.csv` | 327 819 052 |

### Opcionales

| Insumo | Patrón | Ubicación | Uso | Si falta |
|---|---|---|---|---|
| CSV de 2026 | `2026-Seguimiento-PI*.csv` (original: `2026-Seguimiento-PI.csv`, 326 874 892 bytes) | `CEL001_DATA` o `CEL001_AUX` | Solo contraste de cierre de los registros de 2025; no forma parte del análisis. | Se omiten la verificación de su huella y el contraste de cierre de 2025 (fila 2025 de `contraste_cierre.csv`). |
| Muestra histórica 10H | `*CEL001_muestra_operativa_10H*.csv` | `CEL001_AUX` | Sensibilidad frente a la versión anterior (572 CUI). | Se omiten la fila «Versión anterior del notebook (572 CUI)» de `sensibilidad.csv`, la conciliación de S/ 4 071 824 y la prueba de regresión de los 8 CUI excluidos. |

La muestra 10H no figura en la hoja «Fuentes» del Excel, por lo que su huella no se verifica.

Los SHA-256 completos están en `manifiesto_fuentes.csv`.

### Variables de entorno

| Variable | Valor predeterminado | Función |
|---|---|---|
| `CEL001_DATA` | `data` | Carpeta de los CSV del MEF. |
| `CEL001_AUX` | igual a `CEL001_DATA` | Carpeta de los insumos auxiliares (2026 y muestra 10H). |
| `CEL001_OUT` | `salidas_CEL001` | Carpeta de salidas. |

## Ejecución

Desde la raíz del repositorio (el notebook lee `manifiesto_fuentes.csv` con ruta relativa):

```bash
jupyter nbconvert --to notebook --execute CEL001_Procesamiento_Reproducible_FINAL.ipynb \
  --output CEL001_ejecutado.ipynb --ExecutePreprocessor.timeout=-1
```

Con otras carpetas:

```bash
CEL001_DATA=/ruta/a/csv CEL001_OUT=/ruta/a/salidas jupyter nbconvert --to notebook --execute \
  CEL001_Procesamiento_Reproducible_FINAL.ipynb --output CEL001_ejecutado.ipynb --ExecutePreprocessor.timeout=-1
```

## Verificaciones automáticas

1. **Identidad de las fuentes.** Se calcula el tamaño y el SHA-256 de cada archivo usado y se compara con `manifiesto_fuentes.csv`. Si alguno difiere, se emite una advertencia visible («ADVERTENCIA: los archivos de … difieren del manifiesto original») y la ejecución continúa; los resultados pueden entonces no coincidir con los publicados. Un nombre distinto con contenido idéntico se informa, pero no se considera diferencia.
2. **Controles de integridad** del notebook original (claves repetidas, importes negativos, devengado mayor que el PIM, conservación de totales).
3. **Controles de regresión.** Comparan los resultados con las cifras publicadas y detienen la ejecución si alguno no coincide. No modifican reglas ni resultados. Las tasas se comparan redondeadas a dos decimales.

| Control | Valor esperado |
|---|---|
| Universo 2021–2025 | 164 192 CUI |
| CUI con señal hospitalaria | 1078 |
| Muestra operativa | 1043 CUI |
| Panel constante | 82 CUI |
| Observaciones CUI-año de la muestra | 2068 |

| Año | CUI con registro | Ejecución de la muestra (%) | Ejecución del panel (%) |
|---|---|---|---|
| 2021 | 439 | 61,11 | 56,49 |
| 2022 | 366 | 75,84 | 80,94 |
| 2023 | 418 | 89,03 | 92,38 |
| 2024 | 445 | 94,63 | 95,67 |
| 2025 | 400 | 97,33 | 98,59 |

Fuente: elaboración propia a partir de información del Ministerio de Economía y Finanzas.

## Salidas

El notebook genera en `CEL001_OUT`:

- CSV: `decisiones_CUI.csv`, `panel_CUI_anio_muestra.csv`, `resultados_anuales.csv`, `panel_constante.csv`, `controles.csv`, `sensibilidad.csv`, `contraste_cierre.csv`, `inventario_fuentes.csv`.
- `resumen.json`, con muestra, panel, CUI de mayor PIM y tasas de ejecución.
- `figura1.png` (Figura 1).

El libro `CEL001_Respaldo_Metodologico_2021-2025.xlsx` se conserva como respaldo estático. Varias de sus hojas (por ejemplo «Procedencia», «Cobertura_tipologia», «Verificaciones_documentales» o el formato de presentación) no las produce este notebook, por lo que no debe esperarse que la ejecución lo regenere íntegramente.

## Estado de la validación

En esta preparación no se dispuso de los CSV originales del MEF, por lo que **no se validó la ejecución completa del notebook con los datos reales**. Las salidas guardadas en el notebook corresponden a la ejecución original. Solo se comprobó, con datos sintéticos, que las verificaciones añadidas (archivos faltantes, coincidencias múltiples, manifiesto, regresión y avisos de pruebas omitidas) funcionan.

## Licencia

Pendiente de definición por el autor.
