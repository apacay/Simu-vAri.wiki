# Simulación de Plataforma Técnica SaaS

## Descripción

Simulación por eventos discretos (día a día) de una plataforma que conecta técnicos con clientes. El modelo incluye tres modalidades de pago, satisfacción probabilística, calendarización e implementaciones periódicas.

## Características principales

- **Tres modalidades de pago**: Suscripción, Prepago y Trabajo Aislado
- **Tipos de clientes**: Nuevos (adquiridos vía [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario)) y Preexistentes ([PE](https://github.com/apacay/Simu-vAri/wiki/Glosario))
- **Tipos de trabajos**: Apps (52%), [IT](https://github.com/apacay/Simu-vAri/wiki/Glosario) (43%), Desarrollo (5%)
- **Modelo de técnicos**: [Dev](https://github.com/apacay/Simu-vAri/wiki/Glosario)s y [Apps/IT](https://github.com/apacay/Simu-vAri/wiki/Glosario) con disponibilidad [TPLL](https://github.com/apacay/Simu-vAri/wiki/Glosario)/[TPS](https://github.com/apacay/Simu-vAri/wiki/Glosario)
- **Métricas financieras**: Beneficio neto, día de equilibrio, mejor trimestre
- **Sistema de satisfacción**: Modelo probabilístico con múltiples factores

## Inicio rápido

```bash
# Ejecutar una simulación de 365 días
python run_simulacion.py --dias 365 --implementaciones 30 --marketing 2000

# Ejecutar benchmark con 20 corridas
python run_benchmark.py --runs 20 --graficos
```

## Páginas de la wiki

- [Instalación](https://github.com/apacay/Simu-vAri/wiki/Instalación) - Requisitos y configuración
- [Uso](https://github.com/apacay/Simu-vAri/wiki/Uso) - Comandos y parámetros
- [Arquitectura](https://github.com/apacay/Simu-vAri/wiki/Arquitectura) - Estructura del modelo
- [Configuración](https://github.com/apacay/Simu-vAri/wiki/Configuración) - Parámetros ajustables
- [Métricas](https://github.com/apacay/Simu-vAri/wiki/Métricas) - Variables de resultado
- [Modelo-de-Técnicos](https://github.com/apacay/Simu-vAri/wiki/Modelo-de-Técnicos) - [TPLL](https://github.com/apacay/Simu-vAri/wiki/Glosario), [TPS](https://github.com/apacay/Simu-vAri/wiki/Glosario) y capacidad
- [API](https://github.com/apacay/Simu-vAri/wiki/API) - Uso desde código Python
- [Modelo-Conceptual](https://github.com/apacay/Simu-vAri/wiki/Modelo-Conceptual) - FDP y flujo conceptual
- [Glosario](https://github.com/apacay/Simu-vAri/wiki/Glosario) - Acrónimos
- [Benchmark-10-Años](https://github.com/apacay/Simu-vAri/wiki/Benchmark-10-Años) - Benchmark extendido con 27 configuraciones

## Estructura del proyecto

```
Ariel/
├── simulacion/
│   ├── benchmark.py    # Múltiples corridas
│   ├── config.py       # Constantes y parámetros
│   ├── estado.py       # Estado global
│   ├── graficos.py     # Visualizaciones
│   ├── llegada.py      # Flujo de llegada
│   └── principal.py    # Bucle principal
├── graficos/           # Gráficos de una corrida
├── graficos_benchmark/ # Gráficos de benchmark
├── benchmark_10_anos/  # Resultados benchmark extendido
│   ├── resultados_benchmark.json  # Datos exportados
│   ├── casos_5_anos/  # Casos relevantes (3 configs)
│   └── *.md           # Informes y conclusiones
├── presentacion_v3_share/  # Presentación HTML autocontenida
│   └── index.html
├── run_simulacion.py   # Entry point simulación individual
├── run_benchmark.py    # Entry point benchmark básico
├── run_benchmark_completo.py      # Benchmark 27 configs, 5000 corridas
├── run_benchmark_casos_relevantes.py  # 3 configs específicas
├── run_benchmark_caso_extremo.py  # MKT 10000 (caso extremo)
├── generar_presentacion_v3.py     # Genera presentación HTML
└── generar_pdf_v3.py             # Exporta presentación a PDF
```
