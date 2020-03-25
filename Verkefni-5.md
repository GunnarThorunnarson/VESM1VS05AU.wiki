
## Verkefnalýsing 

* Í þessu verkefni ætlar þú að smíða frá grunni, spilið [Simon Says](https://en.wikipedia.org/wiki/Simon_(game)). 
* Fylgdu skrefi 1 - 3 í [Simon Says tutorial](https://www.instructables.com/id/Arduino-Simple-Simon-Says-Game/) 
* Gerðu þína eigin 3D hönnun með Tinkercad (skref 6 í tutorial). Hér er metnaðarfullt [hönnunar sýnidæmi](https://www.youtube.com/watch?v=MDbnw7U_0-Q&vl=en).
* Lóðun og samsetning (skref 4, 5 og 7 í tutorial) verður framkvæmt eftir páska.

## Skýrsla 
Búðu til Github wiki síðu sem inniheldur eftirfarandi:

* Hönnunarteikning (.stl)
* Ljósmynd af samsetningu (brauðbretti, skynjarar, vírar osfrv.)
* Myndband af virkni af frumgerð (án lóðunar og 3D prentun)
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
Til að setja kóða á Arduino tölvuna þarf að nota forrit sem þú getur sótt á [Arduiono.cc](https://www.arduino.cc) vefsíðuna.

Farðu inn á þá síðu og veldu Software -> Downloads:

![Arduino Download](https://github.com/GunnarThorunnarson/VESM1VS05AU/blob/master/Myndir/arduino_download_1.png)

Þegar þú ert komin(n) á Downloads síðuna veldu þá viðeigandi pakka (flestir ættu að velja þennan efsta):

![Val á pakka](https://github.com/GunnarThorunnarson/VESM1VS05AU/blob/master/Myndir/arduino_download_2.png)

Á síðunni sem opnast þá þarf að smella á *Just Download*:
![Just downaload](https://github.com/GunnarThorunnarson/VESM1VS05AU/blob/master/Myndir/arduino_download_3.png)

Arduino umhverfið er svo sett upp eins og hvert annað forrit og er óhætt að nota allar sjálfgefnar stillingarnar.

Ræstu nú Arduino forritið og tengdu Arduino tölvuna þína með USB snúrunni við tölvuna.

Þú þarft svo að segja Arudino forritinu í hvaða USB porti Arduino tölvan er tengd. Það gerir þú með því að smella á Tools -> Port og veldu svo það port sem við stendur (Arduino Uno):

![Velja port](https://github.com/GunnarThorunnarson/VESM1VS05AU/blob/master/Myndir/arduino_com_port.png)

Í þessu verkefni þarf svo að setja inn auka forritasafn (e. Library) sem sér um tónlistina í Simon Says. Forritasafnið sem þú þarft að setja inn heitir ToneLibrary. Til að setja það inn ferðu í Tools -> Manage Libraries...:

![Library](https://github.com/GunnarThorunnarson/VESM1VS05AU/blob/master/Myndir/arduino_library_1.png)

Þá opnast Library Manager glugginn og þá slærðu inn *tonelibrary* í leitarsvæðið og smellir svo á Install hnappinn:

![Library install](https://github.com/GunnarThorunnarson/VESM1VS05AU/blob/master/Myndir/arduino_library_2.png)

Það er villa í kóðanum sem er á [Simon Says tutorial](https://www.instructables.com/id/Arduino-Simple-Simon-Says-Game/) vefsíðunni. Villurnar eru í línum 15 og 16 ca., þar er verið að skilgreina 2 fylki (button og ledpin) sem boolean en það þarf að skilgreina þau sem int. Villan lýsir sér þannig að það kviknar ekki á neinum led perum en tónlistin spilar eðlilega.
<br>
* [Arduino forritunarmálið (C++)](https://www.arduino.cc/reference/en/) 
