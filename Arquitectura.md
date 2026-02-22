# Arquitectura del Modelo

Estructura de eventos y variables. Ver [Modelo de Técnicos](https://github.com/apacay/Simu-vAri/wiki/Modelo-de-Técnicos#Conceptos-TPLLTPS) para TPLL/TPS, [Configuración](https://github.com/apacay/Simu-vAri/wiki/Configuración) para parámetros, [Métricas](https://github.com/apacay/Simu-vAri/wiki/Métricas#Métricas-principales) para resultados.

## Esquema de eventos

La simulación sigue un esquema de eventos discretos:

| Evento | Frecuencia | Descripción |
|--------|------------|-------------|
| Llegada de cliente | Diaria | Nuevos + asiduos |
| Corte mensual | Cada 30 días | Cobro suscripciones, reposición [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario)] |
| Corte semanal | Cada 7 días | Rotación técnicos, métricas |
| Implementación | Cada N días | Inestabilidad del sistema |
| Agotamiento prepago | Variable | Renovación de bloque |

## Flujo diario

```
Inicio del día
    │
    ├── Incorporar técnicos pendientes
    ├── Ciclo de contratación (cada 3 semanas)
    ├── Rotación de técnicos (semanal)
    │
    ├── Calcular trabajos asiduos
    ├── Calcular clientes nuevos (según [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario)])
    │
    ├── Verificar implementación
    ├── Ajuste de calendarización (semanal)
    │
    ├── Procesar llegadas [TDN](https://github.com/apacay/Simu-vAri/wiki/Glosario)] (horario laboral, [EaE](https://github.com/apacay/Simu-vAri/wiki/Glosario)])
    ├── Procesar llegadas [TDOFF](https://github.com/apacay/Simu-vAri/wiki/Glosario)] (batch)
    │
    ├── Pagar desarrollos (inicio de mes)
    ├── Cobrar suscripciones (fin de mes)
    ├── Reponer créditos [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario)] (fin de mes)
    │
    └── Verificar equilibrio
        Capturar métricas (semanal)
        Calcular mejor trimestre
```

## Clasificación de variables

### Datos (exógenos)

No evolucionan durante la simulación:
- Parámetros de corrida: T_FINAL, N, M
- Constantes en `config.py`: probabilidades, costos, duraciones
- Funciones de distribución: poisson, binomial, beta, etc.

### Variables de estado (15)

Mínimo necesario para describir el sistema en un punto:

| Variable | Descripción |
|----------|-------------|
| T | Reloj de simulación (día actual) |
| PE_Trabajo_Aislado | Clientes esporádicos ([TA](https://github.com/apacay/Simu-vAri/wiki/Glosario)]) |
| Asiduos_Suscripcion, Asiduos_Prepago | Recurrentes por tipo |
| CE_Suscripcion, CE_Prepago | [CE](https://github.com/apacay/Simu-vAri/wiki/Glosario)] no asiduos |
| Disconformes_* | Insatisfechos por segmento |
| Tecnicos_Dev, Tecnicos_AppsIT | Capacidad ([Dev](https://github.com/apacay/Simu-vAri/wiki/Glosario)], [Apps/IT](https://github.com/apacay/Simu-vAri/wiki/Glosario)]) |
| creditos_prepago_global | Créditos del bloque |
| ULTIMO_DIA_IMPLEMENTACION | Estado del ciclo |
| contrataciones_pendientes | Cola de técnicos |

### Variables de resultado (5)

Objetivos de la simulación:

| Variable | Descripción |
|----------|-------------|
| beneficio_neto_acumulado | Beneficio total |
| beneficio_mensual_promedio | Promedio mensual |
| beneficio_anualizado | Proyección anual |
| T_EQUILIBRIO | Día beneficio > 0 |
| MEJOR_TRIMESTRE | Mejor ventana 120 días |

## Modalidades de pago

| Tipo | Costo | Características |
|------|-------|-----------------|
| Suscripción | $10/mes | 15% descuento en trabajos |
| Prepago | $354.2/bloque | 460 créditos compartidos |
| Trabajo aislado | Variable | Pago por trabajo individual |

## Tipos de trabajo

| Tipo | Probabilidad | Costo | Duración |
|------|--------------|-------|----------|
| APPS | 52% | 1.0 cr/min | Normal(15, 35) min |
| [IT](https://github.com/apacay/Simu-vAri/wiki/Glosario)] | 43% | 1.25 cr/min | Normal(5, 40) min |
| DESARROLLO | 5% | 30 cr/hora | 2-20 horas |

## Satisfacción

Factores que afectan la satisfacción:
- Base: 3.5% prob. insatisfacción
- Conectividad pobre: +10%
- Inestabilidad post-implementación: +45%
- Trabajo calendarizado: +17%
