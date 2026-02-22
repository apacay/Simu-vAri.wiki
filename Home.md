# Simulación de Plataforma Técnica SaaS

## Descripción

Simulación por eventos discretos (día a día) de una plataforma que conecta técnicos con clientes. El modelo incluye tres modalidades de pago, satisfacción probabilística, calendarización e implementaciones periódicas.

## Características principales

- **Tres modalidades de pago**: Suscripción, Prepago y Trabajo Aislado
- **Tipos de clientes**: Nuevos (adquiridos vía marketing) y Preexistentes (PE)
- **Tipos de trabajos**: Apps (52%), IT (43%), Desarrollo (5%)
- **Modelo de técnicos**: Devs y Apps/IT con disponibilidad TPLL/TPS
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

- [[Instalación]] - Requisitos y configuración
- [[Uso]] - Comandos y parámetros
- [[Arquitectura]] - Estructura del modelo
- [[Configuración]] - Parámetros ajustables
- [[Métricas]] - Variables de resultado
- [[Modelo de Técnicos]] - TPLL, TPS y capacidad
- [[API]] - Uso desde código Python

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
├── run_simulacion.py   # Entry point
└── run_benchmark.py    # Entry point benchmark
```
