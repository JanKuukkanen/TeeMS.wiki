Welcome to the TeeMS wiki!

TeeMS tulee olemaan web-pohjainen henkilöstönhallinta työkalu.

TeeMS:llä voidaan hallita organisaation sisäisten ryhmien ja henkilöiden työskentelyä projekteissa.
TeeMS:llä voidaan lisätä organisaatioita, ryhmiä, henkilöitä ja projekteja. Ohjelman toteutus tehdään C#, ASP.NET.

Organisaatiot [NtH]
------------------------------------
* Organisaatioihin voidaan lisätä ja niistä voidaan poistaa ryhmiä
* Ei pakollinen lisätä jotta ohjelmaa voi käyttää

Ryhmät
------------------------------------
* Ryhmiin voidaan lisätä ja niistä voidaan poistaa henkilöitä
* Ryhmä voidaan liittää tai poistaa projektista (Voiko useampi ryhmä työskennellä saman projektin parissa?)
* Ryhmiä voidaan asettaa tiettyjen organisaatioiden alaisuuteen.
* Ryhmässä on ryhmänjohtaja (Minimissään henkilö joka toimii admin roolissa TeeMS-ohjelmassa)

Henkilöt
------------------------------------
* Henkilöitä asetetaan ryhmiin työskentelemään projekteissa
* Henkilöitä voidaan asettaa projektin tiettyihin tehtäviin
* Henkilöt voivat syöttää tietoja kuinka kauan ovat työskennelleet tietyn tehtävän parissa
* Henkilöiden tulee pystyä kirjautumaan ohjelmaan
* Henkilö voi olla ryhmänjohtaja
* henkilöillä voi olla muita rooleja [NtH]
* Henkilöt voivat asettaa kommentteja työskentelemäänsä tehtävään [NtH]
* Henkilöitä voi olla ryhmän ulkoisissa tukitehtävissä [EoT]

Projektit
------------------------------------
* Projektit voidaan jakaa moneen eri tehtävään
* Projektin tehtäville voidaan antaa aikarajoja

Tehtävät (projektien sisäiset)
------------------------------------
* Tehtäviin voidaan asettaa yksi tai useampi henkilö

TeeMS-ohjelma
------------------------------------
* Ohjelman tulee laskea projekteihin käytetty aika ja arvioitu valmistumisaika
* Ohjelman pitää kirjaa jokaisen henkilön työmäärästä heidän nykyistä projektiaan kohti
* Ohjelma tekee erilaisia kaavioita visualisoimaan projektin edistymistä
* Ohjelma käyttää tiedon tallentamiseen MySQL tietokantaa
* Ohjelma tarjoaa XML käytettävyyttä [EoT]
* Ohjelmassa on ryhmän sisäinen chat-ominaisuus [EoT]

Merkit:

[NtH] = Nice to Have, Ominaisuus joka olisi hyvä olla lopullisessa tuotteessa mutta voidaan jättää pois resurssien puutteen vuoksi  
[EoT] = Enough of Time, Ominaisuus joka voidaan lisätä jos aikaa jää runsaasti