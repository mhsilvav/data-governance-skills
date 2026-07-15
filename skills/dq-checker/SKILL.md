---
name: dq-checker
description: Evalua un archivo CSV contra las 9 dimensiones oficiales de calidad de datos de DMBOK2-R1 (Accuracy, Completeness, Consistency, Validity, Uniqueness, Timeliness, Integrity, Reasonableness, Currency) y entrega un reporte tipo semaforo (verde/amarillo/rojo) por dimension mas un score general. Usa esta skill siempre que el usuario pida auditar, evaluar, revisar o calificar la calidad de un dataset, CSV o tabla; mencione "calidad de datos", "data quality", "data quality report"; pregunte que tan confiable, completo, consistente o duplicado esta un archivo de datos; o pida ayuda para construir/editar un YAML de configuracion de calidad de datos. Tambien usa esta skill si el usuario pregunta que significa alguna de las 9 dimensiones de DMBOK2-R1.
---

# DQ Checker

Herramienta educativa y de uso practico para medir calidad de datos contra el marco oficial DMBOK2-R1 de DAMA International. Es un script de Python autocontenido (`scripts/dq_checker.py`), sin dependencias de plataforma. Todo corre localmente: el CSV nunca sale de la maquina del usuario, lo que la hace apta para datasets con informacion sensible.

## Cuando usar esta skill

- El usuario adjunta o referencia un CSV y pide evaluar su calidad.
- El usuario pregunta por duplicados, valores faltantes, formatos inválidos, datos desactualizados, o inconsistencias entre columnas.
- El usuario quiere un reporte de calidad de datos en JSON o HTML.
- El usuario pregunta que son las dimensiones de DMBOK2-R1 (ver `references/dimensions.md`).

## Flujo de trabajo

1. **Identifica el archivo CSV** a evaluar. Si el usuario no dio una ruta, pregunta cual archivo usar (no asumas).

2. **Decide si hace falta un archivo de configuracion (YAML).** El script corre sin configuracion, pero 5 de las 9 dimensiones (accuracy, timeliness, integrity/referential_integrity, reasonableness, currency)
   requieren contexto externo que no se puede inferir del CSV solo. Sin configuracion, esas 5 se reportan como "n_a" (no evaluadas), y solo se evaluan completeness, consistency, validity y uniqueness.

   - Si el usuario solo quiere un vistazo rapido, corre sin config y explica claramente que 5 dimensiones quedaron sin evaluar y por que.
   - Si el usuario quiere el reporte completo, ayudalo a construir un YAML preguntando por lo minimo necesario (ver siguiente seccion). Usa `assets/config_example.yaml` como plantilla, no la reescribas desde  cero.

3. **Ejecuta el script:**
   ```bash
   python scripts/dq_checker.py \
     --input <ruta_al_csv> \
     --config <ruta_al_yaml>  \
     --output-json <ruta_salida.json> \
     --html --output-html <ruta_salida.html>
   ```
   Omite `--config` si no hay YAML. Omite `--html --output-html` si el usuario no pidió dashboard visual.

   Dependencias: `pandas` y `pyyaml` son obligatorias, `jinja2` es opcional (el script genera el HTML igual sin ella). Instala con `pip install pandas pyyaml jinja2 --break-system-packages` si hace falta.

4. **Presenta el resultado en la conversacion**, no solo el archivo:
   - Resume el score general y su semaforo.
   - Destaca las dimensiones en rojo o amarillo primero, con el hallazgo especifico (el script ya devuelve un texto de "findings" por dimension, usalo).
   - Menciona cuantas dimensiones quedaron "n_a" y que configuracion agregarles para evaluarlas la proxima vez.
   - Si generaste HTML, ofrece el archivo con las herramientas de presentacion de archivos disponibles.

5. **Si el usuario pregunta que significa una dimension especifica o por que dos dimensiones parecen iguales** (el caso mas comun es Timeliness vs Currency), lee `references/dimensions.md` y explica en lenguaje simple, no solo repitas el nombre en ingles.

## Como ayudar a construir la configuracion (paso 2, en detalle)

No le pidas al usuario que llene el YAML solo. Hazle preguntas cortas y concretas, dimension por dimension, y arma el archivo tu mismo:

- **Accuracy**: "¿Tienes un archivo o tabla de referencia (por ejemplo un catalogo de codigos validos) contra el cual comparar alguna columna?" Si no tiene uno, omite la seccion, no la inventes.
- **Timeliness**: "¿Cual columna tiene la fecha de actualizacion del registro, y cada cuanto se supone que se actualiza (dias)?"
- **Integrity / referential_integrity**: "¿Alguna columna deberia existir siempre en otra tabla (llave foranea)? ¿Cual es esa tabla de referencia?"
- **Reasonableness**: "¿Hay columnas numericas con un rango que tenga sentido de negocio (ej: edad entre 0 y 100)?"
- **Currency**: "¿Algun campo especifico 'caduca' con el tiempo aunque el registro en si este actualizado? ¿Cada cuanto deberia revalidarse?"

Si el usuario no tiene respuesta para alguna, esta bien: esa dimension queda "n_a" en el reporte. No fuerces valores inventados en el YAML.

## Archivos de este skill

- `scripts/dq_checker.py` — el script, ejecutable via CLI (ver `--help`).
- `assets/config_example.yaml` — plantilla de configuracion comentada, copiala y editala en vez de escribir el YAML desde cero.
- `references/dimensions.md` — explicacion en lenguaje simple de las 9 dimensiones, con la distincion Timeliness vs Currency. Cargar solo si el usuario pregunta por el significado de una dimension.