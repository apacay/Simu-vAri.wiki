# Uso

Comandos y parámetros. Ver [API](https://github.com/apacay/Simu-vAri/wiki/API#Simulación-individual) para uso desde código y [Instalación](https://github.com/apacay/Simu-vAri/wiki/Instalación#Requisitos) para requisitos.

## Simulación individual

### Ejecución básica

```bash
python run_simulacion.py --dias 365 --implementaciones 30 --marketing 2000
```

### Parámetros

| Parámetro | Corto | Descripción | Default |
|-----------|-------|-------------|---------|
| `--dias` | `-T` | Días a simular | 365 |
| `--implementaciones` | `-N` | Frecuencia de implementaciones (días) | 30 |
| `--marketing` | `-M` | Presupuesto mensual [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario) (500-4500) | 2000 |
| `--silencioso` | `-q` | No imprimir resultados | - |
| `--graficos` | `-g` | Generar gráficos PNG | - |

### Ejemplos

```bash
# Simulación corta
python run_simulacion.py -T 90 -N 14 -M 3000

# Silencioso con gráficos
python run_simulacion.py --dias 365 --marketing 4500 -q -g

# Marketing mínimo
python run_simulacion.py -T 180 -M 500 --graficos
```

---

## Benchmark (múltiples corridas)

### Ejecución básica

```bash
python run_benchmark.py --runs 20 --graficos
```

### Parámetros

| Parámetro | Corto | Descripción | Default |
|-----------|-------|-------------|---------|
| `--runs` | `-r` | Número de corridas | 10 |
| `--dias` | `-T` | Días por corrida | 3653 |
| `--implementaciones` | `-N` | Frecuencia implementaciones | 30 |
| `--marketing` | `-M` | Presupuesto [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario) | 2000 |
| `--seed` | `-s` | Semilla para reproducibilidad | - |
| `--graficos` | `-g` | Generar gráficos | - |
| `--output-graficos` | - | Directorio de gráficos | graficos_benchmark |
| `--output-metricas` | - | Archivo JSON con métricas | - |
| `--silencioso` | `-q` | Sin progreso | - |

### Ejemplos

```bash
# 50 corridas con semilla fija
python run_benchmark.py -r 50 -T 365 -s 42 -g

# Exportar métricas a JSON
python run_benchmark.py --runs 30 --output-metricas resultados.json
```

### Gráficos generados

- `boxplot_beneficio_final.png` - Distribución del beneficio
- `histograma_beneficio_final.png` - Histograma de beneficios
- `histograma_equilibrio.png` - Distribución del día de equilibrio
- `serie_beneficio_acumulado.png` - Serie temporal media±σ
- `metricas_agregadas.png` - Barras con estadísticas

---

## Benchmark completo (10 años)

Explora 27 configuraciones con 5000 corridas cada una. Ver [Benchmark-10-Años](https://github.com/apacay/Simu-vAri/wiki/Benchmark-10-Años) para detalles.

### Ejecución

```bash
python run_benchmark_completo.py
```

Genera:
- `benchmark_10_anos/resultados_benchmark.json` - Métricas completas
- `benchmark_10_anos/comparacion_*.png` - Gráficos comparativos
- `benchmark_10_anos/INFORME_HALLAZGOS_COMPLETO.html` - Informe visual

### Configuraciones probadas

| Variable | Valores |
|----------|---------|
| AB Testing (Suscripción/Prepago) | 0-100, 50-50, 100-0 |
| Frecuencia releases | Semanales (7d), Mensuales (30d), Trimestrales (90d) |
| Marketing mensual | 500, 1500, 2500 créditos |

---

## Benchmark casos relevantes

3 configuraciones específicas con 1000 corridas y horizonte 5-6 años.

```bash
python run_benchmark_casos_relevantes.py
```

Casos:
- **Equilibrio más rápido**: 0-100 / Trimestrales / MKT 2500
- **Cost-effective**: 50-50 / Trimestrales / MKT 500
- **Menos efectivo**: 100-0 / Semanales / MKT 500

---

## Benchmark caso extremo

Marketing muy alto (10.000 créditos/mes) como cota superior teórica.

```bash
python run_benchmark_caso_extremo.py
```

---

## Presentación

Generar presentación HTML autocontenida (imágenes embebidas en base64):

```bash
python generar_presentacion_v3.py
# Output: presentacion_v3_share/index.html
```

Exportar a PDF:

```bash
python generar_pdf_v3.py
# Output: presentacion_saas_v3.pdf
# Requiere: pip install playwright && playwright install chromium
```
