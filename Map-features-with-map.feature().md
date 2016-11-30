## Base map
The most important part of this `lingtypology` package is the function `map.feature`. This function allows to produce maps similar to known projects within [the Cross-Linguistic Linked Data philosophy](http://clld.org/), such as [WALS](http://wals.info/) and [Glottolog](http://glottolog.org/):
```R
map.feature(c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"))
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/1.jpeg)

As it shown on the picture above, this function generates an interactive Leaflet map with a control box which allows users to toggle the visibility of any point. All specific points on the map have a pop-up box that appears when markers are clicked (more about editing pop-up boxes see [below](https://github.com/agricolamz/lingtypology/wiki/Map-my-features-with-map.feature()#set-pop-ups)). By default, there are languoid names linked to the glottolog site.

## Set features
The goal of this package is to help linguistic typologist with mapping language types. So the list of the languoids and corespondent features of the world's languages can be stored in `data.frame`:
```R
df <- data.frame(language = c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
                 features = c("polysynthetic", "polysynthetic", "fusional", "fusional", "fusional"))
df
#        language       features
# 1        Adyghe  polysynthetic
# 2     Kabardian  polysynthetic
# 3        Polish       fusional
# 4       Russian       fusional
# 5     Bulgarian       fusional
```
Now everything is prepared for a map:
```R
map.feature(languages = df$language, features = df$features)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/2.jpeg)

Like in most R functions, it is not necessary to name all arguments, so the same result can be obtained by:
 ```R
map.feature(df$language, df$features)
```
As it shown on the picture above, all points are grouped by feature, colored and counted. As before a pop-up box appears when markers are clicked. A control feature allows users to toggle the visibility of points grouped by feature.

There is a `title` argument for adding a title to the legend:
 ```R
map.feature(df$language, df$features, title = "morphological type")
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/3.jpeg)

## Set pop-up boxes
Sometimes it is good to add some additional features or information to pop-up boxes, e.g. language affiliation,  references or even examples. First step is creating a vector of strings in our dataframe:
```R
df$popup <- aff.lang(df$language)
```
The function `aff.lang()`  creates a vector of genealogical affiliations that can be easily mapped: 
```R
map.feature(languages = df$language, features = df$features, popup = df$popup)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/4.jpeg)

Like before, it is not necessary to name all arguments, so the same result can be obtained by this:
```R
map.feature(df$language, df$features, df$popup)
```
Pop-up strings can contain HTML tags, so it is easy to insert a link, couple of lines or table. Here is how pop-up boxes can demonstraint language examples:
```R
# change a df$popup vector
df$popup <- c ("sɐ s-ɐ-k'ʷɐ<br> 1sg 1sg.abs-dyn-go<br>'I go'",
               "sɐ s-o-k'ʷɐ<br> 1sg 1sg.abs-dyn-go<br>'I go'",
               "id-ę<br> go-1sg.npst<br> 'I go'",
               "ya id-u<br> 1sg go-1sg.npst <br> 'I go'",
               "id-a<br> go-1sg.prs<br> 'I go'")
# create a map
map.feature(df$language, df$features, df$popup)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/5.jpeg)

## Set coordinates
Users can set their own coordinates using arguments `latitude` and `longitude`. I will illustrate it with a dataset `circassian` built into a package `lingtypology`. This dataset comes from fieldworks during the 2011-2016 and contains a list of Circassian villages
```R
map.feature(languages = circassian$language,
            features = circassian$languoid,
            popup = circassian$village,
            latitude = circassian$latitude,
            longitude = circassian$longitude)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/6.jpeg)

## Set colors
By default colors are chosen randomly, but user can set their own colors using argument `color`:
```R
df <- data.frame(language = c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
                 features = c("polysynthetic", "polysynthetic", "fusional", "fusional", "fusional"))
map.feature(languages = df$language, features = df$features, color = c("yellowgreen", "navy"))
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/7.jpeg)

Since colors by default are chosen randomly, it is better to use function `set.seed` to get reproducible color 
palette:
```R
df <- data.frame(language = c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
                 features = c("polysynthetic", "polysynthetic", "fusional", "fusional", "fusional"))
set.seed(48)
map.feature(languages = df$language, features = df$features)
```

## Set control box
The `map.feature` function automatically generates a control box which allows users to toggle the visibility of points or features. Sometimes it can become useless, since there are huge amount of points or features. For this purpose there is an argument `control` in the `map.feature` function:
```R
map.feature(lang.aff("Sign Language"), control = FALSE)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/8.jpeg)

## Set additional set of features using strokes
The `map.feature` function has additional argument `stroke.features`. Using this argument it became possible to show two independent set of features on one map. By default strokes are colored in gray (so for two levels it will be black and white, for three --- black, grey, white end so on), but user can set their own colors using argument `stroke.color`:
```R
map.feature(circassian$language,
            features = circassian$languoid,
            stroke.features = circassian$language,
            latitude = circassian$latitude,
            longitude = circassian$longitude)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/12.jpeg)

It is important to note that `stroke.features` can work with `NA` values. The function won't plot anything if there is `NA` value. Lets set a language value to `NA` in all Baksan villages from the circassian dataset
```R
library(dplyr)
# create newfeature variable
newfeature <- circassian
# set language feature of the Baksan villages to NA and reduce newfeature from dataframe to vector
newfeature %>% 
  mutate(language = replace(language, languoid == "Baksan", NA)) %>% 
  select(language) %>% 
  unlist() ->
  newfeature
# create a map
map.feature(circassian$language,
            features = circassian$languoid, 
            latitude = circassian$latitude,
            longitude = circassian$longitude,
            stroke.features = newfeature)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/11.jpeg)

## Set layouts and other leaflet features
Since `lingtypology` package is based on [`leaflet` package](https://rstudio.github.io/leaflet/), it is possible to add some map features from that package using the magrittr pipe operator (`%>%`). For example many popular basemaps can be added using the `addProviderTiles()` function from [`leaflet` package](https://rstudio.github.io/leaflet/) ([here](https://leaflet-extras.github.io/leaflet-providers/preview/index.html) is the complete set of basemaps).
```R
library(dplyr) # for correct work of %>% operator
df <- data.frame(lang = c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
   feature = c("polysynthetic", "polysynthetic", "fusion", "fusion", "fusion"),
   popup = c("Adyghe", "Adyghe", "Slavic", "Slavic", "Slavic"))
map.feature(df$lang, df$feature, df$popup) %>% 
addProviderTiles("Stamen.Toner")
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/9.jpeg)
