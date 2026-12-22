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

1. Arduino IDE: **Sketch → Export Compiled Binary** (XIAO ESP32-S3, Default with spiffs).
2. `python julkaise.py --versio 1.0.1 --kanava vakaa --muutokset muutokset.txt build\...\ESP32-GREE.ino.bin`
3. Työkalu tekee allekirjoitetun tiedoston `ILPilot-1.0.1.bin` ja päivitetyn manifestin.
4. GitHub: **Releases → Draft a new release**, tagi `v1.0.1`, liitä `ILPilot-1.0.1.bin`. Tarkista ja julkaise.
5. Lataa päivitetty `vakaa.json` (tai `beta.json`) tähän repoon. Laitteet näkevät uuden version seuraavassa yötarkistuksessa.

Julkaisu tehdään aina ensin luonnoksena. Muuttumattoman julkaisun versionumeroa ei voi käyttää uudelleen.
