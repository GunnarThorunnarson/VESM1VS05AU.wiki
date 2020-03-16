### Verkefnalýsing (í vinnslu)

* Í þessu verkefni ætlar þú að smíða frá grunni, spilið [Simon Says](https://en.wikipedia.org/wiki/Simon_(game)). 
* Fylgdu eftirfarandi tutorial: [Simon Says](https://www.instructables.com/id/Arduino-Simple-Simon-Says-Game/) 
* Gerðu þína eigin 3D hönnun (frjáls útfærsla) með Tinkercad. Hér er metnaðarfullt [hönnunar sýnidæmi](https://www.youtube.com/watch?v=MDbnw7U_0-Q&vl=en).
* Verkefnið er verklegt og gildir 20% af heildareinkunn.

#### Verkþættir og namsmat:

1. 5% 3D hönnun með Tinkercad (frjáls útfærsla)
1. 5% Rafeindatækni og tenging; Arduino, brauðbretti, vírar, viðnám, led, hnappar, 9V batterí og tengi.
1. 5% Lóðun á veroborð (eftir páska).
1. 5% samsetning afurðar og kóðavirkni (eftir páska).

### Ábendingar varðandi kóða
Það er villa í kóðanum sem er á Villurnar eru í línum 15 og 16 ca., þar er verið að skilgreina 2 fylki (button og ledpin) sem boolean en það þarf að skilgreina þau sem int. Villan lýsir sér þannig að það kviknar ekki á neinum led perum en tónlistin spilar eðlilega.

það þarf að bæta við einu e. library [ToneLibrary](https://www.instructables.com/id/Arduino-Simple-Simon-Says-Game/)