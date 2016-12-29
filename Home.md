## What is lingtypology?
The `lingtypology` package connects R with the [Glottolog database (v. 2.7)](http://glottolog.org/) and provides an additional functionality for linguistic typology. The Glottolog database contains a catalogue of the world's languages. This package helps researchers to make linguistic maps, using the philosophy of [the Cross-Linguistic Linked Data project](http://clld.org/), which is creating uniform access to linguistic data across publications. This package is based on the [`leaflet' package](https://rstudio.github.io/leaflet/), so `lingtypology` is a package for interactive linguistic cartography.
![](http://web-corpora.net/~agricolamz/maps/lingtypology/6.jpeg)

## Installation
Get the stable version from CRAN:
```R
install.packages("lingtypology")
```
… or get the development version from GitHub:
```R
install.packages("devtools")
devtools::install_github("agricolamz/lingtypology", dependencies = TRUE)
```
Load package:
```R
library(lingtypology)
```