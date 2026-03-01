# Documento conceptual: Simulación de Plataforma Técnica SaaS

Este documento explica, sin referencias al código, qué se simula, qué funciones de probabilidad (FDP) se usan y qué se obtiene al final. Ver [Glosario](https://github.com/apacay/Simu-vAri/wiki/Glosario) para acrónimos y [Arquitectura](https://github.com/apacay/Simu-vAri/wiki/Arquitectura#Esquema-de-eventos) para el flujo de eventos.

---

## 1. Qué se simula

Se simula una plataforma técnica SaaS que conecta clientes con técnicos especializados. La plataforma presta servicios de soporte en tres tipos de trabajo: aplicaciones (Apps), infraestructura IT y desarrollo de software.

Los clientes pueden ser preexistentes ([PE](https://github.com/apacay/Simu-vAri/wiki/Glosario)) o nuevos (atraídos por [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario)). La simulación avanza día a día durante un horizonte configurable (por defecto hasta 3653 días).

### Estado inicial

- 940 clientes de [TA](https://github.com/apacay/Simu-vAri/wiki/Glosario) (pagan por servicio ocasional).
- 47 suscriptores (14 asiduos, 33 ocasionales) y 13 prepagos (3 asiduos, 10 ocasionales).
- 2 técnicos [Dev](https://github.com/apacay/Simu-vAri/wiki/Glosario) y 5 técnicos [Apps/IT](https://github.com/apacay/Simu-vAri/wiki/Glosario).
- Bloque global de 460 créditos prepago compartido.
- Presupuesto mensual de marketing (ej. 2000 créditos).

### Flujo principal por día

1. Determinación de la demanda diaria: trabajos de asiduos y clientes nuevos.
2. Implementaciones: cada N días una implementación genera un período de inestabilidad (15% de esos días).
3. Llegadas: en horario laboral se procesan [EaE](https://github.com/apacay/Simu-vAri/wiki/Glosario); fuera de horario o fines de semana, en batch.
4. Asignación de técnicos: si no hay técnico libre, el trabajo se pierde por calendarización.
5. Procesos mensuales: cobro de suscripciones, no renovación de insatisfechos, reponer marketing, costo fijo de desarrollo.
6. Procesos semanales: ajuste de calendarización, rotación de técnicos, contratación por trabajos perdidos.

---

## 2. FDP utilizadas

### Demanda de trabajos

| Fenómeno | FDP | Parámetros | Dónde |
|----------|-----|------------|-------|
| Trabajos asiduos | Binomial negativa | r proporcional a asiduos, p=0.20; límites [1,200]. | Cantidad diaria de trabajos esperados de clientes recurrentes. |
| Clientes nuevos | Poisson | λ = presupuesto mensual ÷ (30×25), limitado por crédito restante. | Llegadas diarias de nuevos clientes. |

### Inter-arribos y horarios

| Fenómeno | FDP | Parámetros | Dónde |
|----------|-----|------------|-------|
| Tiempo entre llegadas | Exponencial | λ por minuto según hora (pesos 0.10–0.16); máx. 120 min. | Distribución de llegadas en horario laboral (EaE). |

### Tipo y duración de trabajos

| Fenómeno | FDP | Parámetros | Dónde |
|----------|-----|------------|-------|
| Tipo de trabajo | Dirichlet | α=(26, 21.5, 2.5) con concentración=50. Media esperada: APPS≈52%, IT≈43%, DEV≈5%. Proporciones por día. | Qué trabajo pide el cliente. |
| Duración Apps | Normal truncada | μ=15 min, σ=35 min, [0,120]. | Tiempo del trabajo Apps. |
| Duración IT | Normal truncada | μ=5 min, σ=40 min, [0,120]. | Tiempo del trabajo IT. |
| Duración Desarrollo | Binomial negativa | r=5, p=0.35, sobre span [0,18]; luego +2 h. | Duración en [2,20] h. |

### Tipo de cliente

| Fenómeno | FDP | Parámetros | Dónde |
|----------|-----|------------|-------|
| ¿Preexistente? | Bernoulli | p según scoring_IA (20% base hasta 70% máx.). | Proporción nuevo vs [PE](https://github.com/apacay/Simu-vAri/wiki/Glosario). |
| Tipo cliente nuevo | Multinomial | 90% [TA](https://github.com/apacay/Simu-vAri/wiki/Glosario), 7% [CE](https://github.com/apacay/Simu-vAri/wiki/Glosario) no asiduo, 3% CE asiduo. | Segmentación de nuevos. |

### Calendarización y satisfacción (modelo Beta)

| Fenómeno | Parámetro base | Concentración |
|----------|----------------|---------------|
| ¿Se calendariza? | 0.05 (laboral) / 0.65 (fuera) | 8 |
| Arrepentimiento | 0.60 | 8 |
| Falta a reunión | 0.05 | 8 |
| Disconformidad si falta | 0.50 | 8 |
| Insatisfacción base | 0.035 | 8 |
| Conectividad pobre | 0.10 | 8 |
| Inestabilidad implementación | 0.45 | 8 |
| Insatisfacción si calendarizado | 0.17 | 8 |
| No cobrar (no desarrollo) | 0.85 | 8 |
| Cobrar (desarrollo) | 0.50 | 8 |
| Conforme si no cobran (susc/TA) | 0.50 | 6 |
| Recuperación prepago | 0.50 | 7 |
| Tipo de pago nuevo CE | 0.50 | 10 |

### Renovaciones y conversiones

| Fenómeno | FDP / Parámetro |
|----------|-----------------|
| No renovación suscripción | Beta, media 0.80 |
| No renovación prepago | Beta, media 0.80 |
| Abandono prepago insatisfecho | Beta, media 0.60 |
| [TA](https://github.com/apacay/Simu-vAri/wiki/Glosario) → paquete | Beta, media 0.05 |
| Asiduo tras conversión | Beta, media 0.30 |

### Rotación de técnicos

| Fenómeno | FDP | Parámetros |
|----------|-----|------------|
| Bajas técnicos | Binomial | n = técnicos por tipo, p = 0.01 semanal. |

---

## 3. Qué se obtiene al final

### Objetivo principal

- Beneficio neto acumulado: ingresos netos menos costos (desarrollo + marketing).
- Beneficio mensual promedio.
- Beneficio anualizado (proyección a un año).

### Día de equilibrio

- Día en que el beneficio acumulado supera cero por primera vez.

### Mejor trimestre

- Ventana de 120 días con mayor beneficio acumulado.

### Estado final

- Cantidad final de suscriptores, prepagos, clientes de trabajo aislado.
- Cantidad final de técnicos [Dev](https://github.com/apacay/Simu-vAri/wiki/Glosario) y [Apps/IT](https://github.com/apacay/Simu-vAri/wiki/Glosario).

### En el benchmark (N corridas)

- Media, desviación estándar, percentiles del beneficio final.
- Porcentaje de corridas que alcanzan equilibrio.
- Serie temporal media del beneficio acumulado y bandas de incertidumbre.

---

## 4. Flujo conceptual resumido

```
Cada día:
  • Trabajos asiduos: Binomial negativa
  • Clientes nuevos: Poisson
  • Horario laboral (95%): llegadas [EaE](https://github.com/apacay/Simu-vAri/wiki/Glosario) con inter-arribos Exponencial
  • Tipo trabajo: Dirichlet (proporciones variables por día) → duración Normal truncada (Apps/IT) o Binomial negativa (Desarrollo)
  • Técnicos: si no hay libre → calendarización por falta de capacidad
  • Calendarización, arrepentimiento, falta, satisfacción, cobro: Beta
  • Semanal: rotación Binomial, contratación según trabajos perdidos
  • Mensual: cobro suscripciones, no renovación (Beta), reponer [MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario), pagar desarrollos
```

---

## 5. Conclusión

La simulación modela una plataforma SaaS técnica con clientes preexistentes y nuevos, tres formas de pago (suscripción, prepago, trabajo aislado), técnicos con capacidad limitada y procesos periódicos (implementaciones, rotación, contratación). Las FDP principales son Binomial negativa (demanda y duración desarrollo), Poisson (clientes nuevos), Exponencial (inter-arribos), Normal truncada (duraciones Apps/IT) y Beta (decisiones conductuales). El objetivo final es evaluar beneficio neto acumulado, día de equilibrio y mejor trimestre para distintas políticas (N, M).
