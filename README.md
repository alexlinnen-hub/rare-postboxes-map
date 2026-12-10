# Agents of the Crown: Britain's rarest royal postbox race

An interactive map of UK postboxes bearing the royal cyphers of **Edward VIII** (EVIIIR, 1936) and **Charles III** (CIIIR, from July 2024), with photos taken by the family.

Live page: https://agentsofthecrown.co.uk

## Data

- Postbox locations: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the Open Database Licence (ODbL). Downloaded 10 December 2026.
- Area names: [postcodes.io](https://postcodes.io), built on Office for National Statistics and Ordnance Survey open data.
- OpenStreetMap is mapped by volunteers, so some surviving boxes are missing.

## Adding photos

Put the photo files in the `photos/` folder, then add one entry per photo to the `pj` JSON block near the bottom of `index.html`:

```json
{"box": "C_53.0824_-1.4454", "src": "photos/de55-379d.jpg", "name": "Gran", "at": "2026-12-09", "note": "Outside the old post office"}
```

`box` is the king's letter (E or C), the latitude and the longitude, joined with underscores, exactly as they appear in the page's data.
