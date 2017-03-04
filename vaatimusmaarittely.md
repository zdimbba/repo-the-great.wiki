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
Sähköinen opinnäytetyön arviointityökalu. Suunnitellaan sovellus jolla pyritään pois paperikeskeisestä arviointiprosessista.

 

### Vaatimusmäärittelytyön tilaaja
Kyberturvallisuuslinjan koulutusvastaava Karo Saharinen

 

### Vaatimusmäärittelyn toimittaja
Timo Kannus. K9296.


## Asiakastarina
Otto Opiskelija on saanut opinnäytetyönsä tehtyä. Otto avaa OPN arviointi sovelluksen ja kirjautuu sisään. Otto palauttaa opinnäytetyönsä ja toivoo parasta. Muutaman päivän kuluttua Otto saa sähköpostia että työssä olisi hieman korjattavaa. Otto avaa sovelluksen ja tarkastaa palautetusta työstään arvostelijoiden jättämät kommentit. Kommenteista/parannusehdotuksista viisastuneena Otto tekee tarvittavat muutokset ja merkkaa työnsä muokatuksi. Aikaa kuluu ja Otto saa ilmoituksen että opinnäytetyö on nyt arvioitu ja työ on valmis. Onneksi olkoon Otto! Olet suorittanut tutkintosi!


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](Profiilikuvaukset)


## Sidosryhmäkuva (Stakeholder map)



![](http://imgur.com/PsZyO1j.png)

## Asiakaspolku (Customer Journey)

Oppilas on saanut tehtäväkseen opinnäytetyön tilaajalta. Työn tehtyään oppilas lataa työnsä OPN arviointipalveluun. Koulutusvastaava saa tiedon opinnäytetyön saapumisesta. Opinnäytetyö siirtyy arvioitavaksi. Opinnäytetyöhön tehdään korjaus- ja parannusehdotuksia. Oppilas saa tiedon näistä ja tekee tarvittavat korjaukset. Edellä mainittu kierros tehdään niin monta kertaa kun on tarpeen ja lopulta työ on arvioitu ja valmis.
![](http://imgur.com/ztCdn4z.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

 


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| GENTV01 | Sovelluksen tulee ilmoittaa toiselle osapuolelle kuittauksesta. |
| GENTV02 | Sovelluksen tulee ilmoittaa jos tarkastus, kommentointi yms ei tapahdu x ajan kuluessa. |
| GENTV03 | Oppilaan tulee antaa opinnäytetyön tilaajan tiedot. |
| GENTV04 | Oppilaan tulee antaa vertaisarvioijan tiedot. |
| GENTV05 | Oppilaan pitää pystyä muuttamaan vertaisarvioijan tietoja jos jotakin odottamatonta tapahtuu. |
| GENTV06 | Opinnäytetyö pitää pystyä poistamaan. |
| GENTV07 | Koulutusvastaavan pitää pystyä muokkaamaan arvioijien tietoja. |
| GENTV08 | Opinnäytetyö pitää olla luettavissa ilman että kukaan joutuu lataamaan koneelleen yhtään mitään. |



## Yleiset käyttötapaukset (General Use Cases)



![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| GENTV01 | Sovelluksen tulee ilmoittaa toiselle osapuolelle kuittauksesta. |
| GENTV02 | Sovelluksen tulee ilmoittaa jos tarkastus, kommentointi yms ei tapahdu x ajan kuluessa. |
| GENTV03 | Oppilaan tulee antaa opinnäytetyön tilaajan tiedot. |
| GENTV04 | Oppilaan tulee antaa vertaisarvioijan tiedot. |
| GENTV05 | Oppilaan pitää pystyä muuttamaan vertaisarvioijan tietoja jos jotakin odottamatonta tapahtuu. |
| GENTV06 | Opinnäytetyö pitää pystyä poistamaan. |
| GENTV07 | Koulutusvastaavan pitää pystyä muokkaamaan arvioijien tietoja. |
| GENTV08 | Opinnäytetyö pitää olla luettavissa ilman että kukaan joutuu lataamaan koneelleen yhtään mitään. |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| GENETV01 | Sovelluksen pitää toimia kaikilla selaimilla. |
| GENETV02 | Sovelluksen tulee toimia myös muualla kuin vain JAMKin verkossa. |
| GENETV03 | Sovelluksen pitää päästä JAMKin tietokantaan. |
| GENETV04 | Sovelluksen tulee ilmoittaa sähköpostilla oleellisille osapuolille tapahtuvista muutoksista. |


### Suorituskyky? (Performance)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| GENESK01 | Ruuhkanhallinta hyvin oleellinen. |


### Luotettavuus?
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| GENELU01 | Tarpeeksi varmuuskopioita ja varmuuskopioiden varmuuskopioita. |


### Tietoturva?
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| GENETT05 | Yhteyden tulee olla aina salattu. |
| GENETT06 | Oleellisten osapuolien tietojen muokkaus vain JAMKin verkossa. |
| GENETT07 | Todennuksen tulee olla kaksi-vaiheinen. |

### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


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



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![]()


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![]()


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
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

