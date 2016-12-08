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
* Projektien kommentit tallennetaan XML-tiedostoihin
* Projektien näkyvyyttä voidaan säätää, eli voidaan määrittää ketkä voivat nähdä projektin sivun [NtH]
* Projekteille voi versioida [NtH]

Työtehtävät (projektien sisäiset)
------------------------------------
* Tehtäviin voidaan asettaa yksi tai useampi henkilö
* Tehtävät joilla ei ole tekijää näytetään erityisenä (esim: eri värillä)
* Työtehtävillä on tehtäviä jotka ovat joko suoritettuja tai kesken

Chat
------------------------------------
* Viestit tallennetaan XML-tiedostoihin
* Chatin toiminnassa tullaan todennäköisesti soveltamaan tosiaikaisen webin mahdollistavaa teknologiaa (kuten SignalR tai socket.io)

TeeMS-ohjelma
------------------------------------
* Ohjelman tulee laskea projekteihin käytetty aika ja arvioitu valmistumisaika
* Ohjelman pitää kirjaa jokaisen henkilön työmäärästä heidän nykyistä projektiaan kohti
* Ohjelma tekee erilaisia kaavioita visualisoimaan projektin edistymistä
* Ohjelma käyttää tiedon tallentamiseen MySQL tietokantaa
* Ohjelma tarjoaa XML käytettävyyttä [EoT]
* Ohjelmassa on ryhmän sisäinen chat-ominaisuus [EoT]
* Käyttäjälle lähetetään sähköpostiin tieto hänen työskentelemiensä projektien tapahtumista [EoT]

Merkit:

[NtH] = Nice to Have, Ominaisuus joka olisi hyvä olla lopullisessa tuotteessa mutta voidaan jättää pois resurssien vuoksi
[EoT] = Enough of Time, Ominaisuus joka voidaan lisätä jos aikaa jää runsaasti

_____________________________________________________________________________________________________________________________________

Tekniset tiedot
------------------------------------

Työn teossa käytetään ASP.NET tekniikkaa
Chat ominaisuudessa käytetään mahdollisesti javascriptiä ja Socket.io tekniikkaa
_____________________________________________________________________________________________________________________________________

Sivujen tiedot
------------------------------------

Login-Screen:
	Sivu sisäänkirjautumista varten 

Home-Screen:
	Ensimmäinen sivu jolle käyttäjä päätyy sisäänkirjautumisen jälkeen.
	Sivulla näytetään käyttäjän projektit, ryhmät ja viimeisimmät tapahtumat projekteissa ja ryhmissä
	

Profile-Screen:
	Profiili sivulla käyttäjä voi muokata omia tietojaan (kuten muuttaa salasanaa tai käyttäjänimeä)

Projects-Screen:
	Sivulla näytetään kaikki henkilön työstämät projektit

Project-Screen:
	Sivulla näytetään yksityiskohtaista tietoa projektista ja käyttäjä voi jättää kommentteja projektista
	
Project Creation-Screen:
	Sivulla käyttäjä voi luoda uuden projektin ja lisätä siihen liittyvän datan (kuten nimi ja kuvaus)

Groups-Screen:
	Sivulla näytetään kaikki ryhmät joihin henkilö kuuluu

Group-Screen:
	Sivulla näytetään yksityiskohtaista tietoa ryhmästä
	
Group Creation-Screen:
	Sivulla käyttäjä voi luoda uuden ryhmän ja lisätä siihen liittyvän datan (kuten nimi ja kuvaus)
	
User-Screen:
	Sivulla käyttäjä näkee tietoja toisen käyttäjän työskentelystä

Chat-Screen:
	Sivulla käyttäjä voi keskustella ryhmänjäseniensä kanssa