This package is based on the [Glottolog database (v. 2.7)](http://glottolog.org/), so `lingtypology` has some functions to get data from that database. Since language and dialect are problematic terms, there is a term _languoid_,that is used instead.
### 1.1 Command name's syntax
Most of all functions in `lingtypology` have the same syntax: **what you need.what you have**. Most of them are based on _languoid name_.
* **aff.lang()** — get affiliation by languoid
* **area.lang()** — get macro area by languoid
* **country.lang()** — get country by languoid
* **iso.lang()** — get ISO 639-3 code by languoid
* **lat.lang()** — get latitude by languoid
* **long.lang()** — get longitude by languoid

Some of them help to define a vector of languoids.
* **lang.aff()** — get languoid by affiliation
* **lang.iso()** — get languoid by ISO 639-3 code

Another important functionality is creating interactive maps based on features and languoids sets (see the [the next section](https://github.com/agricolamz/lingtypology/wiki/2.-Creating-maps))
* **map.feature()**

[Glottolog database (v. 2.7)](http://glottolog.org/) provides 'lingtypology' with  languoid names, ISO codes, genealogical affiliation, macro area, countries, and coordinates have been taken.

## 1.2 Using base functions
All functions introduced in the previous section are regular functions, so you can get into them
* a regular string
```R
iso.lang("Adyghe")
[1] "ady"
lang.iso("ady")
[1] "Adyghe"
country.lang("Adyghe")
[1] "Turkey, United States, Israel, Australia, Egypt, Macedonia, France, Russian Federation, Netherlands, Germany, Syria, Jordan, Iraq"
lang.aff("Abkhaz-Adyge")
[1] "Abkhazian" "Abaza"     "Adyghe"   "Kabardian" "Ubykh" 
```
* a vector of strings
```R
area.lang(c("Adyghe", "Aduge"))
[1] "Eurasia" "Africa"
lang <- c("Adyghe", "Russian")
aff.lang(lang)
[1] "Abkhaz-Adyge, Circassian"  "Indo-European, Balto-Slavic, Slavic, East Slavic"
```
*  other functions. For example, lets try to get vector of ISO codes for East Slavic languages
```R
iso.lang(lang.aff("East Slavic"))
[1] "bel" "orv" "rue" "rus" "ukr"
```
Behavior of the most functions is rather predictable. But the function `country.lang`  has an additional feature. By default this function takes a vector of languages and returns a vector of countries.  But if you set argument `intersection = TRUE`,  then the function returns a vector of countries, where all languoids from the query are spoken.
```R
country.lang(c("Udi", "Laz"))
[1] "Russian Federation (Asia), Georgia, Azerbaijan, Turkmenistan"   
[2] "Turkey, Georgia, France, United States, Germany, Belgium"
country.lang(c("Udi", "Laz"), intersection = TRUE)
[1] "Georgia"
```
## 1.3 Spell Checker: look carefully at warnings!
There are some functions that take country names as an input. Unfortunately, some countries have alternative names, so it is better to save users trouble and let them not to figure out exact name stored in database: _Ivory Coast_ or _Cote d'Ivoire_. So all official country names and standard abbreviations are stored in database:
```R
lang.country("Cape Verde")
[1] "Kabuverdianu" "Portuguese"
lang.country("Cabo Verde")
[1] "Kabuverdianu" "Portuguese" 
head(lang.country("UK"))
[1] "Ta'izzi-Adeni Arabic"  "Antigua and Barbuda Creole English" "Assyrian Neo-Aramaic"  "Old English (ca. 450-1100)"  "Moroccan Arabic" "Bengali"     
```
All functions which take languoid vector are enriched with some kind of a spell checker. If a languoid from a query is absent  in the database, functions return a warning message containing a set of candidates with the minimal Levenshtein distance from the languoid from the query.
```R
aff.lang("Adyge")
[1] NA
# Warning message:
# In is.glottolog(x[i], response = T) :
# Languoid Adyge is absent in our database. Did you mean Aduge, Adyghe?
```

## 1.4 Changes in the glottolog database
Unfortunately, [Glottolog database (v. 2.7)](http://glottolog.org/) is not perfect, so it have been partly changed. Here are some changes:
* Added some Dargwa languages: Chirag, Cudaxar, Itsari, Kajtak, Kubachi, Tanti, Mehweb. Dargwa language is steel in database, so one can use Dargwa or any Dargwa language listed above. (07.09.2016)
* Tabassaran is renamed Tabasaran (07.09.2016)
* Added coordinates to Silesian and Slavomolisano (11.09.2016)
* North Azerbaijani is renamed Azerbaijani. Added some Dargwa languages: Amuzgi-Shiri, Gapshima, North-Dargwa, Verhnevurkunskij. Added some Avar dialects: Avar (Andalal), Avar (Antsukh), Avar (Batlukh), Avar (Gid), Avar (Karah), Avar (Karata), Avar (Zakatal)  (11.12.2016)
