# Dataset NASA C-MAPSS

## Fuente oficial

National Aeronautics and Space Administration (NASA).

[CMAPSS Jet Engine Simulated Data](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)

## Caracterización del conjunto de datos

| Subconjunto | Entrenamiento | Prueba |
|---|---:|---:|
| FD001 | 100 | 100 |
| FD002 | 260 | 259 |
| FD003 | 100 | 100 |
| FD004 | 249 | 248 |
| Total | 709 | 707 |

El proyecto utiliza 265.256 registros correspondientes
a 1.416 trayectorias de motores simulados.

## Instrucciones de reproducción

1. Descargar CMAPSSData.zip desde la fuente oficial.
2. Crear la carpeta data/raw dentro del proyecto local.
3. Depositar CMAPSSData.zip en dicha carpeta.
4. Ejecutar el notebook científico.

El notebook realiza automáticamente la verificación,
extracción y caracterización de los archivos originales.

## Referencia

Saxena, A., Goebel, K., Simon, D. y Eklund, N. (2008).
Damage Propagation Modeling for Aircraft Engine
Run-to-Failure Simulation. International Conference
on Prognostics and Health Management.
