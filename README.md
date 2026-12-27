<div align="center">

# ⚡ Programa Integral de Energía, Ingeniería Energética, Sistemas Eléctricos y Transición Energética

## **30 bloques · 368 clases previstas · 5 áreas · 11 rutas**

**De entender qué es la energía a planificar, operar y regular un sistema eléctrico: un currículo abierto en español, situado en Chile.**
Fuentes, conversión, generación, almacenamiento, redes, usos finales, eficiencia, mercados, regulación, seguridad, digitalización y transición energética.

[![Validación](https://github.com/vladimiracunadev-create/integral-energy-and-energy-systems-program/actions/workflows/validate.yml/badge.svg)](https://github.com/vladimiracunadev-create/integral-energy-and-energy-systems-program/actions/workflows/validate.yml)

[![Versión](https://img.shields.io/badge/versión-0.1.0-e67e22?style=for-the-badge)](CHANGELOG.md)
[![Clases](https://img.shields.io/badge/clases-368%20·%2030%20bloques-15803d?style=for-the-badge)](docs/CATALOGO.md)
[![Estado](https://img.shields.io/badge/estado-diseño%20curricular%20preliminar-a16207?style=for-the-badge)](#-estado-honesto)
[![Idioma](https://img.shields.io/badge/idioma-español%20de%20Chile-7c3aed?style=for-the-badge)](docs/RUTAS-PROFESIONALES.md)
[![Python](https://img.shields.io/badge/python-3.10%2B%20sin%20dependencias-3776ab?style=for-the-badge)](scripts/)
[![Contenido](https://img.shields.io/badge/contenido-CC%20BY--NC--SA%204.0-0f766e?style=for-the-badge)](LICENSE-CONTENT.md)
[![Código](https://img.shields.io/badge/código-MIT-3fb950?style=for-the-badge)](LICENSE)

[🖥️ Visor](https://vladimiracunadev-create.github.io/integral-energy-and-energy-systems-program/) ·
[🗺️ Catálogo](docs/CATALOGO.md) ·
[🧭 Rutas](docs/RUTAS-PROFESIONALES.md) ·
[📖 Glosario](docs/GLOSARIO.md) ·
[📐 Estándar](docs/ESTANDAR-PEDAGOGICO.md) ·
[🏛️ Fuentes](docs/REFERENCIAS-PRELIMINARES.md) ·
[⚖️ Gobernanza](docs/GOBERNANZA-CURRICULAR.md) ·
[🛣️ Roadmap](ROADMAP.md) ·
[🤝 Contribuir](CONTRIBUTING.md)

</div>

---

> [!IMPORTANT]
> Es un programa de **aprendizaje y autoestudio**. No reemplaza una carrera acreditada, no acredita habilitación eléctrica ni licencias de instalador, no autoriza intervenciones en instalaciones energizadas y no entrega procedimientos nucleares sensibles. Ver [seguridad del contenido](SECURITY.md#seguridad-del-contenido).

> [!NOTE]
> <a id="-estado-honesto"></a>**Estado honesto (2026-12-27):** la malla está diseñada —30 bloques y 368 fichas, con identificadores estables y enlaces anterior/siguiente— dentro de la versión **0.1.0 preliminar**. **Todavía no hay clases redactadas**: cada ficha define alcance y desarrollo pendiente, no contenido final. No hay clases de 5.000 palabras, certificaciones, software industrial ni laboratorios operativos. Ver [hoja de ruta](ROADMAP.md).

## 🎯 Qué es

Un **currículo integral de energía** para cualquier persona: quien quiere entender su cuenta de luz, quien opera o mantiene instalaciones, quien diseña redes, plantas térmicas o proyectos renovables, y quien investiga o regula el sistema.

Sigue el **recorrido completo de la energía**: desde el recurso y su conversión hasta el uso final, el mercado, el ambiente y la política.

| Rasgo | Cómo se aplica |
|---|---|
| 🌍 **Universal** | Rutas desde la alfabetización energética hasta la investigación, sin exigir título ni laboratorio para empezar |
| 🇨🇱 **Situado en Chile** | Mercado eléctrico, tarifas, regulación e instituciones chilenas; comparaciones internacionales contextualizadas |
| 🔗 **Sistémico** | Física, electricidad, fuentes, almacenamiento, redes, edificios, industria, movilidad, economía, ambiente y digitalización |
| 🧭 **Selectivo** | 11 rutas eligen bloques por perfil: nadie necesita las 368 clases |
| 🔎 **Verificable** | Fuentes candidatas por verificar con fecha; nada se afirma sin evidencia |
| 🔌 **Sin dependencias** | Visor local sin servidor ni Internet; validadores en Python estándar |

## 📜 Reglas que no se negocian

| Regla | Qué significa |
|---|---|
| 🔢 Identificadores estables | `B14-C01` es el bloque 14, clase 1; no se renumera globalmente |
| 📐 Bloques de tamaño real | Entre 10 y 13 clases según la profundidad del tema; sin uniformar artificialmente |
| 🚫 Nada inventado | Sin fuente oficial o científica verificable, la afirmación queda pendiente |
| ⚡ Seguridad primero | Sin procedimientos para intervenir instalaciones energizadas ni contenido nuclear sensible |
| ⚖️ Obligación ≠ recomendación | Normas y tarifas se citan con jurisdicción, versión y fecha de vigencia |
| ✅ Esquema ≠ desarrollo | Una ficha preliminar no es una clase finalizada ni validada |

Las reglas completas están en [AGENTS.md](AGENTS.md), el [estándar pedagógico](docs/ESTANDAR-PEDAGOGICO.md) y la [gobernanza curricular](docs/GOBERNANZA-CURRICULAR.md).

## 🗺️ Las cinco áreas

```mermaid
flowchart LR
    A["Fundamentos<br/>B01–B06"] --> B["Fuentes, conversión y portadores<br/>B07–B16"]
    B --> C["Sistemas eléctricos y usos finales<br/>B17–B21"]
    C --> D["Mercado, economía, ambiente y seguridad<br/>B22–B25"]
    C --> E["Digitalización, política e investigación<br/>B26–B30"]
    D --> E
```

### 📘 Los 30 bloques

Cada enlace abre el índice del bloque con sus fichas.

| Área | Bloque | Tema | Clases |
|---|---|---|:-:|
| **Fundamentos científicos y de ingeniería** (72) | B01 | [Alfabetización energética y vida cotidiana](curriculum/B01/README.md) | 10 |
|  | B02 | [Matemáticas y medición para ingeniería energética](curriculum/B02/README.md) | 12 |
|  | B03 | [Mecánica, termodinámica y transferencia de calor](curriculum/B03/README.md) | 13 |
|  | B04 | [Electricidad, magnetismo y circuitos](curriculum/B04/README.md) | 13 |
|  | B05 | [Electrónica de potencia, control y conversión](curriculum/B05/README.md) | 12 |
|  | B06 | [Recursos energéticos, geografía y planificación territorial](curriculum/B06/README.md) | 12 |
| **Fuentes, conversión y portadores** (121) | B07 | [Combustibles fósiles y sistemas térmicos](curriculum/B07/README.md) | 12 |
|  | B08 | [Energía solar fotovoltaica](curriculum/B08/README.md) | 13 |
|  | B09 | [Energía solar térmica y concentración](curriculum/B09/README.md) | 11 |
|  | B10 | [Energía eólica terrestre y marina](curriculum/B10/README.md) | 13 |
|  | B11 | [Hidroelectricidad, energía marina y sistemas hídricos](curriculum/B11/README.md) | 12 |
|  | B12 | [Geotermia, geología y aprovechamiento térmico](curriculum/B12/README.md) | 11 |
|  | B13 | [Bioenergía, biomasa y residuos](curriculum/B13/README.md) | 12 |
|  | B14 | [Energía nuclear, ciencia y seguridad](curriculum/B14/README.md) | 12 |
|  | B15 | [Hidrógeno, amoníaco y portadores energéticos](curriculum/B15/README.md) | 12 |
|  | B16 | [Almacenamiento electroquímico, térmico y mecánico](curriculum/B16/README.md) | 13 |
| **Sistemas eléctricos y usos finales** (63) | B17 | [Generación, despacho y sistemas eléctricos de potencia](curriculum/B17/README.md) | 13 |
|  | B18 | [Transmisión, distribución y redes inteligentes](curriculum/B18/README.md) | 13 |
|  | B19 | [Edificios, vivienda y eficiencia energética](curriculum/B19/README.md) | 13 |
|  | B20 | [Eficiencia industrial, calor y gestión energética](curriculum/B20/README.md) | 12 |
|  | B21 | [Movilidad, transporte y logística energética](curriculum/B21/README.md) | 12 |
| **Mercado, economía, ambiente y seguridad** (51) | B22 | [Mercados, regulación eléctrica y tarifas en Chile](curriculum/B22/README.md) | 13 |
|  | B23 | [Economía, finanzas y desarrollo de proyectos energéticos](curriculum/B23/README.md) | 13 |
|  | B24 | [Medio ambiente, clima y transición justa](curriculum/B24/README.md) | 13 |
|  | B25 | [Seguridad, mantenimiento y salud ocupacional](curriculum/B25/README.md) | 12 |
| **Digitalización, política e investigación** (61) | B26 | [Instrumentación, automatización y operación digital](curriculum/B26/README.md) | 12 |
|  | B27 | [Programación, modelación y computación energética](curriculum/B27/README.md) | 13 |
|  | B28 | [IA, robótica y sistemas energéticos inteligentes](curriculum/B28/README.md) | 13 |
|  | B29 | [Política energética, integración regional y resiliencia](curriculum/B29/README.md) | 11 |
|  | B30 | [Investigación y proyectos integradores energéticos](curriculum/B30/README.md) | 12 |
| **Total** | **30** | | **368** |

Los datos estructurados están en [catalog.json](data/catalog.json) · [catalog.csv](data/catalog.csv) y el listado legible en el [catálogo](docs/CATALOGO.md).

## 🧭 Rutas por perfil

Orientaciones adaptables, no acreditaciones. Detalle y bloques por ruta en [RUTAS-PROFESIONALES.md](docs/RUTAS-PROFESIONALES.md).

| Ruta | Nivel | Bloques |
|---|---|:-:|
| Alfabetización energética y ciudadanía | Inicial | 8 |
| Usuario doméstico y gestor de consumo | Inicial | 7 |
| Técnico energético, eléctrico o mantenimiento | Práctica habilitada | 12 |
| Ingeniero eléctrico y especialista en redes | Profesional | 14 |
| Ingeniero térmico, mecánico o de procesos | Profesional | 16 |
| Desarrollador de renovables y almacenamiento | Profesional | 19 |
| Especialista en datos, IA y automatización energética | Profesional | 10 |
| Gestor de eficiencia, edificios y movilidad | Profesional | 12 |
| Analista de mercados, política y proyectos | Profesional | 16 |
| Emprendedor de servicios energéticos | Práctica formalizada | 10 |
| Investigador de sistemas energéticos | Avanzada | 30 |

## 📖 Glosario y fuentes

- [Glosario inicial](docs/GLOSARIO.md): 12 voces con versión simple y formal ([CSV](data/glossary.csv)).
- [Fuentes candidatas](docs/REFERENCIAS-PRELIMINARES.md): 8 conjuntos por verificar (Ministerio de Energía, CNE y otros), con bloques asociados.

## 🖥️ Visor local

Ábrelo en línea: <https://vladimiracunadev-create.github.io/integral-energy-and-energy-systems-program/>, o abre [`viewer/index.html`](viewer/index.html) en cualquier navegador: funciona sin servidor ni conexión.

## 🧪 Verificación

```bash
python3 scripts/validate.py          # integridad: bloques, clases, enlaces, rutas, CSV y visor
python3 scripts/refresh_indexes.py   # regenera solo índices derivados (CSV y visor)
```

No requiere paquetes externos. La [integración continua](.github/workflows/validate.yml) repite la validación en cada cambio.

## 📂 Estructura

```text
curriculum/B01…B30/   fichas por bloque (README.md + C01…Cnn.md)
data/                 catálogo JSON/CSV y glosario
docs/                 estándar, gobernanza, rutas, fuentes, licencias, hoja de ruta
scripts/              validate.py · refresh_indexes.py
viewer/               visor local sin dependencias
```

## 🔗 Programas relacionados

Este programa es autónomo y se conecta de forma conceptual con otros programas del mismo autor (minería y recursos minerales, forestal, marítimo, agricultura, meteorología). Ver [integración del ecosistema](docs/INTEGRACION-ECOSISTEMA.md).

## 🤝 Contribuir, soporte y licencias

- [Cómo contribuir](CONTRIBUTING.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Soporte](SUPPORT.md) · [Seguridad](SECURITY.md)
- [Citar este programa](CITATION.cff) · [Avisos de terceros](THIRD_PARTY_NOTICES.md) · [Marcas](TRADEMARKS.md)
- **Contenido educativo:** [CC BY-NC-SA 4.0](LICENSE-CONTENT.md) · **Código:** [MIT](LICENSE)

© 2026 Vladimir Acuña.
