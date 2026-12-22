# Degrees of Certainty

**Can you take pole position?** A geography game for one to six players or teams.

Two cities. Which is closer to its pole, north or south? Pick one, bet your baubles, and watch the globe decide.

## Files

- `index.html`: the game screens, scoring display and sound
- `globe.js`: the 3D globe
- `picker.js`: question picker and bets
- `cities.js`: the 123 cities, facts and people
- `cities.es.js`, `cities.hu.js`, `cities.uk.js`: Spanish, Hungarian and Ukrainian city text
- `lang.js`: all other text in English, Spanish, Hungarian and Ukrainian
- `land.js`: coastlines shown until the imagery loads
- `version.json`: the current version; change it with every release so open copies update themselves
- `vendor/`: three.js (MIT licence)

No build step. To run it locally, serve this folder with any web server.

## Sources

Imagery: Esri World Imagery. Coastlines: Natural Earth. Population: GeoNames (CC BY).

Created by Jason Sawle
