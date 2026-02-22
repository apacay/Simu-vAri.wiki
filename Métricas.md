# Métricas

## Métricas principales

### Beneficio neto acumulado

Suma de todos los ingresos netos menos costos:

```python
beneficio_acumulado = (
    BENEFICIO_NETO_TRABAJOS
    + BENEFICIO_NETO_PREPAGO
    + BENEFICIO_NETO_SUSCRIPCION
    - COSTOS_DESARROLLO
    - COSTO_MKT
)
```

### Día de equilibrio (T_EQUILIBRIO)

Primer día en que el beneficio acumulado supera cero.

### Mejor trimestre (MEJOR_TRIMESTRE)

Ventana de 120 días con mayor beneficio acumulado.

---

## Métricas financieras

| Métrica | Descripción |
|---------|-------------|
| BENEFICIO_NETO_TRABAJOS | Ingresos de trabajos individuales |
| BENEFICIO_NETO_PREPAGO | Ingresos de bloque prepago |
| BENEFICIO_NETO_SUSCRIPCION | Ingresos de suscripciones |
| COSTOS_DESARROLLO | Costo fijo mensual acumulado |
| COSTO_MKT | Marketing acumulado |
| COSTOS_TECNICOS | Pago a técnicos |
| COSTOS_RESARCIMIENTO | Compensaciones |

---

## Métricas de clientes

| Métrica | Descripción |
|---------|-------------|
| Suscripciones_Totales | Clientes con suscripción activa |
| Prepagos_Totales | Clientes con prepago activo |
| PE_Trabajo_Aislado | Clientes esporádicos |
| PE_con_paquetes | PE con suscripción o prepago |
| Asiduos_* | Clientes recurrentes |
| CE_* | Clientes Cost-Effective no asiduos |
| Disconformes_* | Clientes insatisfechos por segmento |

---

## Métricas de satisfacción

Capturadas semanalmente:

| Métrica | Cálculo |
|---------|---------|
| prepago_satisfechos_pct | (Prepagos - Disconformes_Prepago) / Prepagos × 100 |
| suscripcion_satisfechos_pct | (Suscripciones - Disconformes_Suscripcion) / Suscripciones × 100 |
| general_satisfechos_pct | (Total paquetes - Total disconformes) / Total paquetes × 100 |

---

## Métricas de pérdida

| Categoría | Descripción |
|-----------|-------------|
| suscripcion_no_renovacion | Bajas por no renovación |
| prepago_no_renovacion | Prepagos no renovados |
| prepago_abandono_insatisfecho | Abandonos por insatisfacción |
| trabajo_aislado_insatisfecho | TA insatisfechos |
| calendarizacion_sin_tecnico | Perdidos por falta de técnico |

---

## Métricas de técnicos

| Métrica | Descripción |
|---------|-------------|
| Tecnicos_Dev | Desarrolladores activos |
| Tecnicos_AppsIT | Técnicos Apps/IT activos |
| contrataciones_pendientes | Técnicos por incorporar |
| trabajos_perdidos_por_tipo | Perdidos por APPS/IT/DESARROLLO |

---

## Benchmark: estadísticas agregadas

| Estadística | Descripción |
|--------------|-------------|
| media | Promedio de N corridas |
| std | Desviación estándar |
| min | Valor mínimo |
| p25, p50, p75 | Percentiles |
| max | Valor máximo |
