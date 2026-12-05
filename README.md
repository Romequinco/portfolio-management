<div align="center">

# Optimización de carteras por Sharpe con selección de activos

**Markowitz con selección previa de activos sobre 50 valores y 1.760 días: la mejor cartera concentrada alcanza un Sharpe de 1,07 frente a 0,10 de la equiponderada, dentro de muestra**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![Estado](https://img.shields.io/badge/estado-entregado-2B6CB0)

Máster MIAX · Gestión de carteras · Enero 2026<br>
Óscar Romero Quincoces

[**Informe técnico (PDF)**](comprobaciones/resumen/REPORTE_TECNICO_OPTIMIZACION_CARTERAS.pdf) · [**Comparación multipunto**](notebooks_demostracion/Modulo5_Comparacion_Multipunto.ipynb) · [Resumen completo](comprobaciones/resumen/RESUMEN_COMPLETO_PROYECTO.md) · [Resumen corto](RESUMEN_CORTO_PROYECTO.md)

</div>

> **EN** — Long-only Sharpe-maximising portfolio (≤ 10 % risk-free) on 50 anonymous assets × 1,760 daily returns, built in modular layers: equal weight, Markowitz, diversification frontier, asset selection and multi-point comparison.
> In-sample, a 3-asset selection + optimisation reaches Sharpe 1.07 vs 0.10 for equal weight and 0.04 for the direct 50-asset optimisation.

---

<p align="center"><img src="notebooks_demostracion/outputs/comparacion_multipunto.png" width="100%" alt="Comparación de carteras según el número de activos seleccionados"></p>
<p align="center"><sub>Sharpe, rentabilidad y volatilidad de la cartera optimizada según el número N de activos seleccionados (10 % en renta fija en todas).</sub></p>

## En una frase

> Para un concurso de máximo Sharpe anualizado se construye un pipeline por capas: se mide cuánto riesgo elimina la
> diversificación, se eligen los activos con mejor Sharpe y menos correlación, y se optimizan sus pesos con Markowitz
> (CVXPY). **Pocos activos bien elegidos superan con claridad tanto a la cartera equiponderada como a optimizar los
> 50 a la vez.**

## Resultados

Datos de entrenamiento del concurso: 50 activos anónimos, 1.760 días de retornos (`data/prod_long_sharpe_u50_…`),
tipo libre de riesgo del 2 % anual. Restricciones: solo largos, pesos que suman 1 y renta fija ≤ 10 %. Todo es
**dentro de muestra**: las carteras se optimizan y se evalúan sobre el mismo histórico.

| Estrategia | Sharpe | Rentabilidad | Volatilidad | Activos |
|---|---:|---:|---:|---:|
| Equiponderada 1/N (referencia) | 0,103 | 3,25 % | 12,06 % | 50 |
| Optimización directa sobre 50 activos | 0,042 | 2,40 % | 9,42 % | 45 con peso > 1 % |
| Selección N = 6 + optimización | 0,922 | 11,02 % | 9,78 % | 6 |
| Selección N = 5 + optimización | 1,046 | 12,10 % | 9,66 % | 5 |
| **Selección N = 3 + optimización** | **1,074** | **12,47 %** | **9,75 %** | 3 |

<table>
<tr>
<td width="50%"><img src="notebooks_demostracion/outputs/modulo2_diversificacion.png" alt="Frontera de diversificación y descomposición del riesgo"><br><sub><b>Diversificación.</b> Volatilidad media de carteras equiponderadas aleatorias según N y descomposición en riesgo específico y sistemático (límite del 11,83 %).</sub></td>
<td width="50%"><img src="notebooks_demostracion/outputs/modulo2_frontera.png" alt="Frontera eficiente de Markowitz"><br><sub><b>Frontera eficiente.</b> Frontera de Markowitz sobre los 50 activos con el punto de máximo Sharpe (1,162).</sub></td>
</tr>
</table>

**Claves**

- La diversificación se agota pronto: la volatilidad media pasa del 17,99 % con 2 activos al 12,18 % con 50, y la
  reducción marginal cae por debajo del 2 % hacia N = 6.
- Seleccionar activos por `0,7·Sharpe + 0,3·(1 − correlación media)` y optimizar después multiplica el Sharpe frente
  a la equiponderada (0,103 → 1,074 con N = 3).
- El informe técnico elige como cartera final **N = 4 + 10 % de renta fija**, algo más diversificada que N = 3, para
  resistir un posible periodo bajista en el que suben las correlaciones. El Sharpe de 1,074 que el informe atribuye
  a esa cartera coincide con el de N = 3 en el notebook multipunto, que no evalúa N = 4.
- Con tan pocos activos el resultado depende mucho de la muestra: el análisis por ventanas del módulo 3 da Sharpes
  muy distintos según el periodo (1,79 con 252 días, −0,01 con 504).

Proyecto académico: los resultados son históricos y dentro de muestra, y no constituyen una recomendación de inversión.

## Cómo funciona

```mermaid
flowchart LR
    A["1 · Datos<br/>1.760 días × 50 activos,<br/>μ y Σ anualizados"] --> B["2 · Diversificación<br/>Monte Carlo por N,<br/>N óptimo"]
    B --> C["4 · Selección<br/>Sharpe + decorrelación"]
    C --> D["3 · Markowitz<br/>máximo Sharpe con CVXPY,<br/>RF ≤ 10 %"]
    D --> E["5 · Multipunto<br/>N = 3…50,<br/>comparación"]
    E --> F["Vector final<br/>50 pesos + RF"]
```

1. **Datos (`src/1datos.py`):** carga y valida los retornos, calcula estadísticas por activo, correlaciones y el vector
   μ y la matriz Σ anualizados.
2. **Equiponderada y diversificación (`src/2equiponderada_diversificacion.py`):** descompone el riesgo de la cartera
   1/N en específico y sistemático y simula 100 carteras aleatorias para cada N.
3. **Markowitz (`src/3markowitz.py`):** media-varianza con distintos λ, máximo Sharpe reformulado como problema
   convexo, frontera eficiente y sensibilidad por ventanas temporales.
4. **Selección de activos (`src/4seleccion_activos.py`):** ordena por score combinado de Sharpe y decorrelación,
   optimiza el subconjunto y reconstruye el vector de 50 posiciones.
5. **Análisis multipunto (`src/5analisis_multipunto.py`):** detecta puntos de interés en la frontera de
   diversificación (mínimos locales, cambios de pendiente) y optimiza una cartera para cada N.

**Competición del sábado.** La carpeta `competicion sabado/` reúne el trabajo de la prueba en clase con un segundo
dataset de 60 activos (`data/prod_long_sharpe_u60_…`): betas frente al índice, número óptimo de activos (N = 8),
carteras por estilo (mercado, tecnológica agresiva, *growth* + *momentum*), estrategia *bull market*, cartera
multifactorial paramétrica y optimización por *tracking error*. Los vectores de pesos resultantes están en sus CSV.

## Reproducir

```bash
pip install -r requirements.txt
jupyter lab notebooks_demostracion/
```

- Los notebooks de `notebooks_demostracion/` están ejecutados; para relanzarlos, en orden del módulo 1 al 5. Las
  figuras se guardan en `notebooks_demostracion/outputs/`.
- Los módulos empiezan por número, así que se importan con `importlib`:

```python
import importlib, sys
sys.path.append('src')
datos = importlib.import_module('1datos')
markowitz = importlib.import_module('3markowitz')

retornos = datos.cargar_retornos('data/prod_long_sharpe_u50_20260116_v5_train_dataset.csv')
preparador = datos.PreparadorDatos(retornos, rf_anual=0.02)
preparador.calcular_estadisticas()
mu, Sigma, rf = preparador.obtener_estadisticas()
cartera = markowitz.optimizar_sharpe_maximo(mu, Sigma, rf)
```

- El informe técnico se genera con `comprobaciones/resumen/generar_pdf.py` a partir del HTML.

## Estructura

```
portfolio-management/
├── src/
│   ├── 1datos.py                          # carga, estadísticas, μ y Σ
│   ├── 2equiponderada_diversificacion.py  # cartera 1/N y frontera de diversificación
│   ├── 3markowitz.py                      # media-varianza, máximo Sharpe, frontera eficiente
│   ├── 4seleccion_activos.py              # selección por Sharpe y decorrelación + optimización
│   ├── 5analisis_multipunto.py            # comparación de carteras para varios N
│   ├── README.md                          # guía rápida de los módulos
│   └── README_MODULOS.md                  # documentación completa de los módulos
├── notebooks_demostracion/                # un notebook por módulo + outputs/ con figuras y pesos
├── competicion sabado/                    # prueba en clase con 60 activos: código, notebooks y pesos
├── comprobaciones/                        # documentación por módulo (procesos, teoría, revisión)
│   └── resumen/                           # resumen completo e informe técnico (HTML y PDF)
├── data/                                  # datasets U50 (CSV) y U60 (CSV y XLSX)
├── teoria/                                # apuntes propios por tema y resumen del curso
├── RESUMEN_CORTO_PROYECTO.md              # resumen ejecutivo con diagrama
├── requirements.txt
└── LICENSE
```

## Créditos y licencia

Óscar Romero Quincoces. Enunciado y datos del concurso facilitados por el máster MIAX. Licencia MIT.

<details>
<summary>Notas de la entrega</summary>

**Objetivo del proyecto.** Optimización de carteras para competición, con el objetivo de maximizar el Sharpe Ratio
anualizado. El resultado que se entrega es un vector de 50 pesos (uno por activo) más el peso en renta fija (≤ 10 %).

**Módulos (descripción original).**

1. **1datos**: carga, exploración y preparación de datos (1.760 días × 50 activos)
2. **2equiponderada_diversificacion**: análisis de carteras equiponderadas y diversificación
3. **3markowitz**: optimización clásica de Markowitz (máximo Sharpe Ratio)
4. **4seleccion_activos**: selección óptima de activos basada en diversificación y Sharpe
5. **5analisis_multipunto**: análisis comparativo de múltiples puntos en la frontera
6. **validacion**: validación de restricciones, cálculo de métricas y exportación final. Este módulo quedó pendiente:
   `src/validacion.py` no está en el repositorio y `notebooks_demostracion/Modulo8_Validacion.ipynb` solo contiene
   el esquema de las secciones previstas. Tampoco existe `src/importar_modulos.py`, que citaba la versión anterior
   de este README.

**Módulos explorados y no integrados (según el informe).** CAPM (betas y alfas), memoria de precios
(autocorrelación y *momentum*) y modelos factoriales (Fama-French, APT), por falta de tiempo y de datos de factores.

**Documentación.** Documentación completa en `src/README_MODULOS.md`, guía rápida en `src/README.md`, resumen
completo en `comprobaciones/resumen/RESUMEN_COMPLETO_PROYECTO.md`, resumen ejecutivo en `RESUMEN_CORTO_PROYECTO.md`,
apuntes de teoría en `teoria/resumen/Notebook_Ejecutivo_Resumen_Completo.ipynb` y `teoria/apuntes/`, y
comprobaciones detalladas por módulo en `comprobaciones/`.

**Selección paramétrica de datos.** `notebooks_demostracion/Ejemplo_Seleccion_Datos.ipynb` muestra cómo cambiar
entre el dataset U50 (16 de enero de 2026) y el U60 con `competicion sabado/codigo/config_datos.py`.

</details>
