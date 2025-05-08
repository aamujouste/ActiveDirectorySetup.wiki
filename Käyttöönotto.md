# Käyttöönotto

## Valmistelut ennen käyttöönottoa
Hakemistopalvelimelle pitää olla kiinteä IP-osoite, eikä sen nimeä voi muuttaa enää hakemistopalvelimen käyttöönoton jälkeen. Kun käyttöjärjestelmä on asennettu, **Server Manager**-ohjelmalla määritellään palvelimen nimi, IP-asetukset, aikavyöhyke ja tarvittaessa otetaan IE Enhanced Configuration -asetus pois käytöstä pääkäyttäjiltä.

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/1.servermanager.png)

_Server Manager -ohjelmalla tehdään käyttöönoton valmistelu ja varsinainen ActiveDirectory-roolin lisäys._

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.0.localserversettings.png)
_Mitä asetuksia muutetaan_

Muutettavat asetukset:
1. Tietokoneen nimen vaihto
2. Remote Desktop
3. Verkkoasetukset
4. Aikavyöhyke
5. IE Enhanced Security Configuration

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.1.namechange.png)
_Miten vaihdetaan tietokoneen nimi_

1. Tietokoneen nimen vaihto

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.2.remote.png)
_Miten sallitaan Remote Desktop_

2. Remote Desktop

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.3.internet.png)
_IP-asetuksia_

3. Verkkoasetukset

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.4.time.png)
_Aikavyöhyke_

4. Aikavyöhykkeen vaihto Suomen aikavyöhykkeeseen

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.5.security.png)
_IE Enhanched Security Configuration_

5. IE Enhanched Security Configuration sammutus

Seuraavassa kuvassa on päivitetyt asetukset, jotka toimivat luokan A253 Hyper-V ympäristössä.
![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.6.correctedsettings.png)
_Oikeat asetukset_

## Hakemistopalvelinroolin lisäys
ActiveDirectory-rooli lisätään koneen nimi ja IP-asetusmuutosten jälkeen. Roolin lisäksi ei valita muita rooleja tai ominaisuuksia, joita ohjelma ei valitse automaattisesti. AD-roolin asetuksen jälkeen voi valita asennettavaksi useampia rooleja samalla kertaa.
![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/3.0.ADRole.png)
Kun rooli on valittu, ohjelma avaa automaattisesti ikkunan, jossa on listattu AD:n hallintaan liittyvät työkalut, jotka asennetaan samalla. Muita ominiasuuksia ei valita näiden lisäksi.