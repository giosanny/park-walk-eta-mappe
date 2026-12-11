# Mappe pedonali per ParkWalk

Qui vivono le mappe che l'app **ParkWalk** scarica quando scegli un'area.
Niente server: `catalog.json` in questo repository e i file `.bin` come asset
delle Release.

## Come lo legge l'app

`https://raw.githubusercontent.com/giosanny/park-walk-eta-mappe/main/catalog.json`

```json
{
  "version": 1,
  "updated": "2026-12-11",
  "areas": [
    {
      "id": "rovereto",
      "name": "Rovereto",
      "description": "36634 nodi, 76424 archi",
      "bytes": 1356933,
      "url": "https://github.com/giosanny/park-walk-eta-mappe/releases/download/mappe-v1/rovereto.bin"
    }
  ]
}
```

L'app legge solo `areas[].id`, `name`, `bytes` e `url`, e prima di attivare il
file scaricato ne verifica la firma `PWEG1`: un `.bin` corrotto o un file
qualsiasi viene rifiutato.

## Formato del file `.bin`

Prodotto da `tools/build-foot-graph.mjs` nel repository dell'app. Little-endian:

```
"PWEG1\n"
<riga JSON di intestazione>\n      <- name, bbox, nodes, edges, baseSpeedMs
Int32[N]    latitudini  (gradi * 1e7)
Int32[N]    longitudini (gradi * 1e7)
Int32[N+1]  inizio archi per nodo (CSR)
Int32[M]    nodo di destinazione
Int32[M]    distanza in metri
Int32[M]    tempo a piedi in secondi
```

Gli archi sono in entrambe le direzioni e pesati per tempo, non per metri:
le scale valgono meno di un marciapiede.

## Dati

OpenStreetMap (ODbL). Estratti via Overpass, costruiti una volta sul PC.

## Aggiungere un'area

Nel repository dell'app:

```powershell
node tools\build-foot-graph.mjs --bbox "latMin,lonMin,latMax,lonMax" `
     --name "Nome" --out _data\mappe\nome.bin

node tools\catalog-from-maps.mjs --dir _data\mappe `
     --repo giosanny/park-walk-eta-mappe --tag mappe-v1 `
     --out _data\mappe\catalog.json

gh release upload mappe-v1 _data\mappe\nome.bin --repo giosanny/park-walk-eta-mappe --clobber
gh release upload mappe-v1 _data\mappe\catalog.json --repo giosanny/park-walk-eta-mappe --clobber
```

Se il catalogo cambia, si pusha `catalog.json` su `main`: l'app lo rilegge
ogni volta che apri *Scarica mappa*.
