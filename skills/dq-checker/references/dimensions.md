# Las 9 dimensiones de calidad de datos (DMBOK2-R1)

Fuente oficial: https://www.damadmbok.org/dmbok2-revisions

La revision DMBOK2-R1 de DAMA International lista 9 dimensiones estandar de calidad de datos: las 8 que ya existian en DMBOK2 (Accuracy, Validity, Completeness, Integrity, Uniqueness, Timeliness, Reasonableness, Consistency) mas Currency, agregada en esta revision.

Usa este archivo cuando el usuario pregunte que mide cada dimension, por que importa, o pida ayuda para decidir que reglas configurar para su caso.

## 1. Accuracy (Exactitud)

¿El dato representa correctamente la realidad? No basta con que un valor tenga el formato correcto, puede ser real o no. Se verifica comparando contra una fuente de verdad externa: catalogo maestro, sistema de origen o regla de negocio validada. Requiere configuracion (`accuracy.checks`).

## 2. Completeness (Completitud)

¿Faltan valores donde deberian existir? Se mide el porcentaje de datos presentes frente al total esperado, en los campos que el negocio definio como obligatorios. No requiere configuracion externa mas alla de indicar cuales columnas son obligatorias (opcional; si se omite, evalua todas).

## 3. Consistency (Consistencia)

¿El mismo dato coincide entre columnas o sistemas? Compara campos que deberian coincidir entre si (por ejemplo, pais de envio vs pais de facturacion) para detectar informacion capturada dos veces y desalineada.

## 4. Validity (Validez)

¿El valor cumple el formato y las reglas de negocio? Se valida contra expresiones de formato (regex), listas de valores permitidos o rangos numericos definidos previamente.

## 5. Uniqueness (Unicidad)

¿Hay registros duplicados que deberian ser uno solo? Se calcula sobre la columna o combinacion de columnas que identifica a la entidad (la llave).

## 6. Timeliness (Oportunidad)

¿El dato esta disponible cuando se necesita? Mide si el DATASET o el PROCESO se actualiza dentro del ciclo/frecuencia que el negocio espera. Requiere configuracion (`timeliness.date_column`, `max_age_days`).

## 7. Integrity (Integridad)

¿Las relaciones entre tablas son validas? En la practica se implementa como integridad referencial: confirma que una llave foranea (codigo de pais, de producto, etc.) efectivamente exista en su tabla de referencia. Requiere configuracion (`referential_integrity.checks`).

## 8. Reasonableness (Razonabilidad)

¿El valor es plausible en el contexto de negocio? Va mas alla del formato: exige rangos definidos por quien conoce el negocio, no solo reglas tecnicas (ej: una edad de 150 años es un numero valido, pero no razonable). Requiere configuracion (`reasonableness.rules`).

## 9. Currency (Vigencia)

¿El valor sigue reflejando la realidad actual, sin importar cuando llego? Distinta de Timeliness: Timeliness pregunta si el proceso funciona a tiempo; Currency pregunta si, mas alla de cuando llego el dato, el valor sigue siendo verdad hoy. Cada atributo pierde vigencia a un ritmo distinto (un precio puede caducar en un dia, una direccion en años), por eso se configura columna por columna, cada una con su propia fecha de referencia y su propia antiguedad maxima aceptable. Requiere configuracion (`currency.checks`).

## Semaforo y score

| Score                        | Semaforo          |
| ---------------------------- | ----------------- |
| 80 o mas                     | Verde             |
| 50 a 79.99                   | Amarillo          |
| menos de 50                  | Rojo              |
| sin configuracion suficiente | N/A (no evaluado) |

Las dimensiones 1, 6, 7, 8 y 9 requieren contexto externo (datos de referencia, frecuencia esperada, rangos de negocio, ritmo de vigencia). Si esa seccion no esta en el YAML, la dimension se reporta como N/A en lugar de forzar un resultado sin respaldo, y no se incluye en el promedio del score general.
