# Métricas

Métricas de la simulación. Ver [Arquitectura](https://github.com/apacay/Simu-vAri/wiki/Arquitectura#Clasificación-de-variables) para variables de estado y [API](https://github.com/apacay/Simu-vAri/wiki/API#Atributos-del-estado) para acceso programático.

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
| COSTO_MKT | [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario) acumulado |
| COSTOS_TECNICOS | Pago a técnicos |
| COSTOS_RESARCIMIENTO | Compensaciones |

---

## Métricas de clientes

| Métrica | Descripción |
|---------|-------------|
| Suscripciones_Totales | Clientes con suscripción activa |
| Prepagos_Totales | Clientes con prepago activo |
| PE_Trabajo_Aislado | Clientes esporádicos ([TA](https://github.com/apacay/Simu-vAri/wiki/Glosario)) |
| PE_con_paquetes | [PE](https://github.com/apacay/Simu-vAri/wiki/Glosario) con suscripción o prepago |
| Asiduos_* | Clientes recurrentes |
| CE_* | Clientes [CE](https://github.com/apacay/Simu-vAri/wiki/Glosario) no asiduos |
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
| trabajo_aislado_insatisfecho | [TA](https://github.com/apacay/Simu-vAri/wiki/Glosario) insatisfechos |
| calendarizacion_sin_tecnico | Perdidos por falta de técnico |

---

## Métricas de técnicos

| Métrica | Descripción |
|---------|-------------|
| Tecnicos_Dev | [Dev](https://github.com/apacay/Simu-vAri/wiki/Glosario)s activos |
| Tecnicos_AppsIT | Técnicos [Apps/IT](https://github.com/apacay/Simu-vAri/wiki/Glosario) activos |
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

---

## Métricas extendidas (benchmark a largo plazo)

Disponibles en `run_benchmark_completo.py` para análisis profundos:

### Beneficios por período

| Métrica | Descripción |
|---------|-------------|
| beneficio_primeros_6_meses | Beneficio acumulado al mes 6 |
| beneficio_primeros_12_meses | Beneficio acumulado al mes 12 |
| prepago_primeros_6_meses | Ingresos prepago en primeros 6 meses |
| suscripcion_primeros_6_meses | Ingresos suscripción en primeros 6 meses |

### Satisfacción promedio

| Métrica | Descripción |
|---------|-------------|
| satisfaccion_promedio_prepago | % satisfacción prepago promediado semanalmente |
| satisfaccion_promedio_suscripcion | % satisfacción suscripción promediado semanalmente |
| satisfaccion_promedio_general | % satisfacción global promediado semanalmente |

### Desglose de beneficios finales

| Métrica | Descripción |
|---------|-------------|
| beneficio_prepago_final | Beneficio neto acumulado de prepago |
| beneficio_suscripcion_final | Beneficio neto acumulado de suscripción |
| beneficio_trabajos_final | Beneficio neto acumulado de trabajos aislados |
