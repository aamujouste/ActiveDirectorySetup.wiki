# Käyttöönotto

## Valmistelut ennen käyttöönottoa
Hakemistopalvelimelle pitää olla kiinteä IP-osoite, eikä sen nimeä voi muuttaa enää hakemistopalvelimen käyttöönoton jälkeen. Kun käyttöjärjestelmä on asennettu, **Server Manager**-ohjelmalla määritellään palvelimen nimi, IP-asetukset, aikavyöhyke ja tarvittaessa otetaan IE Enhanced Configuration -asetus pois käytöstä pääkäyttäjiltä.

![ServerManager](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/1.servermanager.png)

_Server Manager -ohjelmalla tehdään käyttöönoton valmistelu ja varsinainen ActiveDirectory-roolin lisäys._

![LocalServer](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.0.localserversettings.png)

_Mitä asetuksia muutetaan_

Muutettavat asetukset:
1. Tietokoneen nimen vaihto
2. Remote Desktop
3. Verkkoasetukset
4. Aikavyöhyke
5. IE Enhanced Security Configuration

***

1.
![NameChange](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.1.namechange.png)

_Miten vaihdetaan tietokoneen nimi_
***

2.
![RemoteDesktop](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.2.remote.png)

_Miten sallitaan Remote Desktop_
***

3.
![IPSettings](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.3.internet.png)

_IP-asetuksia_
***

4.
![Timezone](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.4.time.png)

_Aikavyöhyke_
***

5.
![IE](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.5.security.png)

_IE Enhanched Security Configuration_
***

Seuraavassa kuvassa on päivitetyt asetukset, jotka toimivat luokan A253 Hyper-V ympäristössä.
![AllChanges](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/2.6.correctedsettings.png)

_Oikeat asetukset_

## Hakemistopalvelinroolin lisäys
ActiveDirectory-rooli lisätään koneen nimi ja IP-asetusmuutosten jälkeen. Roolin lisäksi ei valita muita rooleja tai ominaisuuksia, joita ohjelma ei valitse automaattisesti. AD-roolin asetuksen jälkeen voi valita asennettavaksi useampia rooleja samalla kertaa.
![ADRole](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/3.0.ADRole.png)

Kun rooli on valittu, ohjelma avaa automaattisesti ikkunan, jossa on listattu AD:n hallintaan liittyvät työkalut, jotka asennetaan samalla. Muita ominaisuuksia ei valita näiden lisäksi.

Kun rooli ja siihen liittyvät ominaisuudet on valittu, on mahdollista tallentaa tehdyt valinnat tulevaisuuden automaattiasennuksia varten:
![Export](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/3.1.export.png)

_Palvelin voidaan käynnistää automaattisesti uudelleen roolin lisäyksen jälkeen (1). Tehdyt asetukset saadaan tallennettua XML-muodossa (2)._

# Hakemistopalvelun asetukset
Roolin lisäyksen jälkeen käynnistetään palvelun konfigurointiohjelma.
![Configuration](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/4.0.promote.png)

_Ohjelman voi käynnistää roolien lisäys -dialogista (1) tai jos sen on sulkenut, niin ilmoituksista (2)._

Konfigurointiohjelma tarjoaa mahdollisuuden kokonaan uuden AD-järjestelmän luomiseen tai uuden hakemistopalvelimen lisäämiseen olemassa olevaan järjestelmään.

Ensin valitaan ollaanko lisäämässä palvelinta olemassa olevan järjestelmään vai luodaanko uusi järjestelmä (forest). Jos täydennetään olemassa olevaa järjestelmää annetaan toimialueen tai metsän nimi sekä käyttäjätunnus, jolla on oikeudet lisäämiseen.

Kun luodaan kokonaisuudessaan uusi järjestelmä, luodaan hakemistopuiden **metsä (forest)**. Hakemistopuut koostuvat **toimialueista (domain)**. Suurella yrityksellä saattaa olla useita toimialueita. Esim. firma.com on metsä, jossa on toimialueena emea.firma.com, apac.firma.com ja hatam.firma.com. Tarvittaessa toimialue voidaan myös muodostaa pienemmistä osista, esim. finland.emea.firma.com. Pienissä ja keskisuurissa yrityksissä toimialue ja metsä ovat samoja.

![NewForest](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/5.0.domainservices.png)

_Kuvassa luodaan uusi metsä ja samalla toimialue `firma.intra`. Toimialuepääte `intra` on tarkoitettu ainoastaan organisaation sisäiseen liikenteeseen._

Kun luodaan ensimmäinen hakemistopalvelin, samalla asennetaan DNS-palvelin ja koneesta tulee metsää hallitseva hakemistopalvelin **Global Catalog Server (GC)**.

![Password](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/5.1.options.png)
Metsän hallintapalvelimen asetukset

__Asetuksissa määritellään kuinka vanhoja Windows Server -versioita voi käyttää metsässä tai toimialueessa (1), asennetaanko DNS-palvelin (2) ja mikä on hakemistopalvelimen tietojen palautussalasana (3). Termi RODC viittaa palvelimeen, jossa on tarvittavat tiedot, mutta jonka tietoja ei voi suoraan päivittää, vaan se saa tietonsa toiselta palvelimelta.__

Koska toimialueen ja metsän verkkotyyppi on `intra`, sitä ei löydy internetin DNS-hierarkiasta. Tästä syystä saadaan varoitus siitä ettei ns. DNS-delegointia voida tehdä. Jos tyyppi olisi esim. `com` delegoinnissa kerrottaisiin com-päätteistä vastaavalle internetin DNS-palvelimelle, mistä IP-osoitteista tämän organisaation DNS-palvelimet löytyvät. Verkkotyypit `intra`ja `local` on erityisesti tarkoitettu verkoille, joiden koneiden ei haluta missään tilanteessa näkyvän internetissä.

Tehdyt asetukset kannattaa tallentaa, jolloin uudelleenasennus voidaan suorittaa PowerShell-skriptin avulla:

![Saving](https://github.com/aamujouste/ActiveDirectorySetup/blob/main/docs/pictures/5.2.viewscript.png)

Skripti tallentuu väliaikaistiedostona, jonka nimi pitää muuttaa ja tallentaa se järkevään paikkaan.