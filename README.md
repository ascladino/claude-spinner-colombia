# 🇨🇴 claude-spinner-colombia

Un pack de **spinner verbs en español con sabor colombiano** para [Claude Code](https://claude.com/claude-code). Cambia los aburridos "Thinking…", "Analyzing…" por jerga de todas las regiones de Colombia mientras la IA trabaja.

> *Cacharreando…* · *Mamando gallo…* · *No joda, pensando…* · *Avemariando…* · *Joropeando…* · *Cocinando rondón en San Andrés…*

71 verbos y frases recorriendo el país: Huila, Tolima, Bogotá, Boyacá, Antioquia, Santander, Nariño, Valle del Cauca, Llanos Orientales, Costa Caribe, Pacífico, Amazonas y San Andrés.

## Requisitos

- Claude Code **≥ 2.1.23** (la opción `spinnerVerbs` no existe en versiones anteriores). Verificá con:
  ```bash
  claude --version
  ```

## Instalación

### Opción A — Reemplazar tu pack (solo verbos colombianos)

Copiá el contenido de [`spinner-colombia.json`](spinner-colombia.json) dentro de tu `~/.claude/settings.json`. El bloque se ve así:

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": ["Cacharreando", "Maquinando", "..."]
  }
}
```

- `"mode": "replace"` → usa **solo** estos verbos.
- `"mode": "append"` → los **mezcla** con los 185 de fábrica (en inglés).

### Opción B — Merge automático con `jq`

Si ya tenés un `settings.json` con otras configuraciones (modelo, tema, etc.), fusioná sin perder nada:

```bash
curl -sL https://raw.githubusercontent.com/ascladino/claude-spinner-colombia/main/spinner-colombia.json -o /tmp/spinner.json
jq -s '.[0] * .[1]' ~/.claude/settings.json /tmp/spinner.json > /tmp/merged.json \
  && mv /tmp/merged.json ~/.claude/settings.json
```

Después **reiniciá la sesión** de Claude Code para que tome los cambios.

## Los verbos por región

| Región | Ejemplos |
|--------|----------|
| **Genéricos / chistosos** | Cacharreando, Maquinando, Echándole cabeza, Berraqueando, Pilando, Recochando, Guayabeando, Catorceando, Haciendo vaca, Echando los perros |
| **Huila (opita)** | Achilando, Bambuqueando, Sanjuaneando, Asando lechona, Rajaleñando, Echando achiras, Guaqueando, Tamaleando |
| **Tolima** | Haciendo viudo de pescado, Bailando rajaleña tolimense, Tomando avena en Ibagué |
| **Bogotá (rolo)** | Embolatando, Camellando, Tomando tinto, Aguantando trancón, Mojándose en el aguacero, Friqueándose del frío |
| **Boyacá** | Sumerqueando, Calentándose con la ruana, Tomando chicha |
| **Antioquia (paisa)** | Avemariando, Parchando, Asando arepa e' chócolo |
| **Santander** | Comiendo hormiga culona, Poniéndose bravo como santandereano |
| **Nariño (pastuso)** | Asando cuy, Aguantando el achachay |
| **Valle del Cauca (caleño)** | Salseando, Comiendo cholao |
| **Llanos Orientales** | Joropeando, Coleando, Arriando ganado |
| **Costa Caribe** | Echando carreta, Janguiando, Cumbiambeando, Vallenateando, Bacaneando, Champeteando, No joda pensando, Erda calculando |
| **Pacífico / Chocó** | Currulando, Tomando viche |
| **Amazonas** | Pescando pirarucú, Remando por el Amazonas, Tomando mañoco con casabe, Espantando mosquitos en la selva |
| **San Andrés (raizal)** | Bailando calypso isleño, Cocinando rondón en San Andrés, Tomando agua de coco en la playa |

## Contribuir

¿Falta jerga de tu región o se te ocurrió una mejor? Abrí un *issue* o un *pull request* con tus verbos. Tips:

- Usá **gerundio** (`-ando` / `-iendo`) o frases que lean bien con los `…` que Claude Code añade al final.
- Mantené el buen humor y el respeto regional. 😄

## Licencia

[MIT](LICENSE) — usalo, copialo y compartilo libremente.
