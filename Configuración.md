# Configuración

Todos los parámetros se encuentran en `simulacion/config.py`. Ver [Arquitectura](https://github.com/apacay/Simu-vAri/wiki/Arquitectura#Clasificación-de-variables) para el contexto del modelo.

## Parámetros de tiempo

```python
DIAS_POR_MES = 30
DIAS_POR_SEMANA = 7
DIAS_TRIMESTRE = 120
```

## Costos y precios

```python
COSTO_DESARROLLO_MENSUAL = 16000      # Costo fijo mensual
COSTO_MKT_POR_CLIENTE_NUEVO = 25      # Costo adquisición cliente ([MKT](https://github.com/apacay/Simu-vAri/wiki/Glosario))
CREDITOS_PREPAGO_BLOQUE = 460         # Créditos por bloque
PRECIO_RENOVACION_PREPAGO = 354.2     # Precio bloque prepago
PRECIO_SUSCRIPCION_MENSUAL = 10       # Precio suscripción
```

## Presupuesto marketing

```python
PRESUPUESTO_MKT_MIN = 500
PRESUPUESTO_MKT_MAX = 4500
```

## Trabajos diarios

```python
TRABAJOS_DIARIOS_MIN_ABS = 1
TRABAJOS_DIARIOS_MAX_ABS = 200
TRABAJO_POR_ASIDUO_DIA = 1.0          # Trabajos por asiduo/día
```

## Tipo de trabajo (Dirichlet)

```python
# Dirichlet: proporciones variables día a día
CONCENTRACION_TIPO_TRABAJO = 50       # Mayor = menos dispersión
DIRICHLET_ALPHA_APPS = 26.0           # α = 50 × 0.52
DIRICHLET_ALPHA_IT = 21.5             # α = 50 × 0.43
DIRICHLET_ALPHA_DEV = 2.5             # α = 50 × 0.05
# Media esperada: APPS ≈ 52%, IT ≈ 43%, DEV ≈ 5%
```

## Duraciones

```python
# Apps: Normal(15, 35) truncada [0, 120] min
DURACION_APPS_MEDIA = 15
DURACION_APPS_STD = 35

# IT: Normal(5, 40) truncada [0, 120] min
DURACION_IT_MEDIA = 5
DURACION_IT_STD = 40

# Desarrollo: 2-20 horas
DESARROLLO_HORAS_MIN = 2
DESARROLLO_HORAS_MAX = 20
```

## Calendarización

```python
PROB_CALENDARIZAR_HORARIO_LABORAL = 0.05
PROB_CALENDARIZAR_FUERA_HORARIO = 0.65
PROB_ARREPENTIMIENTO_CALENDARIZADO = 0.60
PROB_FALTA_REUNION = 0.05
```

## Satisfacción

```python
PROB_INSATISFACCION_BASE = 0.035      # 3.5%
PROB_CONECTIVIDAD_POBRE = 0.10        # 10%
PROB_INESTABILIDAD_IMPLEMENTACION = 0.45  # 45%
PROB_INSATISFACCION_CALENDARIZADO = 0.17  # 17%
```

## Renovaciones

```python
PROB_NO_RENOVACION_DISCONFORME = 0.80     # 80%
PROB_ABANDONO_PREPAGO_DISCONFORME = 0.60  # 60%
PROB_CONVERSION_TA_A_PAQUETE = 0.05       # 5%
```

## Técnicos

```python
MINUTOS_DIA_DEV = 360                 # 6 h/día ([Dev](https://github.com/apacay/Simu-vAri/wiki/Glosario))
MINUTOS_DIA_APPS_IT = 480             # 8 h/día ([Apps/IT](https://github.com/apacay/Simu-vAri/wiki/Glosario))
SEMANAS_CICLO_CONTRATACION = 3
PROB_ROTACION_TECNICO_SEMANAL = 0.01  # 1%/semana
```

## Implementaciones

```python
PORCENTAJE_DIAS_INESTABILIDAD = 0.15  # 15% del ciclo
```

## A/B Testing (suscripción vs prepago)

```python
PROB_TIPO_PAGO_SUSCRIPCION_CLIENTE_NUEVO_CE = 0.50  # Default 50/50
CONCENTRACION_BETA_TIPO_PAGO_NUEVO_CE = 10          # Concentración Beta
```

> **Nota:** El parámetro `PROB_TIPO_PAGO_SUSCRIPCION_CLIENTE_NUEVO_CE` es modificable vía CLI con `--ab-suscripcion`. Un valor de 0.50 indica 50% probabilidad de suscripción, 50% prepago.
