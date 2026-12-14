# Datos electorales del 2025 elecciones generales

Resultados por mesa del cómputo oficial de las Elecciones Generales de Bolivia de 2025. Los archivos incluyen la votación en Bolivia y en el exterior.

## Descargas

| Votación | Filas | Columnas | CSV | Parquet |
| --- | ---: | ---: | --- | --- |
| Primera vuelta · 17 de agosto de 2025 | 69.279 | 38 | [Descargar CSV](https://github.com/davidduranibanez-max/datos-electorales-del-2025-elecciones-generales/releases/download/v1.0.0/primera-vuelta.csv) | [Descargar Parquet](https://github.com/davidduranibanez-max/datos-electorales-del-2025-elecciones-generales/releases/download/v1.0.0/primera-vuelta.parquet) |
| Segunda vuelta · 19 de octubre de 2025 | 35.253 | 28 | [Descargar CSV](https://github.com/davidduranibanez-max/datos-electorales-del-2025-elecciones-generales/releases/download/v1.0.0/segunda-vuelta.csv) | [Descargar Parquet](https://github.com/davidduranibanez-max/datos-electorales-del-2025-elecciones-generales/releases/download/v1.0.0/segunda-vuelta.parquet) |

Los CSV oficiales se conservan byte por byte, con codificación UTF‑8 y comas como separador. Pueden abrirse en una hoja de cálculo o importarse a una base de datos. Parquet guarda los mismos valores y columnas con tipos de datos y compresión Zstandard. Es más liviano y se puede consultar con DuckDB, pandas con PyArrow y otras herramientas de análisis. Los cuatro archivos también están en [`datos/`](datos/).

## Primera vuelta

Cada fila corresponde a una combinación de mesa y tipo de elección. La descarga del OEP contiene 35.253 registros presidenciales, 33.443 de diputaciones uninominales y 583 de diputaciones de circunscripciones especiales. Para calcular el resultado presidencial, filtra `Descripcion = 'PRESIDENTE'` antes de sumar. Una mesa puede aparecer en varias categorías, por lo que sumar todas las filas mezclaría votaciones distintas.

Para las filas presidenciales, los campos del OEP se leen así.

| Campo | Organización política |
| --- | --- |
| `Voto1` | AP |
| `Voto2` | LYP ADN |
| `Voto3` | APB-Súmate |
| `Voto5` | Libre |
| `Voto6` | Fuerza del Pueblo |
| `Voto7` | MAS-IPSP |
| `Voto9` | Unidad |
| `Voto10` | PDC |

Los campos restantes de la serie `Voto1` a `Voto12` se conservan tal como aparecen en la fuente, incluidos los que suman cero en la categoría presidencial. La exportación contiene 5.356.534 votos presidenciales válidos y 6.900.418 emitidos.

## Segunda vuelta

Cada fila corresponde a una mesa para la elección de presidente y vicepresidente. Las columnas `PDC` y `LIBRE` registran los votos de las dos candidaturas. La exportación suma 3.519.534 votos para el PDC y 2.884.661 para Libre, con 6.404.195 votos válidos y 6.771.811 emitidos.

En ambas vueltas, las columnas `Codigo*` y `Nombre*` identifican la ubicación y el recinto, según corresponda. `CodigoMesa` identifica la mesa e `InscritosHabilitados` registra el número de personas habilitadas. Los campos finales conservan los conteos de votos válidos, blancos, nulos y emitidos como aparecen en el archivo del OEP.

## Fuente y verificación

El productor de los datos es el Órgano Electoral Plurinacional (OEP), a través del sistema de cómputo oficial del Tribunal Supremo Electoral (TSE). Las copias CSV se obtuvieron con la opción **Descarga de Resultados** de cada portal. Los archivos Parquet se generaron para este repositorio.

| Vuelta | Portal del cómputo | Archivo de origen del OEP | Fecha de corte del archivo (UTC) |
| --- | --- | --- | --- |
| Primera | [Cómputo oficial de primera vuelta](https://computo2025-1v.oep.org.bo/) | `EG2025_20250824_235619_5976286028509320003.csv` | 24 de agosto de 2025, 23:56:19 |
| Segunda | [Cómputo oficial de segunda vuelta](https://computo2025-2v.oep.org.bo/) | `EG2025_2v_20251026_235911_6311285959951043675.csv` | 26 de octubre de 2025, 23:59:11 |

Las referencias documentales son el [Acta de Cómputo Nacional de primera vuelta](https://web.oep.org.bo/wp-content/uploads/2025/08/ACTA-DE-COMPUTO-OFICIAL-2025.pdf) y la [publicación oficial de resultados de segunda vuelta, que incluye el acta nacional](https://web.oep.org.bo/wp-content/uploads/2025/11/31-10-2025-separata-Revisado.pdf#page=2).

Se comprobó el MD5 informado por el OEP para los dos CSV y se compararon todas las filas y columnas de cada Parquet con su CSV. Las siguientes sumas SHA‑256 permiten comprobar las descargas.

| Archivo | SHA‑256 |
| --- | --- |
| `primera-vuelta.csv` | `ab40fba97a05e29323fbc77b69ad47a46ba5eaa341f8d19d31617e3d82ef9d55` |
| `primera-vuelta.parquet` | `def248619bd17f5e49a352edfe4af3600320d989e0b24a578e17d20b74ce96a4` |
| `segunda-vuelta.csv` | `4277682b1facb16812644e6e5975d6eb9e6c59b5525da7bb090fdeabafb77eb9` |
| `segunda-vuelta.parquet` | `cee79b269fb4e0ab1a754612a8d619ab75cd296e73ac5f15cec6346fe19e0042` |
