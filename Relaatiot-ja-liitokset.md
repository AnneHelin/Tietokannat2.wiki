Relaatiot

SQL-pohjaisissa tietokannoissa taulut liitetään toisiinsa relaatioiden avulla. Tämän tarkoituksena on varmistaa tietokannan tietojen järkevyys. Tästä käytetään nimitystä eheys (integrity). Tarkkaan ottaen taulujen yhteydessä puhutaan viite-eheydestä (referential integrity). Relaatiot syntyvät ns. normalisoinnin tuloksena (normalization).

Relaatiokaavion tulkinta



Relaatiosymbolit

Yksi-yhteen
Yksi-yhteen relaatio on sallittu, mutta tekee tietokannasta monimutkaisemman kuin olisi tarpeen. Seuraavassa kuvassa yksi-yhteen relaatio.

Yksi-yhteen-relaatio

Asiakas taulu  (peessi)                          Y-tunnus  (ruskea)
Asiakasnumero: Integer NOT NULL (PK) ----->      Y-tunnus: VARCHAR(9)  NOT NULL [ PK ]
Yritys: VARCHAR 20 NOT NULL                      Asiakasnumero: INTEGER NOT NULL [FK]

Yhdellä asiakkaalla on yksi Y-tunnus

Relaatio poistetaan ja sijoitetaan viiteavaintaulun sarakkeet perusavaintauluun.

Asiakastaulu (peessi)
Asiakasnumero: INTEGER NOT NULL [PK]
Yritys VARCHAR(20) NOT NULL
Y-tunnus VARCHAR(9) NOT NULL

Purettu yksi-yhteen-liitos

Yksi-moneen
Tämä on relaatio, jota tavoitellaan. Esimerkiksi asiakkaalla on monta yhteyshenkilöä. Yhteyshenkilöiden tiedot sijoitetaan omaan tauluun ja rivit kytketään asiakkaaseen viiteavaimen (foreign key) avulla.

Yksi-moneen-relaatio

Yhdellä asiakkaalla on monta yhteyshenkilöä

Monta-moneen
Monta-moneen-relaatio on kielletty. Se puretaan kahdeksi yksi-moneen-relaatioksi uuden taulun eli ns. välittävän käsitteen avulla.

monta-moneen-relaatio

Seuraavassa kuvassa on esimerkki relaation purkamisesta kahdeksi yksi-moneen relaatioksi:

Välittävä käsite

 Pages 2
Find a Page…
Home
Relaatiot ja liitokset
Relaatiot
Yksi-yhteen
Yksi-moneen
Monta-moneen
Clone this wiki locally
https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat.wiki.git
