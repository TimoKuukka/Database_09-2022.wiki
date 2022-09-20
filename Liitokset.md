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
liitä tähän kuva


Esimerkissä ryhmä-taulun nimi-kentässä ja opiskelija-taulun nimi-kentässä pitää olla sama arvo, jotta tiedot päätyvät tulosjoukkoon (result set).
Ilman liitosehtoa saataisiin järjettömiä tuloksia eli ns. karteesinen tulo (Cartesian product). Seuraavassa esimerkissä liitosehtoa ei ole määritelty ja tuloksena on ryhmä-taulun rivimäärä x opiskelija-taulun rivimäärä tuloksia. Tämä on ns. ristiliitos (cross join), johon ei käytännössä koskaan pyritä. 

```sql
SELECT a.ryhman_nimi, a.vastuuopettaja, b.etunimi, b.sukunimi
FROM ryhma a, opiskelija b
```

Tulosjoukko näyttää tältä:
![image](https://user-images.githubusercontent.com/101090056/191190505-faee7ea1-7782-4dc5-969f-42fed21e82f2.png)


