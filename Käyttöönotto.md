# Käyttöönotto

## Valmistelut ennen käyttöönottoa

Hakemistopalvelimella pitää olla kiinteä IP-osoite, eikä sen nimeä voi muuttaa enää hakemistopalvelun käyttöönoton jälkeen. Kun käyttöjärjestelmä on asennettu, **Server Manager**-ohjelmalla määritellään palvelimen nimi, IP-asetukset, aikavyöhyke ja tarvittaessa otetaan IE Enhanced Configuration-asetus pois käytöstä pääkäyttäjiltä.

![Server Manager-sovelluksen ikkuna](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/server%20manager.png)

_Server Manager-ohjelmalla tehdää käyttöönoton valmistelu ja varsinainen Active Directory-roolin lisäys_

Ensimmäisessä vaiheessa vaihdetaan tietokoneen nimi ja IP-osoite:

![Tietokoneen asetukset Server Manager-ohjelmassa](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/computer%20settings.png)

_Tietokoneen nimi (1) ja IP-osoite (2) sekä aikavyöhyke (3) on muutettava ennen AD-roolin lisäystä. Tarvittaessa muutetaan sallittujen selainsivujen asetusta (4) ja etäkäyttöasetuksia (5)_

Seuraavassa kuvassa on päivitetyt asetukset, jotka toimivat luokan A253 Hyper-V-ympäristössä:

![Hyper-V-ympäristön vaatimat asetusmuutokset](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/correct%20settings.png)

## Hakemistopalvelinroolin lisäys
ActiveDirectory-rooli lisätään koneen nimi- ja IP-asetusmuutosten jälkeen. Roolin lisäksi ei valita muita rooleja tai ominaisuuksia, joita ohjelma ei valitse automaattisesti. AD-roolin lisäyksen jälkeen voi valita asennettavaksi useampia rooleja samalla kertaa.

![AD-roolin valinta](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/ad%20role.png)

Kun rooli on valittu, ohjelma avaa automaattisesti ikkunan, jossa on listattu AD:n hallintaan liittyvät työkalut, jotka asennetaan samalla. Muita ominaisuuksia ei valita näiden lisäksi.

Kun rooli ja siihen liittyvät ominaisuudet on valittu, on mahdollista tallentaa tehdyt valinnat tulevaisuuden automaattiasennuksia varten:

![Asetusten tallentaminen ja automaattinen uudelleenkäynnistys](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/role%20settings.png)

_Palvelin voidaan käynnistää automaattisesti uudelleen roolin lisäyksen jälkeen (1). Tehdyt astukset saadaan tallennettua XML-muodossa (2)._


# Hakemistonpalvelun asetukset
Roolin lisäyksen jälkeen käynnistetään palvelun konfigurointi-ohjelma

![Hakemistopalvelun konfigurointivaihtoehdot](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/promote%20to%20domain%20controller.png)

_Ohjelman voi käynnistää roolien lisäys-dialogista (1) tai jos se on jo suljettu, ilmoituksista (2)._

Konfigurointiohjelma tarjoaa mahdollisuuden kokonaan uuden AD-järjestelmän luomiseen tai uuden hakemistopalvelimen lisäämiseen olemassa olevaan järjestelmään.

![Käyttöönottovaihtoehdot](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/Deployment%20choices.png)

_Ensin valitaan ollaanko lisäämässä palvelinta olemassa olevaan järjestelmään vai luodaanko uusi järjestelmä (forest) (1). Jos täydennetään olemassa olevaa järjestelmää annetaan toimialueen tai metsän nimi (2) sekä käyttäjätunnus, jolla on oikeudet lisäämiseen (3)._

Kun luodaan kokonaisuudessaan uusi järjestelmä, luodaan hakemistopuiden **metsä (forest)**. Hakemistopuut koostuvat **toimialueista (domain)**. Suurella yrityksellä saattaa olla useita toimialueita. Esim. firma.com on metsä, jossa on torimialueena emea.firma.com, apac.firma.com ja natam.firma.com. Tarvittaessa toimialue voidaan myös muodostaa pienemmistä osista, esim. finland.emea.firma.com. Pienissä ja keskisuurissa yrityksissä toimialue ja metsä ovat samoja.

![Uuden metsän luominen](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/new%20forest.png)

_Kuvassa luodaan uusi metsä ja samalla toimialue. `firma.intra`. Toimialuepääte `intra` on tarkoitettu ainoastaan organisaatiooiden sisäiseen liikenteeseen._

Kun luodaan ensimmäinen hakemistopalvelin, samalla asennetaan DNS-palvelin ja koenesta tulee metsää hallitseva hakemistopalvelin **Global Catalog Server (GC)**.

![Metsän hallintapalvelimen asetukset](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/forest%20settings.png)

_Asetuksissa määritellään kuinka vanhoja Windows Server-versioita voi käyttää metsässä tai toimialueessa (1), asennetaanko DNS-palvelin (2) ja mikä on  hakemistopalvelimen tietojen palautussalasana (3). Termi ROOC viittaa palvelimeen, jossa on tarvittavat tiedot, mutta jonka tietoja ei voi suoraan päivittää, vaan se saa tietonsa toiselta palvelimelta._

Koska toimialueen ja metsän verkkotyyppi on `intra`, sitä ei löydy internetin DNS-hierarkiasta. Tästä syystä saadaan varoitus siitä, ettei ns. DNS-delegointia voida tehdä. Jos tyyppi olisi esim. `com`, delegoinnissa kerrottaisiin com-päätteistä vastaavalle internetin DNS-palvelimelle, mistä IP-osoitteista tämän organisaation DNS-palvelimet löytyvät. Verkkotyypit `intra` ja `local` on erityisesti tarkoitettu verkoille, joiden koneiden ei haluta missään tilanteessa näkyvän internetissä.

![DNS-delegointivaroitus](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/dns%20delegation%20warning.png)

Tehdyt asetukset kannattaa tallentaa, jolloin uudelleenasennus voidaan suorittaa Powershell-scriptin avulla:

![Asetusten tallentaminen skriptinä](https://github.com/samuelnieminen/ActiveDirectorySetup/blob/main/docs/pictures/deployment%20script.png)

Skripti tallentuu väliaikaistiedostona, jonka nimi pitää muuttaa ja tallentaa se järkevään paikkaan.


