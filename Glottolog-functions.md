This package is based on the [Glottolog database (v. 2.7)](http://glottolog.org/), so `lingtypology` have some functions to get data from that database.
### Comand name's syntax
Most of all functions in `lingtypology` have the same syntax: **what you need.what you have**. Most of them are based on _languoid name_.
* **aff.lang()** — get affiliation by languoid
* **area.lang()** — get macro area by languoid
* **country.lang()** — get country by languoid
* **iso.lang()** — get ISO 639-3 code by languoid
* **lat.lang()** — get latitude by languoid
* **long.lang()** — get longitude by languoid
Some of them help to define a vector of languoids.
* **lang.aff()** — get affiliation by languoid
* **lang.iso()** — get languoid by ISO 639-3 code
The most important function creates an interactive map based on features and languoids sets.
* **map.feature()**