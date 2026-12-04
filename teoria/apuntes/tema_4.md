# TEMA 4: SMART BETAS Y MODELOS MULTIFACTORIALES

Apuntes propios: conceptos clave y fórmulas del tema.

## Contenido del TEMA 4:

- **4.1**: Análisis de los factores de Fama-French
  - Modelo de Fama-French de 4 factores (MKT, SMB, HML, MOM)
  - Análisis temporal de factores con rolling t-statistics
  - Estabilidad temporal y limitaciones empíricas

- **4.2**: Análisis de fondos de inversión
  - Uso de Style Box para clasificación de fondos
  - Regresiones multifactoriales para descomponer rendimientos
  - Análisis de exposiciones sectoriales e industriales

- **4.3**: Diseño de carteras con factores
  - Aproximación Top-Down para construcción de carteras factor-based
  - Optimización con tracking de exposiciones objetivo
  - Neutralidad a mercado y control de rotación

## Conceptos relacionados:

- Modelos multifactoriales (APT, Fama-French)
- Factores de riesgo (tamaño SMB, valor HML, momentum MOM)
- Smart Betas y Factor-Based Investing
- Análisis de fondos de inversión (Style Box, regresiones multifactoriales)
- Construcción de carteras con exposiciones objetivo a factores
- Optimización con CVXPY para carteras multifactoriales
- Tracking de exposiciones y neutralidad a mercado

## Fórmulas principales:

### Modelo de Fama-French (4 factores):
$$E(r_i) = r_f + \beta_{i,MKT} E(r_m - r_f) + \beta_{i,SMB} E(SMB) + \beta_{i,HML} E(HML) + \beta_{i,MOM} E(MOM)$$

### Momentum 12-2:
$$MOM_{i,t} = \prod_{j=2}^{12}(1+r_{i,t-j})-1$$

### Matriz de características normalizadas:
$$z_{i,k} = \frac{señal_{i,k} - \mu_k}{\sigma_k}$$

### Exposición de cartera a factores:
$$b(w) = X^T w \in \mathbb{R}^K$$

### Tracking de exposiciones:
$$\|X^T w - b^*\|^2_W = (X^T w - b^*)^T W (X^T w - b^*) = \sum_{k=1}^K W_k ((X^T w)_k - b^*_k)^2$$

### Pesos de exposición:
$$W_k = \frac{1}{\sigma^2_k}$$

---

*TEMA 4 completo: Análisis de factores, fondos de inversión y diseño de carteras multifactoriales.*
