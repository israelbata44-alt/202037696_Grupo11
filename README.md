# 202037696_Grupo11 — Tarea 5

**Lenguajes Interpretados · UNAD · Escenario 1**

Proyecto académico de simulación para la Tarea 5 (integración modular y
normalización PEP 8). Reúne los módulos de las Tareas 2 y 3 del Líder de
Integración. No hay comunicación física con dispositivos ni control real de
maquinaria. Los umbrales y los registros pertenecen a los ejercicios del curso
y no constituyen especificaciones certificadas del fabricante: en particular,
las direcciones `0x60` a `0x62` son una versión simplificada del mapa de
registros del BME680.

## Estructura

| Archivo | Finalidad |
| --- | --- |
| `control_autoclave_tarea2.py` | Tarea 2: control de temperatura de un autoclave de alimentos (sensor MAX31855). |
| `consulta_bme680.py` | Tarea 3: consulta segura del mapa de registros del BME680 (I2C). |
| `README.md` | Descripción, ejecución y validación del proyecto. |

## Ejecución

Requiere Python 3. No se necesitan paquetes externos para ejecutar los
módulos. Desde la carpeta del proyecto:

```
python control_autoclave_tarea2.py
python consulta_bme680.py
```

En Windows se puede usar `py` si `python` no está disponible.

Para la auditoría de estilo se usa `flake8`:

```
python -m pip install flake8
python -m flake8 --max-line-length=79 *.py
```

## Comportamiento

- **Autoclave:** parte de 110 °C y repite el ciclo hasta 20 muestras. Por
  debajo de 115 °C calienta (+2); entre 115 y 121 °C mantiene la fase estable;
  entre 121 y 130 °C enfría (-3); por encima de 130 °C emite una alerta
  crítica y detiene el ciclo. Con los valores por defecto muestra 3 mensajes de
  calentamiento, 17 de fase estable y corta por el límite de muestras.
- **BME680:** registros `0x60`, `0x61` y `0x62` con las sub-claves `nombre`,
  `status`, `calib_val` y `limit`. La búsqueda acepta la dirección (con o sin
  `0x`) o el nombre del registro, usa `.get()` y se limita a 5 intentos.
  Escribir `salir` termina el programa.

## Normalización PEP 8

- 4 espacios de indentación y nombres en `snake_case`.
- Constantes en mayúsculas (`MAX_MUESTRAS`, `MAX_INTENTOS`, `MAPA_BME680`).
- Líneas de máximo 79 caracteres.
- Docstrings en módulos y funciones, y `if __name__ == "__main__"` para poder
  importar los archivos sin que se ejecuten.

## Validación

La revisión con `flake8 --max-line-length=79` no reportó errores en los dos
archivos Python. Se probó manualmente `consulta_bme680.py` con la dirección
`0x60`, la dirección inexistente `0x99` (error controlado con contador de
intentos) y el nombre `control de gas`.

## Autoría

| Integrante | Usuario | Rol | Aportes |
| --- | --- | --- | --- |
| Israel David Batalla Martínez | `israelbata44-alt` | Líder de Integración | `control_autoclave_tarea2.py`, `consulta_bme680.py` |
