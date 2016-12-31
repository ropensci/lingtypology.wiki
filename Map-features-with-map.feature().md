## Base map
The most important part of the `lingtypology` package is the function `map.feature`. This function allows a user to produce maps similar to known projects within [the Cross-Linguistic Linked Data philosophy](http://clld.org/), such as [WALS](http://wals.info/) and [Glottolog](http://glottolog.org/):
```R
map.feature(c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"))
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/1.jpeg)

As shown in the picture above, this function generates an interactive Leaflet map with a control box that allows users to toggle the visibility of any group of points on the map. All specific points on the map have a pop-up box that appears when markers are clicked (more about editing pop-up boxes see [below](https://github.com/agricolamz/lingtypology/wiki/Map-my-features-with-map.feature()#set-pop-ups)). By default, they contain languoid names linked to the glottolog site.

## Set features
The goal of this package is to allow typologists to map language types. A list of languoids and correspondent features can be stored in a `data.frame` as follows:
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
Now we can draw a map:
```R
map.feature(languages = df$language, features = df$features)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/2.jpeg)

Since colors are chosen randomly by default, it is better to use the function `set.seed` to get reproducible color 
palette (or choose colors by yourself, see section 3.5):
```R
set.seed(40)
map.feature(languages = df$language, features = df$features)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/3.jpeg)

Like in most R functions, it is not necessary to name all arguments, so the same result can be obtained by:
 ```R
map.feature(df$language, df$features)
```
As shown in the picture above, all points are grouped by feature, colored and counted. As before, a pop-up box appears when markers are clicked. A control feature allows users to toggle the visibility of points grouped by feature.

## Set pop-up boxes
Sometimes it is a good idea to add some additional information to pop-up boxes, e.g. language affiliation,  references or even examples. In order to do so, first of all we need to create an extra vector of strings in our dataframe:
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
Pop-up strings can contain HTML tags, so it is easy to insert a link, a couple of lines or a table. Here is how pop-up boxes can demonstrate language examples:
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
Users can set their own coordinates using the arguments `latitude` and `longitude`. I will illustrate this with the dataset `circassian` built into the `lingtypology` package. This dataset comes from fieldwork collected during several expeditions in the period 2011-2016 and contains a list of Circassian villages:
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

Since colors are chosen randomly by default, it is better to use the function `set.seed` to get reproducible color 
palette:
```R
df <- data.frame(language = c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
                 features = c("polysynthetic", "polysynthetic", "fusional", "fusional", "fusional"))
set.seed(48)
map.feature(languages = df$language, features = df$features)
```

## Set control box and legend
The automatically generated control box that allows users to toggle the visibility of points and features can become inconvenient when there is a large amount of features on the map. To disable it there is an argument  `control` in the `map.feature` function:

```R
map.feature(lang.aff("Sign Language"), control = FALSE)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/8.jpeg)

To disable the automatically generated legend there is an argument  `legend` in the `map.feature` function that can be set to `FALSE`.

### 3.7 Set an additional set of features using strokes
The `map.feature` function has an additional argument `stroke.features`. Using this argument it becomes possible to show two independent sets of features on one map. By default strokes are colored in grey (so for two levels it will be black and white, for three --- black, grey, white end so on), but users can set their own colors using the argument `stroke.color`:
```R
set.seed(7)
map.feature(circassian$language,
            features = circassian$languoid,
            stroke.features = circassian$language,
            latitude = circassian$latitude,
            longitude = circassian$longitude,
            control = FALSE)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/9.jpeg)
It is important to note that `stroke.features` can work with `NA` values. The function won't plot anything if there is an `NA` value. Let's set a language value to `NA` in all Baksan villages from the `circassian` dataset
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
set.seed(7)
map.feature(circassian$language,
            features = circassian$languoid, 
            latitude = circassian$latitude,
            longitude = circassian$longitude,
            stroke.features = newfeature,
            control = FALSE)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/10.jpeg)

### 3.8 Set radii and an opacity feature
All markers have their own radius and opacity, so it can be set by users. Just use arguments `radius`, `stroke.radius`, `opacity` and `stroke.opacity`:
```R
set.seed(7)
map.feature(circassian$language,
            features = circassian$languoid,
            stroke.features = circassian$language,
            latitude = circassian$latitude,
            longitude = circassian$longitude,
            control = FALSE,
            radius = 7, stroke.radius = 13)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/11.jpeg)
```R
set.seed(7)
map.feature(circassian$language,
            features = circassian$languoid,
            stroke.features = circassian$language,
            latitude = circassian$latitude,
            longitude = circassian$longitude,
            control = FALSE,
            opacity = 0.7, stroke.opacity = 0.6)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/12.jpeg)

## 3.9 Customizing legends
By default legend appear in the left bottom corner. If there are stroke features, two legends are generated. There are additional arguments that control appearence and title of the legends.
```R
set.seed(7)
map.feature(circassian$language,
            features = circassian$languoid,
            stroke.features = circassian$language,
            latitude = circassian$latitude,
            longitude = circassian$longitude,
            control = FALSE,
            legend = FALSE, stroke.legend = TRUE)
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/13.jpeg)
```R
set.seed(7)
map.feature(circassian$language,
            features = circassian$languoid,
            stroke.features = circassian$language,
            latitude = circassian$latitude,
            longitude = circassian$longitude,
            control = FALSE,
            title = "Circassian dialects", stroke.title = "Languages")
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/14.jpeg)

## 3.10 Set layouts and other leaflet features
Since the `lingtypology` package is based on the [`leaflet` package](https://rstudio.github.io/leaflet/), it is possible to add some map features from that package using the magrittr pipe operator (`%>%`). For example many popular base-maps can be added using the `addProviderTiles()` function from the [`leaflet` package](https://rstudio.github.io/leaflet/) ([here](https://leaflet-extras.github.io/leaflet-providers/preview/index.html) is the complete set of base-maps).
```R
library(leaflet) # for correct work of %>% operator
df <- data.frame(lang = c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
   feature = c("polysynthetic", "polysynthetic", "fusion", "fusion", "fusion"),
   popup = c("Adyghe", "Adyghe", "Slavic", "Slavic", "Slavic"))
set.seed(7)
map.feature(df$lang, df$feature, df$popup) %>% 
addProviderTiles("Stamen.Toner")
```
![](http://web-corpora.net/~agricolamz/maps/lingtypology/15.jpeg)