# Benchmark 10 Años

Benchmark extendido que explora la viabilidad económica de la plataforma bajo 27 configuraciones diferentes, con un horizonte de 10 años (3650 días).

## Resumen

- **Total de escenarios**: 135.000 (27 configs × 5.000 corridas)
- **Horizonte temporal**: 10 años (3.650 días)
- **Variables de control**: AB Testing, Frecuencia de releases, Presupuesto marketing

## Variables de experimento

| Variable | Valores | Descripción |
|----------|---------|-------------|
| **AB Testing** | `0-100`, `100-0`, `50-50` | Formato **Suscripción-Prepago** (ej. `0-100` = 0% suscripción / 100% prepago) |
| **Frecuencia releases (N)** | 7, 30, 90 días | Semanales, Mensuales, Trimestrales |
| **Marketing (M)** | 500, 1500, 2500 | Créditos mensuales |

En los heatmaps (`comparacion_heatmap_beneficio.png`, `equilibrio_por_config.png`) las etiquetas AB aparecen expandidas, por ejemplo `0-100 (100% Prepago)`, `100-0 (100% Suscripción)`, `50-50 (50% Susc, 50% Prepago)`. Tasas de equilibrio menores a 1% se muestran con un decimal (ej. `0.3%`) para no ocultar casos raros.

## Hallazgos clave

### Factor más determinante: Frecuencia de releases

| Frecuencia | Beneficio promedio | Tasa equilibrio | Satisfacción |
|------------|-------------------|-----------------|--------------|
| Semanales (7d) | Pérdida | 0% | 69% |
| Mensuales (30d) | Ganancia moderada | 74-100% | 83% |
| Trimestrales (90d) | Ganancia alta | 90-100% | 84% |

> **Conclusión**: La estabilidad de la plataforma es más importante que el modelo de negocio. Cambiar de semanal a trimestral aporta +3,7M de beneficio promedio.

### Mejor configuración

**50-50 / Trimestrales / MKT 2500**
- Beneficio: +5.116.487 créditos
- Tasa de equilibrio: 100%
- Satisfacción: 83,8%
- Usuarios finales: ~751

### Configuración cost-effective

**50-50 / Trimestrales / MKT 500**
- Beneficio: +241.970 créditos
- Tasa de equilibrio: 90%
- Punto de equilibrio: ~2,3-5,9 años
- Inversión mensual mínima con viabilidad

### Peor configuración

**100-0 / Semanales / MKT 500**
- Beneficio: -1.598.935 créditos
- Tasa de equilibrio: 0%
- Usuarios: 23

## Satisfacción por tipo de cliente

| Tipo de cliente | Releases estables | Releases semanales |
|-----------------|-------------------|-------------------|
| Suscriptores | 96-97% | Variable |
| Prepago | 18-50% | Muy baja |

El modelo híbrido 50-50 maximiza el beneficio al combinar:
- Entrada inicial (prepago)
- Recurrencia (suscripción)

## Casos relevantes (5 años)

Se ejecutaron 3 casos específicos con 1000 corridas:

| Caso | Configuración | Equilibrio | Observación |
|------|---------------|------------|-------------|
| Equilibrio más rápido | 0-100/Trim/MKT2500 | ~1-1,4 años | Mejor para ROI rápido |
| Cost-effective | 50-50/Trim/MKT500 | ~2,3-5,9 años | Menor inversión viable |
| Menos efectivo | 100-0/Sem/MKT500 | No alcanzado | No viable |

## Ejecución

```bash
python run_benchmark_completo.py
```

### Outputs generados

```
benchmark_10_anos/
├── resultados_benchmark.json      # Datos completos (JSON)
├── comparacion_AB.png             # Beneficio por AB Testing
├── comparacion_Releases.png       # Beneficio por frecuencia
├── comparacion_heatmap_*.png      # Heatmaps interactivos
├── equilibrio_por_config.png      # % equilibrio por config
├── mejor_vs_peor_config.png      # Contraste extremos
├── casos_5_anos/                  # Casos relevantes
│   ├── equilibrio_antes/
│   ├── cost_effective/
│   └── menos_efectivo/
├── INFORME_HALLAZGOS_COMPLETO.html # Informe visual
└── ANALISIS_PROFUNDO.md           # Análisis detallado
```

## Recomendaciones

1. **Priorizar releases mensuales o trimestrales** - Semanales destruyen valor
2. **Modelo híbrido 50-50** - Balancea entrada y retención
3. **Marketing moderado (500-2500)** - Retorno marginal decrece por encima
4. **Evitar configuraciones semanales** - 0% probabilidad de éxito
