# New Meridian

A complete fictional American city as 3D models: about 102,000 buildings on an 11 x 9 km map, with streets, highways, bridges,
rail, parks, a port and an airport. New York is the main model, with a Chicago-style Loop, a Washington-style capital district and
suburbs.

![New Meridian from the harbour](docs/new-meridian.jpg)

## Look around

`index.html` walks and flies through the city, on a phone or a computer. Any static file server works:

```bash
npm start            # python3 -m http.server 8080
# then open http://localhost:8080
```

Phone: left stick to move, drag to look, arrows for up and down, menu to jump between districts.

## What is where

| Path | What it is |
|---|---|
| `assets/city/` | The city: districts, roads, bridges, parks, landmarks and 674 reusable models. [How it is organised and how to load it](assets/city/README.md) |
| `assets/city/ASSET_SOURCES.md` | Where every model comes from, with licences |
| `index.html` | The viewer, also an example of how to load the city in three.js |
| `tools/city/` | Scripts that build the models and lay out the city. Not needed to use it |
| `vendor/` | three.js, MIT licensed (`vendor/THREE-LICENSE`) |
