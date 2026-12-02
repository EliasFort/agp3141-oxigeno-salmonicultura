# agp3141-oxigeno-salmonicultura

Proyecto final del curso AGP3141 *Visualización y Análisis de Datos Medioambientales* (MAGEA, UC).

**Sitio web del proyecto:** <https://eliasfort.github.io/agp3141-oxigeno-salmonicultura/>

**Pregunta:** ¿qué condiciones del agua (temperatura, oxígeno disuelto, algas) anteceden a los episodios de mortalidad de salmones en Los Lagos?

## Por qué esta pregunta

El salmón es el segundo producto más exportado de Chile, después del cobre, y casi todo crece en jaulas en el mar interior del sur. Los peces no pueden escapar si el agua se queda sin oxígeno. Ya hubo mortalidades masivas por eso en la zona, por ejemplo en un centro del estuario de Reloncaví (Cochamó) en mayo de 2022. El IFOP publica cada hora lo que miden sus boyas junto a las salmoneras, pero esos datos casi no se cruzan con la mortalidad. Este proyecto hace ese cruce con datos públicos y con una solicitud de transparencia a Sernapesca.

## Los tres hallazgos

1. **¿Dónde y cuándo baja el oxígeno?** En la sonda profunda de las boyas del continente, sobre todo en otoño e invierno. En Chiloé casi nunca baja de 5 mg/L. El estuario de Reloncaví (ACS1) es el caso extremo: en 2026 pasó 138 días con menos de 4 mg/L (promedio diario), contra 5 días en 2024 y 0 en 2025. En mayo y junio de 2026 promedió 3,3 mg/L, cerca del límite de tolerancia del salmón a esa temperatura (Remen et al., 2013).
2. **¿La temperatura explica el oxígeno?** Solo en Reloncaví: cada grado más se asocia con unos 1,9 mg/L menos de oxígeno (R² = 0,40). En las otras boyas explica como máximo el 6 %. Además, la caída de 2026 no se explica por el calor: en mayo y junio de ese año el oxígeno estuvo muy por debajo de lo que predice la temperatura.
3. **¿Coincide con la mortalidad?** En el continente, sí: los meses con menos oxígeno profundo tienen más mortalidad por causa ambiental (Spearman: Hualaihué ρ = −0,62; Chaitén ρ = −0,64; Cochamó ρ = −0,41; todas con p < 0,05). En julio de 2026 la mortalidad ambiental de Cochamó llegó a 1,45 % de los peces, cuando un mes normal es 0,02 %. En Chiloé la mortalidad ambiental sigue otro calendario: ocurre en primavera-verano, con oxígeno normal, y se asocia a agua más cálida (Puqueldón, ρ = 0,61) o a más fluorescencia de algas (Queilén, ρ = 0,50).

## Datos

| Fuente | Contenido | Estado |
|---|---|---|
| IFOP, sistema de monitoreo de las ACS ([API pública](https://acs.ifop.cl/api/docs/public/)) | 5 boyas de Los Lagos: promedios horarios de 13 variables (`datos/brutos/ifop_<boya>_horario.csv`) | Descargado (hasta sept. 2026) |
| Sernapesca, vía Ley de Transparencia (solicitud AH010T0009768, ORD. DN-05691/2026) | Mortalidad semanal de salmónidos por comuna, especie y causa (ene 2017 a sept 2026) y existencias mensuales por comuna (hasta ago 2026), en `datos/brutos/sernapesca/` | Recibido. El Excel de mortalidad pesa ~200 MB y no se sube a GitHub; su versión agregada está en `datos/procesados/` |
| Hecho a mano | Zona de cada boya (`datos/brutos/boyas_metadata.csv`) | Listo |

La columna `boya` es la llave que une las tablas de las boyas. Pedí la mortalidad por agrupación de concesiones, pero Sernapesca la entregó por comuna. Por eso cada boya se asigna a la comuna donde está instalada: ACS1 → Cochamó, ACS17A → Hualaihué, ACS16 → Chaitén, ACS10A → Puqueldón y ACS11 → Queilén.

El **diccionario de datos** (nombre, etiqueta, tipo, unidad, valores válidos y cómo se marcan los faltantes de cada variable) está en [`datos/diccionario_datos.csv`](datos/diccionario_datos.csv).

### Boyas (de norte a sur)

| Boya | Zona | Datos desde | Horas con datos válidos |
|---|---|---|---|
| ACS1 | Estuario de Reloncaví | dic 2023 | 94 % |
| ACS16 | Golfo de Ancud, costa continental | dic 2024 | 69 % |
| ACS17A | Hornopirén | dic 2024 | 85 % |
| ACS10A | Chiloé central | nov 2022 | 88 % |
| ACS11 | Sur de Chiloé | dic 2024 | 94 % |

## Estructura

```
agp3141-oxigeno-salmonicultura/
├── datos/
│   ├── brutos/                  # tal como vienen de la fuente; no se editan
│   ├── procesados/              # generados por los scripts (se pueden borrar y regenerar)
│   └── diccionario_datos.csv    # diccionario de las variables
├── scripts/
│   ├── 01-eda.py                # EDA y datos ausentes de la ACS10A
│   ├── 02-limpieza-boyas.py     # limpia las 5 boyas, las une y pasa a formato largo
│   ├── 03-modelos-por-boya.py   # un modelo lineal por boya y por estación
│   ├── 04-diccionario-validacion.py      # mini diccionario y función de validación
│   ├── 05-sernapesca.py                  # lee los Excel de Sernapesca y los pasa a CSV
│   └── 06-cruce-boyas-mortalidad.py      # condiciones de cada boya vs. mortalidad de su comuna
├── informe/
│   ├── index.qmd                # código fuente del sitio (Quarto + Python)
│   ├── estilo.css               # estilo del sitio
│   └── _quarto.yml              # le dice a Quarto que publique en docs/
├── docs/
│   └── index.html               # el sitio ya generado (lo publica GitHub Pages)
├── figuras/                     # figuras estáticas de los scripts
├── requirements.txt             # ambiente de Python con versiones fijas
└── README.md
```

## Cómo reproducir

Con Python 3.13 y [Quarto](https://quarto.org) instalados, desde la carpeta raíz:

```
python -m venv .venv
.venv\Scripts\activate            # Windows (en Mac o Linux: source .venv/bin/activate)
pip install -r requirements.txt
python scripts/01-eda.py
python scripts/02-limpieza-boyas.py
python scripts/03-modelos-por-boya.py
python scripts/04-diccionario-validacion.py
python scripts/05-sernapesca.py
python scripts/06-cruce-boyas-mortalidad.py
quarto render informe
```

Cada script lee solo de `datos/` y escribe en `datos/procesados/` y `figuras/`. El script 05 necesita los Excel de Sernapesca en `datos/brutos/sernapesca/`; como el de mortalidad no está en GitHub, quien clone el repositorio puede saltarse ese paso, porque sus resultados ya están en `datos/procesados/`. El último comando genera `docs/index.html`, que es el sitio.

## Decisiones de limpieza

- La API entrega solo las horas con algún dato. Las horas vacías se recrean para que queden como NA.
- Los valores físicamente imposibles (por ejemplo, oxígeno de 6.527 mg/L o agua a 33 °C) se convierten a NA, sin borrar la fila. Los rangos están al inicio de `02-limpieza-boyas.py` y en el diccionario.
- En las boyas de la costa continental (ACS1, ACS16 y ACS17A) se acepta salinidad superficial desde 1 PSU, porque reciben agua de ríos. En Chiloé el mínimo es 15 PSU.
- En la ACS17A los primeros 19 días (30 dic 2024 al 17 ene 2025) tienen temperaturas profundas de 15 °C, que no calzan con el resto de la serie. Probablemente corresponden a la instalación de la boya. Siguen en `datos/procesados/`, pero el sitio los excluye. Por eso el modelo de `03-modelos-por-boya.py` da R² = 0,32 en ACS17A, y sin esos días la relación prácticamente desaparece.
- Mortalidad: tasa mensual = peces muertos por causa *Ambiental* / existencias de la comuna ese mes × 100. Las semanas que cruzan dos meses se reparten según sus días. Solo se usan los meses con al menos 15 días de datos de oxígeno.

## Limitaciones

- Hay pocos meses por boya para el cruce con mortalidad: entre 17 y 42.
- Una boya representa a toda su comuna.
- La causa "Ambiental" no separa la falta de oxígeno de las floraciones de algas.
- La fluorescencia es un indicador indirecto de algas: no distingue especies nocivas de inofensivas.
- Son asociaciones, no pruebas de que el oxígeno cause la mortalidad.

## Uso de IA

Usé Claude (Anthropic) para buscar fuentes de datos, redactar la solicitud a Sernapesca, escribir y revisar el código de los scripts y del sitio, y ordenar los textos. Las preguntas, la elección de datos, las decisiones de limpieza y la interpretación de los resultados son mías.
