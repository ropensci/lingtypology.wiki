## Base maps
The most important part of this `lingtypology` package is the function `map.feature`. This function allows an easy producing maps as in known projects within [the Cross-Linguistic Linked Data philosophy](http://clld.org/), such as [WALS](http://wals.info/) and [Glottolog](http://glottolog.org/):
```R
map.feature(c("Adyghe", "Kabardian", "Abkhazian", "Abaza"))
```
![](https://raw.githubusercontent.com/agricolamz/lingtypology/master/images/1.jpeg)

As it shown on the picture above, this function generates an interactive Leaflet map with a control feature which allows users to toggle the visibility of any point. All specific points on the map have a pop-up box that appears when markers are clicked (more about how to edit pop-up boxes see [below](https://github.com/agricolamz/lingtypology/wiki/Map-my-features-with-map.feature()#set-pop-ups)). By default, there are languoid names which are linked to the glottolog site.

## Set features
The goal of this package is easy mapping of the types, discovered by linguistic typologist. So the list of the languoids and corespondent features of the world's languages can be stored in `data.frame`:
```R
df <- data.frame(language = c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
                                  features = c("polysynthetic", "polysynthetic", "fusional", "fusional", "fusional"))
df
#        language               features
# 1        Adyghe  polysynthetic
# 2  Kabardian  polysynthetic
# 3          Polish               fusional
# 4       Russian               fusional
# 5   Bulgarian               fusional
```
Now all is prepared for a map:
```R
map.feature(languages = df$language, features = df$features)
```
![](https://raw.githubusercontent.com/agricolamz/lingtypology/master/images/2.jpeg)

As in most R functions, it is not necessary to name all arguments, so the same result can be obtained by this:
 ```R
map.feature(df$language, df$features)
```
As it shown on the picture above, all points are grouped by feature, colored and counted. As before a pop-up box appears when markers are clicked. A control feature allows users to toggle the visibility of points grouped by feature.

Если ткнуть в точку, то она подсветиться и покажет язык, который данной точкой обозначен. Внутри появившегося окошка доступна ссылка, которая ведет на glottolog. Если же добавить еще один аргумент `popup`, то тогда к кроме названия языка будет отображаться интересующая информация. В нашем примере отображаться будут типы.
```R
map.feature(c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
c("polysynthetic", "polysynthetic", "fusion", "fusion", "fusion"),
c("polysynthetic", "polysynthetic", "fusion", "fusion", "fusion"))
```
Кроме того имеет смысл добавить заглавие, это делает аргумент `title`:
```R
map.feature(c("Adyghe", "Kabardian", "Polish", "Russian", "Bulgarian"),
features = c("polysynthetic", "polysynthetic", "fusion", "fusion", "fusion"),
popup = c("polysynthetic", "polysynthetic", "fusion", "fusion", "fusion"),
title = "тип языка")
```
Естественно, совершенно не стоит помнить наизусть, чему какой аргумент соответствует. Всегда имеет смысл вызвать справку или воспользоваться автозаполнением.

## Set pop-ups

## Set coordinates
Функция `map.feature` может принимать и координаты на вход (аргументы `latitude` и `longitude`). Таким образом можно отмечать, например, диалекты или населенные пункты:
```R
map.feature(c("Adyghe", "Russian"), latitude = c(43, 57),  longitude = c(57, 43))
```