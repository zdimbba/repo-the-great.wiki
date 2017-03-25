### Testitapaus ID  : TCID1235

  * Testitapauksen suunnittelija: Kannus Timo
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 25.03.2017

### Päivityshistoria

* versio 0.1 - 25.03.2017 - Kannus Timo - testitapaus luotu

### Testitapauksen kuvaus

Testataan että palvelu pelaa kaikilla selaimilla.

### Lähde testille

Testataan koska asiakkaat todennäköisesti käyttävät eri selaimia.

* Palvelun tulee toimia kaikilla selaimilla.

### Alkutilanne (Pre-state): 

* Testikoneesta tulee löytyä kaikki yleisimmät selaimet, ehkä myös muutama harvinaisempi.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Siirrytään palveluun selaimella x.
 2. Kirjaudutaan palveluun.
 3. Selataan palvelun eri näkymiä.
 4. Kirjaudutaan ulos.
 
### Huomioitava testin aikana

* Tarkista ettei nettiyhteys pätki vaikuttaen testiin.

### Testin lopputilanne (End-State)
Huomataan että kirjautuminen ja selaaminen onnistuu kaikilla selaimilla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Palvelu toimii kaikilla selaimilla.
* FAIL: Palvelu ei toimi kaikilla selaimilla.