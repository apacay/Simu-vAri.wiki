# Modelo de Técnicos

## Conceptos TPLL/TPS

| Concepto | Significado |
|----------|-------------|
| **TPLL** | Tiempo Próxima Llegada de clientes |
| **TPS[]** | Vector de Tiempos Próxima Salida (cuando se libera cada técnico) |
| **HIGH_VALUE** | `inf` - indica técnico libre |

## Tipos de técnicos

| Tipo | Capacidad/día | Trabajos que atiende |
|------|---------------|----------------------|
| **Dev** | 6 horas (360 min) | DESARROLLO, APPS, IT |
| **Apps/IT** | 8 horas (480 min) | APPS, IT únicamente |

### Prioridad de asignación

1. Trabajo DESARROLLO → Dev únicamente
2. Trabajo APPS o IT → Apps/IT preferente, Dev si está libre

## Flujo al llegar un cliente

```
Cliente llega con trabajo tipo X
        │
        ▼
¿Hay técnico capaz libre?
        │
   ┌────┴────┐
   │         │
  Sí        No
   │         │
   ▼         ▼
Asignar   Calendarizar
técnico   (trabajo perdido
   │      para contratación)
   ▼
TPS[i] = reloj + duración
```

## Ciclo de contratación (cada 3 semanas)

```python
# Análisis de trabajos perdidos en últimas 3 semanas
n_devs = perdidos["DESARROLLO"] * 0.15      # ~1 dev cada 7 perdidos
n_apps_it = (perdidos["APPS"] + perdidos["IT"]) * 0.12  # ~1 cada 8 perdidos

# Lead time: 3 semanas hasta incorporación
dia_incorporacion = T + 21
```

## Rotación de técnicos

```python
# Cada semana: 1% de probabilidad de baja por técnico
bajas_dev = binomial(Tecnicos_Dev, 0.01)
bajas_apps_it = binomial(Tecnicos_AppsIT, 0.01)

# Mínimo 1 técnico de cada tipo siempre
Tecnicos_Dev = max(1, Tecnicos_Dev - bajas_dev)
Tecnicos_AppsIT = max(1, Tecnicos_AppsIT - bajas_apps_it)
```

## Estado inicial

```python
Tecnicos_Dev = 2
Tecnicos_AppsIT = 3
TPS_Dev = [inf, inf]           # Ambos libres
TPS_AppsIT = [inf, inf, inf]   # Todos libres
```

## Reinicio diario

Al inicio de cada día, todos los técnicos quedan libres:

```python
TPS_Dev = [HIGH_VALUE] * Tecnicos_Dev
TPS_AppsIT = [HIGH_VALUE] * Tecnicos_AppsIT
```

## Costos

Los técnicos se pagan según el tipo de trabajo realizado:
- APPS: 1.0 crédito/minuto × 0.77 × 0.60 = costo técnico
- IT: 1.25 créditos/minuto × 0.77 × 0.60 = costo técnico
- DESARROLLO: 30 créditos/hora × 0.60 = costo técnico
