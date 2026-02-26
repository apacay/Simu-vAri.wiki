# API

Uso programático de la simulación. Ver [Uso](https://github.com/apacay/Simu-vAri/wiki/Uso#Simulación-individual) para la línea de comandos y [Métricas](https://github.com/apacay/Simu-vAri/wiki/Métricas#Métricas-principales) para las variables de resultado.

## Simulación individual

```python
from simulacion.principal import ejecutar_simulacion

# Ejecutar simulación
estado = ejecutar_simulacion(
    T_FINAL=365,                # Días a simular
    N=30,                       # Frecuencia implementaciones
    M=2000,                     # Presupuesto marketing mensual
    prob_suscripcion_nuevo=0.50, # A/B: prob. cliente nuevo elija suscripción
    verbose=True                # Imprimir resultados
)

# Acceder a resultados
print(f"Beneficio neto: {estado.BENEFICIO_NETO_TRABAJOS:.2f}")
print(f"Día equilibrio: {estado.T_EQUILIBRIO}")
print(f"Mejor trimestre: {estado.MEJOR_TRIMESTRE.beneficio:.2f}")
```

### Atributos del estado

```python
# Beneficios
estado.BENEFICIO_NETO_TRABAJOS
estado.BENEFICIO_NETO_PREPAGO
estado.BENEFICIO_NETO_SUSCRIPCION

# Costos
estado.COSTOS_DESARROLLO
estado.COSTO_MKT
estado.COSTOS_TECNICOS

# Clientes ([PE](https://github.com/apacay/Simu-vAri/wiki/Glosario), [CE](https://github.com/apacay/Simu-vAri/wiki/Glosario), [TA](https://github.com/apacay/Simu-vAri/wiki/Glosario))
estado.Suscripciones_Totales
estado.Prepagos_Totales
estado.PE_Trabajo_Aislado
estado.Asiduos_Suscripcion
estado.Asiduos_Prepago

# Técnicos ([Dev](https://github.com/apacay/Simu-vAri/wiki/Glosario), [Apps/IT](https://github.com/apacay/Simu-vAri/wiki/Glosario))
estado.Tecnicos_Dev
estado.Tecnicos_AppsIT

# Resultados
estado.T_EQUILIBRIO           # int o None
estado.MEJOR_TRIMESTRE        # MejorTrimestre(inicio, fin, beneficio)
estado.metricas_semanales     # Lista de dicts con métricas
```

---

## Benchmark

```python
from simulacion.benchmark import (
    ejecutar_benchmark,
    agregar_metricas,
    generar_graficos_benchmark
)

# Ejecutar N corridas
resultados = ejecutar_benchmark(
    n_runs=20,
    T_FINAL=365,
    N=30,
    M=2000,
    prob_suscripcion_nuevo=0.50,  # A/B: prob. cliente nuevo elija suscripción
    seed=42        # Opcional, para reproducibilidad
)

# Agregar métricas
agregado = agregar_metricas(resultados)

# Acceder a estadísticas
stats = agregado["estadisticas"]
print(f"Beneficio final - media: {stats['beneficio_final']['media']:.2f}")
print(f"Beneficio final - std: {stats['beneficio_final']['std']:.2f}")

# Generar gráficos
generar_graficos_benchmark(agregado, output_dir="graficos_benchmark")
```

### Estructura de resultados

```python
resultados = [
    {"beneficio_final": 12345.67, "t_equilibrio": 120, ...},
    {"beneficio_final": 11234.56, "t_equilibrio": 115, ...},
    # ... n_runs veces
]
```

### Estructura de agregado

```python
agregado = {
    "estadisticas": {
        "beneficio_final": {"media": ..., "std": ..., "min": ..., "max": ..., "p25": ..., "p50": ..., "p75": ...},
        "t_equilibrio": {...},
        # Métricas extendidas (disponibles con run_benchmark_completo.py)
        "beneficio_primeros_6_meses": {...},
        "beneficio_primeros_12_meses": {...},
        "prepago_primeros_6_meses": {...},
        "suscripcion_primeros_6_meses": {...},
        "satisfaccion_promedio_prepago": {...},
        "satisfaccion_promedio_suscripcion": {...},
        "satisfaccion_promedio_general": {...},
        # ...
    },
    "distribuciones": {
        "beneficio_final": [12345.67, 11234.56, ...],
        "t_equilibrio": [120, 115, ...],
        # ...
    }
}
```

---

## Gráficos de una corrida

```python
from simulacion.graficos import generar_graficos

# Después de ejecutar_simulacion()
generar_graficos(estado.metricas_semanales, output_dir="graficos")
```

---

## Funciones de distribución

```python
from simulacion import config as cfg

# Distribuciones
cfg.poisson(lam=10)                    # Poisson
cfg.binomial(n=10, p=0.5)              # Binomial
cfg.binomial_negativa(r=5, p=0.2)      # Binomial negativa
cfg.normal_truncada(media=15, std=35, min_val=0, max_val=120)
cfg.prob_efectiva_beta(media=0.5, concentracion=10)
cfg.dirichlet_3(alpha1, alpha2, alpha3)  # Devuelve (p1, p2, p3) que suman 1

# Utilidades
cfg.generar_inter_arribo(lambda_per_minuto=0.1)
cfg.lambda_por_minuto_en_hora(tdn=20, hora=2)
cfg.duracion_desarrollo_horas()
```
