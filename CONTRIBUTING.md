# Cómo contribuir

Gracias por querer mejorar este programa. Antes de proponer cambios lee [AGENTS.md](AGENTS.md), el [estándar pedagógico](docs/ESTANDAR-PEDAGOGICO.md), la [gobernanza curricular](docs/GOBERNANZA-CURRICULAR.md) y el [prompt maestro](PROMPT-MAESTRO.md).

## Tipos de aporte

| Aporte | Cómo |
|---|---|
| Error en un título, ruta o documento | Issue con la plantilla *Corrección* |
| Fuente oficial nueva o desactualizada | Issue con la plantilla *Fuente* (URL, organismo, fecha, jurisdicción) |
| Propuesta curricular (nueva clase, cambio de alcance) | Issue con la plantilla *Propuesta curricular* y justificación pedagógica |
| Desarrollo de una clase | Pull request de **una clase o lote pequeño** siguiendo el estándar |

## Reglas clave

1. **Identificadores estables.** No renumeres bloques ni clases globalmente; los cambios de estructura se justifican y registran según la gobernanza.
2. **No uniformes** artificialmente la cantidad de clases por bloque.
3. **Nada inventado:** fuentes verificables con fecha de consulta; datos sintéticos rotulados como tales.
4. **Seguridad:** sin procedimientos para intervenir instalaciones energizadas, sin contenido nuclear sensible ni instrucciones peligrosas improvisadas.
5. **No declares finalizado** lo que solo está esquematizado; el estado `preliminary` solo cambia tras revisión registrada.
6. **Datos derivados:** edita `data/catalog.json` y regenera con `python3 scripts/refresh_indexes.py`; no edites a mano `data/catalog.csv` ni `viewer/catalog.js`.

## Antes de abrir el pull request

```bash
python3 scripts/validate.py
```

Debe terminar con `OK`. La CI repetirá la comprobación.

## Estilo

- Español de Chile, claro y formal; definiciones simples y técnicas.
- Unidades del SI (J, W, kWh, MW, V, A) con conversión explícita y moneda indicada.
- Normas y tarifas con versión consolidada, jurisdicción y fecha de consulta.

Al contribuir aceptas que tu aporte se publique bajo las licencias del repositorio ([contenido](LICENSE-CONTENT.md), [código](LICENSE)) y te comprometes con el [código de conducta](CODE_OF_CONDUCT.md).
