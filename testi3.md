### Testitapaus ID  : TCID1235

  * Testitapauksen suunnittelija: Kannus Timo
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 25.03.2017

### Päivityshistoria

* versio 0.1 - 25.03.2017 - Kannus Timo - testitapaus luotu

### Testitapauksen kuvaus

Testataan että järjestelmä todellakin kuittaa opinnäytetyön saapuneeksi.

### Lähde testille

On hyvin oleellista että kaikki osapuolet tietävät opinnäytetyön saapumisesta arvosteluun.

* Sovelluksen tulee ilmoittaa toiselle osapuolelle kuittauksesta.

### Alkutilanne (Pre-state): 

* Varmista että löytyy dummy-opinnäytetyö jota pallotella ees taas.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Ladataan opinnäytetyö palveluun ja arvostelijat saavat kuittauksen.
 2. Osapuolet kuittaavat opinnäytetyön saapuneeksi ja oppilas saa tästä kuittauksen. 
 3. Lopullinen arvostelu tehty, kaikki saavat kuittauksen tästä. 
 
### Huomioitava testin aikana

* Kuittaukset tehtävä aina samassa järjestyksessä.

### Testin lopputilanne (End-State)
Kaikki osapuolet ovat saaneet kuittauksensa oikein.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kaikki osapuolet saavat kuittaukset.
* FAIL: Joku kuittaus jää joltain osapuolelta uupumaan.