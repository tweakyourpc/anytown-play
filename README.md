# Anytown, USA

![Anytown, USA: real America, remixed](hero.jpg)

**[Play in your browser](https://tweakyourpc.github.io/anytown-play/)** (Chrome
recommended)

Real America, remixed, in a single 2.7 MB HTML file. Explore a small American
town from orbit down to boot leather, then search any place in the US and drive
there. The streets come from OpenStreetMap, the sky is tonight's real sky, the
weather is the weather outside right now, and the radio plays real local stations.

No wanted level, no wallet, no score. Neighbors remember you, ask small favors
and point you somewhere worth seeing.

This repository holds only the playable build: `index.html` is the whole game.
You can also download it and open it locally. Anytown, Washington, DC and a
bundled Tipton, Iowa map work offline.

## Controls

WASD moves or drives · F talks, enters or exits · Space brakes · V changes camera
· O rises to Orbit · F2 chooses a town · M opens directions · F5 launches the drone
· P opens Flights · L lists nearby landmarks · Esc opens settings

## Credits and thanks

- Three.js, Mapbox Vector Tile and Point Geometry, pbf and esbuild. License
  notices ship inside the HTML. Sky, article lookup and aircraft work draw on
  Vertex City under its [MIT license](VERTEX-CITY.md).
- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
  (ODbL), via [OpenFreeMap](https://openfreemap.org/) and
  [OpenMapTiles](https://openmaptiles.org/). See [OSM attribution](OSM-ATTRIBUTION.md).
  The Sarasota sample uses Sarasota County GIS and USGS 3DEP data.
- [Open-Meteo](https://open-meteo.com/) and [GeoNames](https://www.geonames.org/)
  (CC BY 4.0), the National Weather Service, [adsb.lol](https://www.adsb.lol/)
  (ODbL 1.0), Radio Browser, and Wikipedia and Wikidata contributors (CC BY-SA 4.0).

Thank you to everyone who builds in the open.

## Privacy

Progress and preferences stay in your browser. Network features send search terms
or rounded game coordinates to the providers above. The game never asks for your
location. Live aircraft need the optional local server; the built-in projected
flight pack works anywhere.
