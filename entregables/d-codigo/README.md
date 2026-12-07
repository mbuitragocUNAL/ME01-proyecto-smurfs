# d. Código fuente completo

**Emparejamiento y detección de smurfs con modelos probabilísticos de universo abierto**

ME01 — Modelos estocásticos y simulación en computación y comunicaciones · Grupo 5 · 2026-02  
Universidad Nacional de Colombia

**Autores:**

- ALVAREZ LOZANO JUAN JOSE
- BENAVIDES CAGUASANGO ADRIAN ALEXANDER
- BERMÚDEZ GUÁQUETA TOMÁS ALEJANDRO
- BUITRAGO CASTILLO MIGUEL ANGEL
- OVIEDO QUIROGA MICHAEL DANIELS
- RODRIGUEZ CHIQUIZA JUAN SEBASTIAN

## Tabla de versiones

De acuerdo con el §3.1.1 de los lineamientos referenciado en el repositorio y las restricciones del enunciado, se documentan el lenguaje, las bibliotecas y las herramientas empleadas. La versión del aplicativo declarada en `pyproject.toml` es **0.1.0**.

| Componente | Versión | ¿Estándar? | Uso | Permiso del profesor |
|---|---|---|---|---|
| Lenguaje: Python | 3.12.13 (referencia probada); mínimo 3.9 | Sí | Implementación y ejecución del aplicativo | No hace falta |
| Biblioteca estándar de Python | Correspondiente al intérprete empleado | Sí | Estructuras de datos, simulación, inferencia, manejo de archivos y pruebas | No hace falta |
| `sqlite3` (SQLite) | Incluido con Python; versión del motor dependiente del entorno | Sí (módulo estándar) | Almacenamiento de partidas, cuentas y resultados | No hace falta |
| Librería externa de estructuras de datos | Ninguna | No aplica | Se emplean las estructuras nativas de Python | No aplica |
| Matplotlib | 3.11.2 para Python 3.12, según `uv.lock` | No | Exclusivamente generación de gráficas en `graficar.py` | Autorizado el 2 de diciembre de 2026, solo para graficar, según el README principal |
| uv (opcional) | No fijada en el repositorio | No | Gestión del entorno, dependencias y ejecución de scripts; no implementa algoritmos | No consta autorización específica en el repositorio; no es requisito de ejecución |

### Compatibilidad de Python y Matplotlib

El archivo `.python-version` fija Python 3.12. El README del código reporta pruebas satisfactorias con Python 3.9.6, 3.12.13, 3.13.5 y 3.14.5. `pyproject.toml` declara Python >= 3.9, ninguna dependencia obligatoria y `matplotlib>=3.9.4` en el grupo opcional `graficas`.

| Versión de Python | Matplotlib resuelto en `uv.lock` |
|---|---|
| 3.9 | 3.9.4 |
| 3.10 | 3.10.9 |
| 3.11 o superior | 3.11.2 |

### Dependencias indirectas de Matplotlib

Las siguientes versiones corresponden al entorno Python 3.12 de referencia, según `uv.lock`. Son dependencias del grupo opcional `graficas`, no de los algoritmos del aplicativo. No consta autorización individual para estos paquetes; su uso se limita al entorno de visualización asociado a Matplotlib.

| Biblioteca | Versión resuelta | Tipo |
|---|---|---|
| contourpy | 1.4.0 | Indirecta, grupo `graficas` |
| cycler | 0.12.1 | Indirecta, grupo `graficas` |
| fonttools | 4.69.1 | Indirecta, grupo `graficas` |
| kiwisolver | 1.5.1 | Indirecta, grupo `graficas` |
| numpy | 2.5.5 | Indirecta, grupo `graficas` |
| packaging | 26.4 | Indirecta, grupo `graficas` |
| pillow | 13.0.0 | Indirecta, grupo `graficas` |
| pyparsing | 3.3.3 | Indirecta, grupo `graficas` |
| python-dateutil | 4.0.0 | Indirecta, grupo `graficas` |
| tzdata | 2026.6 | Indirecta, grupo `graficas` |

Para Python 3.9, 3.10 y 3.11 se deben consultar las resoluciones correspondientes en `uv.lock`, que también registra dependencias condicionales como `importlib-resources`, `six` y `zipp`.

## Cumplimiento de las restricciones de implementación

El núcleo de la aplicación utiliza exclusivamente Python y su biblioteca estándar. Los algoritmos de programación probabilística, inferencia bayesiana, MCMC, simulación y emparejamiento se implementan en el código del proyecto, sin recurrir a librerías externas que resuelvan esos algoritmos. No se requiere una biblioteca externa de estructuras de datos. Matplotlib se importa únicamente en `graficar.py` y sus dependencias no se importan directamente para implementar la solución.

## Reproducción del entorno

Desde la carpeta `codigo/`, con Python 3.9 o superior:

```bash
python3 simular.py
python3 -m unittest discover -s pruebas
```

Opcionalmente, con uv y el grupo de gráficas:

```bash
uv run --locked --group graficas graficar.py
```

Para consultar las versiones efectivamente instaladas en el equipo utilizado:

```bash
uv --version
uv run --locked python --version
uv run --locked python -c "import sqlite3; print(sqlite3.sqlite_version)"
uv run --locked --group graficas python -c "import matplotlib; print(matplotlib.__version__)"
```

Las versiones de Matplotlib y de sus dependencias consignadas en las tablas son las resoluciones registradas en el archivo de bloqueo, no una certificación de la instalación efectiva en todos los equipos del grupo.

## Fuentes de verificación

- [`codigo/.python-version`](../../codigo/.python-version): versión de Python de referencia.
- [`codigo/pyproject.toml`](../../codigo/pyproject.toml): requisitos y dependencias declaradas.
- [`codigo/uv.lock`](../../codigo/uv.lock): versiones resueltas del grupo opcional.
- [`codigo/README.md`](../../codigo/README.md): compatibilidad y ejecución.
- [`codigo/graficar.py`](../../codigo/graficar.py): uso de Matplotlib.
- [`README.md` principal](../../README.md): autorización de Matplotlib y restricciones.
- [`enunciado.md`](../../enunciado.md): requisitos del profesor.

## Empaquetado

El entregable `Proyecto_G5_d_codigo.zip` debe incluir la carpeta `codigo/` y esta tabla de versiones, con los nombres de los autores. Se excluyen las claves privadas, entornos virtuales, cachés y bases de datos privadas, conforme al `.gitignore` del repositorio.
