# Tulosjoukko
Kyselyn tulokset muodostavat ns. tulosjoukon (result set). Tulosjoukkoa voi käyttää toisen kyselyn ehtona, jolloin kyseessä on alikysely (sub query).
Tulosjoukkoja voidaan myös käsitellä joukko-opillisilla (set theory) operaatioilla.

## Alikysely
Kun kyselyn ehtona käytetään toisen kyselyn tulosjoukko, puhutaan alikyselystä. Seuraavassa esimerkissä on alikysely:

```sql
SELECT b.etunimi, b.sukunimi, b.opiskelijanumero FROM opiskelija b
WHERE b.ryhman_nimi IN
	(SELECT a.ryhman_nimi FROM ryhma a
	WHERE a.vastuuopettaja = 'Mikko Viljanen')
```

IN-lauseessa on kysely, jolla haetaan Mikko Viljasen ohjaamat ryhmät. Nämä ovat ehtona opiskelijatietojen pääkyselyssä.

## Unioni
Unionissa yhdistetään kaksi tai useampia tulosjoukkoja. Jos jokin alkio (tietue) esiintyy useammassa tulosjoukossa, se on yhdistelmässä kuitenkin vain kerran. Seuraavassa esimerkissä yhdistetään kaksi taulu unionin avulla:

```sql
-- Pikkujoulukutsut
-- Valitaan työntekijät
SELECT a.nimi FROM toissa a

-- Yhdistetään tulosjoukko 
UNION

-- Valitaan eläkeläiset
SELECT a.nimi FROM elakkeella a
```
## Leikkaus
Leikkauksella (intersection) selvitetään kahden joukon yhteiset alkiot eli tietueet, jotka löytyvät molemmista kyselyiden tulosjoukosta.

```sql
-- Eläkeelle kuluvana vuonna jääneet
-- Valitaan työntekijät
SELECT a.nimi FROM toissa a

-- Muodostetaan leikkaus 
INTERSECT 

-- Valitaan eläkeläiset
SELECT a.nimi FROM elakkeella a
```

## Erotus
Erotus (exeption) poistaa tulosjoukosta toisen tulosjoukon alkiot, esimerkiksi:

```sql
-- Työntekijät, jotka eivät ole jääneet vielä eläkkeelle
-- Valitaan työntekijät
SELECT a.nimi FROM toissa a

-- Muodostetaan erotus
EXCEPT

-- Valitaan eläkeläiset
SELECT a.nimi FROM elakkeella a
```

Joukko-opilliset operaatiot yksinkertaistavat tulosjoukkojen käsittelyä. Kaikki SQL-tietokannat eivät tue joukko-oppia. Esimerkkejä ongelman kiertämisestä löytyy koulun koneelta [ICT-opinnot sivustolta](http://ict-opinnot.starasoft.intra/_layouts/15/start.aspx#/Arkisto/Forms/AllItems.aspx?RootFolder=%2FArkisto%2FTietokantojen%20perusteet&FolderCTID=0x01200052CBE0D9A848BB4797642D3AAFB5243F&View=%7B382500F7%2DF2CF%2D4098%2DB5FF%2D662CDDE4D886%7D)
Tai kotikoneelta [tästä linkistä.](http://ict-opinnot.raseko.fi/_layouts/15/start.aspx#/Arkisto/Forms/AllItems.aspx?RootFolder=%2FArkisto%2FTietokantojen%20perusteet&FolderCTID=0x01200052CBE0D9A848BB4797642D3AAFB5243F&View=%7B382500F7%2DF2CF%2D4098%2DB5FF%2D662CDDE4D886%7D)

## Koostefunktiot
Silloin, kun halutaan laatia yhteenvetoja, kuten laskea rivimääriä, yhteissummia tai tilastollisia tunnuslukuja, käytetään koostefunktiota (aggregate function). Seuraavassa esimerkissä lasketaan lainassa olevien tietokoneiden määrä:

![image](https://user-images.githubusercontent.com/101090056/191434805-db6210fa-6664-4839-a8d1-b2058445ab31.png)


```sql
SELECT COUNT (sarjanumero) AS kpl
FROM lainaus a
WHERE a.palautuspaiva ISNULL

```

Saadaan tulokseksi lainassa olevien koneiden määrä:

![image](https://user-images.githubusercontent.com/101090056/191433723-bbf8ffe1-aca3-4635-b2a1-139f9f7604e5.png)

Jos haluttaisiin laskea luokittain kuinka paljon koneita on lainassa, SQL-koodi näyttäisi seuravaalta:

```sql
-- lasketaan ryhmittäin (luokittain) lainassa olevien koneiden määrä
SELECT a.ryhman_nimi, COUNT(b.sarjanumero) AS kpl

-- Määritellään taulujen välinen liitos
FROM opiskelija a INNER JOIN lainaus b ON a.opiskelijanumero = b.opiskelijanumero

-- Määritellään ehdoksi, ettei konetta ole palautettu
WHERE b.palautuspaiva ISNULL

-- Ryhmitellään kappalemäärät luokittain
GROUP BY a.ryhman_nimi
```

Tulosjoukko näyttää seuraavalta:

![image](https://user-images.githubusercontent.com/101090056/191437472-3a2d2be8-372f-4633-adfb-40377fee9682.png)

