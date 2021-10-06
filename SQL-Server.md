# SQL Server Express
Tietokannan asennustiedot löytyvät  https://www.microsoft.com/en-US/download/confirmation.aspx?id=101064 

## Keskeiset asetukset

| Asetus | Arvo |
|---|---| 
Asennushakemisto | `C:\Program Files\Microsoft SQL Server\`
Instanssinimi | `SQLExpress`
Instanssi-ID | 'SQLEXPRESS'
Lajittelu | 'Finnish_Swedish_CI_AS'
Autentikaatio | Seka-autentikaatio (mixed mode), pääkäyttäjä koneen Admin-tunnus
SA:n salasana | Q2werty
Datahakemisto | C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data
Lokihakemisto | C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data
Varmistushakemisto | C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Backup
Sallittu Filestream käyttö (Rasti kaikkiin)

Tietokannan hallintajärjestelmälle annettiin oikeudet levyhuoltoon ja R-kieli poistettiin käytöstä. Filestream otettiin käyttöön ja sallittiin siihen liittyvät etäyhteydet. Muutoin käytettiin oletusasetuksia.

## Palomuuri
SQL Server instanssi tarvitsee liikenteen sallimisen sen käyttämän TCP-portin. Jokaisella instanssilla on oma portti. Ensimmäisen instanssin porttinumero on '1433' Windows Defender palomuuri 

# SQL Server Management Studio SSMS
Graafinen hallintatyökalu asennettiin seuraavan hakemistoon: 'C:\Program Files (x86)\Microsoft SQL Server Management Studio 18'

Asetusmuunnokset

Sovelluskehitystä varten sallitaan tietokannan rakenteiden muuttaminen siten, että dataa sisältävä taulu voidaan tuhota. asetus löytyy Tools- valikosta valinnasta Options. 

