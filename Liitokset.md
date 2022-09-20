# Taulujen väliset liitokset
Silloin, kun kyselyssä tai näkymässä haetaan tietoja useammasta taulusta, pitää määritellä, miten taulut liittyvät toisiinsa. Pelkkä relaation määrittely ei yleensä riitä. Poikkeuksena on Microsoft SQL Server, joka muuttaa relaatiot automaattisesti sisäliitoksi (inner join). Muita tietokantoja käytettäessä liitokset määritellään joko graafisesti tai kirjoittamalla ne SQL-skriptiin.

![image](https://user-images.githubusercontent.com/101090056/191183980-f5c013ff-d427-4233-b230-1429b607ce77.png)

## Sisäliitos
Sisäliitoksessa tulosjoukkoon tulee tauluista vain rivit (tietueet), joissa vastinkenttien arvot ovat samat.

