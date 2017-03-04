# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus




### Palvelukuvaus
Sähköinen opinnäytetyön (OPN) arviointityökalu. Suunnitellaan sovellus jolla pyritään pois paperikeskeisestä arviointiprosessista.

 

### Vaatimusmäärittelytyön tilaaja
Kyberturvallisuuslinjan koulutusvastaava Karo Saharinen

 

### Vaatimusmäärittelyn toimittaja
Timo Kannus. K9296.


## Asiakastarina
Otto Opiskelija on saanut opinnäytetyönsä tehtyä. Otto avaa OPN arviointi sovelluksen ja kirjautuu sisään. Otto palauttaa opinnäytetyönsä ja toivoo parasta. Muutaman päivän kuluttua Otto saa sähköpostia että työssä olisi hieman korjattavaa. Otto avaa sovelluksen ja tarkastaa palautetusta työstään arvostelijoiden jättämät kommentit. Kommenteista/parannusehdotuksista viisastuneena Otto tekee tarvittavat muutokset ja merkkaa työnsä muokatuksi. Aikaa kuluu ja Otto saa ilmoituksen että opinnäytetyö on nyt arvioitu ja työ on valmis. Onneksi olkoon Otto! Olet suorittanut tutkintosi!


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](Profiilikuvaukset)


## Sidosryhmäkuva (Stakeholder-map)



![](http://imgur.com/PsZyO1j.png)

## Asiakaspolku (Customer-Journey)

Oppilas on saanut tehtäväkseen opinnäytetyön tilaajalta. Työn tehtyään oppilas lataa työnsä OPN arviointipalveluun. Koulutusvastaava saa tiedon opinnäytetyön saapumisesta. Opinnäytetyö siirtyy arvioitavaksi. Opinnäytetyöhön tehdään korjaus- ja parannusehdotuksia. Oppilas saa tiedon näistä ja tekee tarvittavat korjaukset. Edellä mainittu kierros tehdään niin monta kertaa kun on tarpeen ja lopulta työ on arvioitu ja valmis.
![](http://imgur.com/ztCdn4z.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|



## Yleiset käyttötapaukset (General Use Cases)

![](http://imgur.com/XAd3XjQ.png)
[Use case 1. Ensimmäinen kuittaus palautetusta ja arvioitavaksi saapumisesta.](Use case 1)

![](http://imgur.com/Pd52fPZ.png)
[Use case 2. Opinnäytetyön arviointi.](Use case 2)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TV01 | Sovelluksen tulee ilmoittaa toiselle osapuolelle kuittauksesta. |
| TV02 | Sovelluksen tulee ilmoittaa jos tarkastus, kommentointi yms ei tapahdu x ajan kuluessa. |
| TV03 | Oppilaan tulee antaa opinnäytetyön tilaajan tiedot. |
| TV04 | Oppilaan tulee antaa vertaisarvioijan tiedot. |
| TV05 | Oppilaan pitää pystyä muuttamaan vertaisarvioijan tietoja jos jotakin odottamatonta tapahtuu. |
| TV06 | Opinnäytetyö pitää pystyä poistamaan. |
| TV07 | Koulutusvastaavan pitää pystyä muokkaamaan arvioijien tietoja. |
| TV08 | Opinnäytetyö pitää olla luettavissa ilman että kukaan joutuu lataamaan koneelleen yhtään mitään. |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ETV01 | Sovelluksen pitää toimia kaikilla selaimilla. |
| ETV02 | Sovelluksen tulee toimia myös muualla kuin vain JAMKin verkossa. |
| ETV03 | Sovelluksen pitää päästä JAMKin tietokantaan. |
| ETV04 | Sovelluksen tulee ilmoittaa sähköpostilla oleellisille osapuolille tapahtuvista muutoksista. |


### Suorituskyky? (Performance)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| SK01 | Ruuhkanhallinta hyvin oleellinen. |


### Luotettavuus?
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| LU01 | Tarpeeksi varmuuskopioita ja varmuuskopioiden varmuuskopioita. |


### Tietoturva?
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TT05 | Yhteyden tulee olla aina salattu. |
| TT06 | Oleellisten osapuolien tietojen muokkaus vain JAMKin verkossa. |
| TT07 | Todennuksen tulee olla kaksi-vaiheinen. |

 

## Palvelu MockUp-prototyyppi


![]()


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 