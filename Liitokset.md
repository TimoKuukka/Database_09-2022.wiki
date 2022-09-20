# Taulujen väliset liitokset
Silloin, kun kyselyssä tai näkymässä haetaan tietoja useammasta taulusta, pitää määritellä, miten taulut liittyvät toisiinsa. Pelkkä relaation määrittely ei yleensä riitä. Poikkeuksena on Microsoft SQL Server, joka muuttaa relaatiot automaattisesti sisäliitoksi (inner join). Muita tietokantoja käytettäessä liitokset määritellään joko graafisesti tai kirjoittamalla ne SQL-skriptiin.

![image](https://user-images.githubusercontent.com/101090056/191183980-f5c013ff-d427-4233-b230-1429b607ce77.png)

## Sisäliitos
Sisäliitoksessa tulosjoukkoon tulee tauluista vain rivit (tietueet), joissa vastinkenttien arvot ovat samat.

``` sql
SELECT a.ryhman_nimi, a.vastuuopettaja, b.etunimi, b.sukunimi
FROM ryhma a INNER JOIN opiskelija b ON a.ryhman_nimi = b.ryhman_nimi
```

Tulosjoukko on seuraava:

![image](https://user-images.githubusercontent.com/101090056/191196193-a2c4c5b1-8862-4400-a57f-419d87a6ae00.png)



Esimerkissä ryhmä-taulun nimi-kentässä ja opiskelija-taulun nimi-kentässä pitää olla sama arvo, jotta tiedot päätyvät tulosjoukkoon (result set).
Ilman liitosehtoa saataisiin järjettömiä tuloksia eli ns. karteesinen tulo (Cartesian product). Seuraavassa esimerkissä liitosehtoa ei ole määritelty ja tuloksena on ryhmä-taulun rivimäärä x opiskelija-taulun rivimäärä tuloksia. Tämä on ns. ristiliitos (cross join), johon ei käytännössä koskaan pyritä. 

```sql
SELECT a.ryhman_nimi, a.vastuuopettaja, b.etunimi, b.sukunimi
FROM ryhma a, opiskelija b
```

Tulosjoukko näyttää tältä:

![image](https://user-images.githubusercontent.com/101090056/191190505-faee7ea1-7782-4dc5-969f-42fed21e82f2.png)


## Ulkoliitokset
Joskus halutan toisesta taulusta kaikki rivit ja toisesta vain vastinerivit. Tällöin käytetään ulkoliitoksia. Niitä on kolme eri tyyppiä.

### Vasen ulkoliitos
Vasenta ulkoliitosta (left outer join) käytettäessä kyselyn vasemmasta taulusta halutaan kaikki rivit ja oikeanpuoleisesta vain vastin rivit.
Seuraavassa esimerkissä vasen ulkoliitos:

```sql
SELECT a.ryhman_nimi, a.vastuuopettaja, b.etunimi, b.sukunimi
FROM ryhma a LEFT OUTER JOIN opiskelija b ON a.ryhman_nimi = b.ryhman_nimi
```

Tulosjoukko näyttää seuraavalta:

![image](https://user-images.githubusercontent.com/101090056/191193961-3b3ae798-6876-4366-99b7-48037e18799f.png)

Noora Niemisellä on ryhmä, mutta siinä ei vielä ole opiskelijoita (etunimi ja sukunimi ovat NULL-arvoja).


### Oikea ulkoliitos
Oikealla ulkoliitoksella saadaan esimerkin opiskelija-taulun kaikki rivit ja vastin rivit ryhmä-taulusta. Opiskelijaa, jolla ei ole ryhmää ei voi syöttää, koska ryhmän nimi on pakollinen (not null).  

```sql
SELECT a.ryhman_nimi, a.vastuuopettaja, b.etunimi, b.sukunimi
FROM ryhma a RIGHT OUTER JOIN opiskelija b ON a.ryhman_nimi = b.ryhman_nimi
```
Tulosjoukosta puuttuu nyt Noora Nieminen, koska hänen ryhmässä ei ole millään opiskelijalla.

### Täydellinen ulkoliitos
Jos halutaan molemmista tauluista kaikki rivit, käytetään täydellistä ulkoliitosta (full outer join):

```sql
SELECT a.ryhman_nimi, a.vastuuopettaja, b.etunimi, b.sukunimi
FROM ryhma a FULL OUTER JOIN opiskelija b ON a.ryhman_nimi = b.ryhman_nimi
```

Tulosjoukko näyttää seuraavalta:

![image](https://user-images.githubusercontent.com/101090056/191204041-aadd44ae-858f-4ca8-b3c4-6472d3889171.png)

## Luonnollinen liitos
Jotkut tietokannan hallintajärjestelmät tukevat luonnollista liitosta (natural join). Siinä taulut liitetään toisiinsa saman nimisten kenttien perusteella eikä `ON -määrettä käytetä lainkaan. Luonnollinen liitos vastaa sisäliitosta.

```sql
SELECT a.ryhman_nimi, a.vastuuopettaja, b.etunimi, b.sukunimi
FROM ryhma a NATURAL JOIN opiskelija b
```

Tulosjoukko näyttää seuraavalta:

![image](https://user-images.githubusercontent.com/101090056/191206719-4e94fd78-cda7-4d2d-8830-70c92367bcaf.png)

:warning: Luonnollinen liitos on poistettu monista tietokannanhallintajärjestelmistä, koska se käyttää taulujen kaikkia samannimisiä kenttiä ja tulosjoukko saattaa olla virheellinen. Vältä käyttöä ja korvaa se sisäliitoksella, jos joudut muokkaamaan toisen tekemää SQL-koodia! :warning: