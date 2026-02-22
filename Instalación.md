# Instalación

Requisitos y configuración inicial. Ver [Uso](https://github.com/apacay/Simu-vAri/wiki/Uso#Simulación-individual) para ejecución y [Configuración](https://github.com/apacay/Simu-vAri/wiki/Configuración) para parámetros avanzados.

## Requisitos

- **Python 3.8+** (usa solo biblioteca estándar)
- **matplotlib 3.5+** (opcional, para gráficos)

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/usuario/Ariel.git
cd Ariel

# Instalar dependencias (opcional, solo para gráficos)
pip install -r requirements.txt
```

## Verificación

```bash
# Ejecutar simulación de prueba
python run_simulacion.py --dias 30

# Con gráficos
python run_simulacion.py --dias 90 --graficos
```

## Estructura de directorios

Los gráficos se generan en:
- `graficos/` - Resultados de `run_simulacion.py --graficos`
- `graficos_benchmark/` - Resultados de `run_benchmark.py --graficos`
