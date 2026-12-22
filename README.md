# ILPilot – julkaisut

Tästä reposta ILPilot-laitteet hakevat ohjelmistopäivitykset. Lähdekoodi on erillisessä, yksityisessä repossa.

## Sisältö

| Tiedosto | Mitä se on |
|---|---|
| `vakaa.json` | vakaan kanavan manifesti (oletus kaikissa laitteissa) |
| `beta.json` | beta-kanavan manifesti (testilaitteet) |
| Releases | allekirjoitetut ohjelmatiedostot `ILPilot-<versio>.bin` |

Manifestit ja julkaisut tekee julkaisutyökalu `julkaise.py`. Älä muokkaa manifesteja käsin: muokattu manifesti ei läpäise allekirjoituksen tarkistusta, ja laitteet hylkäävät sen.

## Turvallisuus

- Jokainen ohjelmatiedosto ja manifesti on allekirjoitettu (ECDSA P-256). ILPilot hyväksyy vain tiedostot, jotka on allekirjoitettu julkaisijan yksityisellä avaimella. Yksityiset avaimet eivät ole tässä repossa.
- Ladattu tiedosto tarkistetaan SHA-256-tiivisteellä ennen käyttöönottoa, ja uusi versio on 10 minuuttia koekäytössä. Jos se ei toimi, laite palaa edelliseen versioon.
- Laite asentaa palvelimelta vain uudemman version kuin sillä on käytössä.
- Julkaisut ovat muuttumattomia (release immutability), eikä `main`-haaraa voi poistaa tai kirjoittaa yli.

## Julkaisu (julkaisijalle)

1. Nosta versio (`version.h`: `ILPILOT_VERSION`) ja käännä. Arduino IDE: **Sketch → Export Compiled Binary** (XIAO ESP32-S3, Default with spiffs).
2. `python julkaise.py julkaise build\...\ESP32-GREE.ino.bin --kanava beta --muutokset muutokset.txt`
   (versio luetaan ohjelmatiedostosta; muutokset.txt: yksi muutos per rivi)
3. Työkalu tekee kansioon `julkaisu` allekirjoitetun tiedoston `ILPilot-<versio>.bin` ja manifestin `beta.json` (tai `vakaa.json`).
4. GitHub: **Releases → Draft a new release**, tagi `v<versio>`, liitä `ILPilot-<versio>.bin`. Beta-julkaisuun ruksi *Set as a pre-release*. Tallenna luonnoksena, tarkista ja julkaise.
5. Lataa manifesti tähän repoon (**Add file → Upload files**) vasta, kun julkaisu on julkaistu. Laitteet näkevät uuden version seuraavassa tarkistuksessa.

Julkaisu tehdään aina ensin luonnoksena. Muuttumattoman julkaisun versionumeroa ei voi käyttää uudelleen.
