## Verkefnalýsing 

* Í þessu verkefni ætlar þú að smíða frá grunni, spilið [Simon Says](https://en.wikipedia.org/wiki/Simon_(game)). 
* Fylgdu [Simon Says tutorial](https://www.instructables.com/id/Arduino-Simple-Simon-Says-Game/) 
* Gerðu þína eigin 3D hönnun (frjáls útfærsla) með Tinkercad. Hér er metnaðarfullt [hönnunar sýnidæmi](https://www.youtube.com/watch?v=MDbnw7U_0-Q&vl=en).

## Skýrsla 
Búðu til Github wiki síðu sem inniheldur eftirfarandi:

* Hönnunarteikning (.stl)
* Ljósmynd af samsetningu (brauðbretti, skynjarar, vírar osfrv.)
* Myndband af virkni af frumgerð (vantar lóðun og 3D prentun)

* Ljósmynd af lóðun. (eftir páska)
* Myndband af vikni lokafurðar (eftir páska)
* Ljósmynd af lokaafurð (eftir páska)

## Námsmat og skil
1. 6% 3D hönnun (frjáls útfærsla).
1. 6% Rafeindatækni og samsetning; Arduino, brauðbretti, vírar, buzzer, viðnám, led, hnappar osfrv.
1. 6% Lóðun á veroborð (eftir páska).
1. 2% Kóðavirkni.

<br>
Gefið er fullt fyrir hvern lið sem er fullnægjandi, hálft ef hann er ábótavant.
Skilaðu í Innu vefslóð á Github repository.


### Ábendingar varðandi kóða
Það er villa í kóðanum sem er á Villurnar eru í línum 15 og 16 ca., þar er verið að skilgreina 2 fylki (button og ledpin) sem boolean en það þarf að skilgreina þau sem int. Villan lýsir sér þannig að það kviknar ekki á neinum led perum en tónlistin spilar eðlilega.

það þarf að bæta við einu e. library [ToneLibrary](https://www.instructables.com/id/Arduino-Simple-Simon-Says-Game/)