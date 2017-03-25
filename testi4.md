### Testitapaus ID  : TCID1236

  * Testitapauksen suunnittelija: Kannus Timo
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 25.03.2017

### Päivityshistoria

* versio 0.1 - 25.03.2017 - Kannus Timo - testitapaus luotu

### Testitapauksen kuvaus

Testataan että oppilas pystyy muokkaamaan vertaisarvostelijan tietoja. Jos vaikka sattuu vaihtumaan jonkin odottamattoman käänteen vuoksi.

### Lähde testille

Joskus joutuu vaihtamaan vertaisarvostelijan tiedot, koska jotain odottamatonta sattuu.

* Oppilaan pitää pystyä muuttamaan vertaisarvostelijan tietoja.

### Alkutilanne (Pre-state): 

* Muutettavan vertaisen tiedot pitää olla jo järjestelmässä jotta nähdään voiko niitä muokata.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Poistetaan vertaisarvostelijan tiedot ja tiedot poistuvat.
 2. Annetaan järjestelmään uuden vertaisarvostelijan tiedot. Tiedot tallentuvat.
 3. Tarkistetaan että tiedot todella ovat muuttuneet.
 
### Huomioitava testin aikana

* Onko tiedonpäivityksellä viivettä esim. koulutusvastaavalle?

### Testin lopputilanne (End-State)
Vertaisarvostelijan tiedot saadaan vaihdettua, eikä vanhaa tietoa jää mihinkään.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Tiedot vaihtuvat onnistuneesti.
* FAIL: Jossain kohtaa näkyy vanhat tiedot päivityksestä huolimatta.