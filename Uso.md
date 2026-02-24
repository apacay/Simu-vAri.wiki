# Uso

Comandos y parámetros. Ver [API](https://github.com/apacay/Simu-vAri/wiki/API#Simulación-individual) para uso desde código y [Instalación](https://github.com/apacay/Simu-vAri/wiki/Instalación#Requisitos) para requisitos.

## Simulación individual

### Ejecución básica

```bash
python run_simulacion.py --dias 365 --implementaciones 30 --marketing 2000 --ab-suscripcion 0.50
```

### Parámetros

| Parámetro | Corto | Descripción | Default |
|-----------|-------|-------------|---------|
| `--dias` | `-T` | Días a simular | 365 |
| `--implementaciones` | `-N` | Frecuencia de implementaciones (días) | 30 |
| `--marketing` | `-M` | Presupuesto mensual [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario) (500-4500) | 2000 |
| `--ab-suscripcion` | - | Probabilidad cliente nuevo elija suscripción (0.0-1.0) | 0.50 |
| `--silencioso` | `-q` | No imprimir resultados | - |
| `--graficos` | `-g` | Generar gráficos PNG | - |

### Ejemplos

```bash
# Simulación corta
python run_simulacion.py -T 90 -N 14 -M 3000

# A/B testing: 80% suscripción, 20% prepago
python run_simulacion.py --dias 365 --ab-suscripcion 0.80

# Silencioso con gráficos
python run_simulacion.py --dias 365 --marketing 4500 -q -g

# Marketing mínimo
python run_simulacion.py -T 180 -M 500 --graficos
```

---

## Benchmark (múltiples corridas)

### Ejecución básica

```bash
python run_benchmark.py --runs 20 --ab-suscripcion 0.50 --graficos
```

### Parámetros

| Parámetro | Corto | Descripción | Default |
|-----------|-------|-------------|---------|
| `--runs` | `-r` | Número de corridas | 10 |
| `--dias` | `-T` | Días por corrida | 3653 |
| `--implementaciones` | `-N` | Frecuencia implementaciones | 30 |
| `--marketing` | `-M` | Presupuesto [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario) | 2000 |
| `--ab-suscripcion` | - | Probabilidad cliente nuevo elija suscripción (0.0-1.0) | 0.50 |
| `--seed` | `-s` | Semilla para reproducibilidad | - |
| `--graficos` | `-g` | Generar gráficos | - |
| `--output-graficos` | - | Directorio de gráficos | graficos_benchmark |
| `--output-metricas` | - | Archivo JSON con métricas | - |
| `--silencioso` | `-q` | Sin progreso | - |

### Ejemplos

```bash
# 50 corridas con semilla fija
python run_benchmark.py -r 50 -T 365 -s 42 -g

# A/B testing: 70% suscripción
python run_benchmark.py --runs 30 --ab-suscripcion 0.70 --graficos

# Exportar métricas a JSON
python run_benchmark.py --runs 30 --output-metricas resultados.json
```

### Gráficos generados

- `boxplot_beneficio_final.png` - Distribución del beneficio
- `histograma_beneficio_final.png` - Histograma de beneficios
- `histograma_equilibrio.png` - Distribución del día de equilibrio
- `serie_beneficio_acumulado.png` - Serie temporal media±σ
- `metricas_agregadas.png` - Barras con estadísticas
