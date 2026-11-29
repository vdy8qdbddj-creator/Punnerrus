# Punnerruslaskin 💪

PWA-sovellus päivittäisten punnerrusten seurantaan. Käyttöliittymä on suomeksi.

## Ominaisuudet

- 📈 Kertyvä viiva viikolle, kuukaudelle ja vuodelle, edellinen jakso haaleana taustalla
- 🎯 Päivätavoite liukusäätimellä: katkoviiva näyttää tahdin (tallennetaan puhelimeen, avain `punnerrus_paivatavoite`)
- 📋 Historia ja merkintöjen muokkaus
- 📱 Toimii offline (PWA)
- 💾 Merkinnät tallennetaan puhelimeen (`localStorage`, avain `punnerrus_data`)
- 📤 Varmuuskopio tiedostoon `punnerrukset.csv` ja tuonti takaisin ilman duplikaatteja

Puhelimessa oleva tieto on edelleen muotoa `{ "VVVV-KK-PP": määrä }`. Vanhat merkinnät säilyvät. Kelvoton avain tai määrä ohitetaan, ja merkkijonona tallennettu luku (esim. `"20"`) muutetaan kokonaisluvuksi.

## Asennus iPhoneen / iPadiin

1. Avaa sivu Safarissa: `https://vdy8qdbddj-creator.github.io/Punnerrus/`
2. Paina **Jaa**-painiketta (neliö nuolella)
3. Valitse **Lisää Koti-valikkoon**
4. Paina **Lisää** – sovellus ilmestyy kotinäytölle

Kotinäytön kuvake tulee tiedostosta `icons/apple-touch-icon.png`.

Jos sovellus on jo kotinäytöllä, avaa se kerran verkossa päivityksen jälkeen. Palvelintyöntekijän välimuisti on `punnerrus-v3`, joten uusi versio korvaa vanhan.

## Varmuuskopio iPhonessa

Merkinnät ovat vain tässä puhelimessa, kunnes ne viedään tiedostoon. Jos Safarin tiedot tyhjennetään, historia katoaa puhelimesta. Tiedosto Dropboxissa säilyy.

1. Avaa sovellus ja paina alareunasta **Varmuus**.
2. Paina **Jaa varmuuskopio**.
3. Valitse **Tallenna tiedostoihin**.
4. Valitse sijainniksi **Dropbox** ja kansio **Terveys**. Luo kansio, jos sitä ei ole.
5. Tiedoston nimeksi `punnerrukset.csv`. Jos tiedosto on jo olemassa, valitse **Korvaa**.

Dropbox-polku, jota terveysbotti lukee:

```text
/Terveys/punnerrukset.csv
```

Älä avaa tiedostoa Numbersissa tai Excelissä ennen tallennusta. Tallenna jaon tuottama tiedosto sellaisenaan, jotta pilkut ja päivämäärät säilyvät.

Jos jako ei tarjoa tiedostoa, käytä **Lataa punnerrukset.csv** ja siirrä ladattu tiedosto samaan kansioon.

Sovellus muistuttaa tilastojen yläreunassa, jos merkintöjä on eikä varmuuskopiota ole tehty 7 päivään. **Myöhemmin** piilottaa muistutuksen siksi aikaa, kun sovellus pidetään auki.

### Tuonti

**Varmuus → Tuo tiedosto** lukee CSV:n ja yhdistää sen puhelimen merkintöihin:

- uusi päivä lisätään
- sama päivä ja sama määrä jätetään ennalleen (ei duplikaattia)
- sama päivä ja eri määrä: suurempi määrä jää voimaan
- puhelimessa olevia päiviä ei poisteta, vaikka niitä ei olisi tiedostossa
- tiedoston kahdesti esiintyvä päivä yhdistetään suurempaan määrään
- kelvoton rivi ohitetaan

## CSV-muoto

Tämän osion perusteella tiedoston voi jäsentää ilman arvailua. Vientitiedosto käyttää aina tätä muotoa.

| Asia | Arvo |
| --- | --- |
| Tiedostonimi | `punnerrukset.csv` |
| Dropbox-polku | `/Terveys/punnerrukset.csv` |
| Merkistö | UTF-8, ei BOM-tavua |
| Rivinvaihto | `\n` (tuonti hyväksyy myös `\r\n`) |
| Erotin | pilkku `,` |
| Otsikko | ensimmäinen rivi, pakollinen |
| Rivimäärä | yksi tietorivi per päivä |

| Sarake | Esimerkki | Merkitys |
| --- | --- | --- |
| `paiva` | `2026-11-29` | Kalenteripäivä muodossa `VVVV-KK-PP`. Ei kellonaikaa eikä aikavyöhykettä. Päivä on se paikallinen päivä, jolle punnerrukset kirjattiin. |
| `punnerrukset` | `40` | Kokonaisluku väliltä 1–9999. Sinä päivänä tehdyt punnerrukset. Nollaa ja päiviä ilman merkintää ei kirjoiteta tiedostoon. |

- Päivät ovat nousevassa järjestyksessä (`2026-01-03` ennen `2026-01-05`).
- Sama päivä esiintyy korkeintaan kerran.
- Arvoja ei laiteta lainausmerkkeihin. Päivässä ja määrässä ei ole pilkkua, välilyöntiä eikä desimaalia.
- Rivi, joka alkaa merkillä `#`, ei ole merkintä. Botti ohittaa sen. Vienti kirjoittaa korkeintaan yhden tällaisen rivin, jos päivätavoite on asetettu: `# tavoite_paiva,40`. Luku on tavoite punnerruksia yhtä päivää kohti (0–300), ei kyseisen päivän saldokirjaus. Tuonti palauttaa tavoitteen tästä rivistä. Jos riviä ei ole, puhelimen tavoite jätetään ennalleen.

```csv
# tavoite_paiva,40
paiva,punnerrukset
2026-01-03,40
2026-01-05,25
```

Tuonti on vienoa väljempi, jotta käsin korjattu tiedosto ei hylkää koko historiaa. Vienti ei käytä näitä muunnelmia.

- Erotin saa olla puolipiste, jos otsikkorivillä on enemmän puolipisteitä kuin pilkkuja.
- Päiväsarakkeen otsikoksi kelpaa `paiva`, `päivä`, `pvm`, `date` tai `day`.
- Määrä-sarakkeen otsikoksi kelpaa `punnerrukset`, `punnerrus`, `maara`, `määrä`, `count`, `pushups`, `push-ups` tai `reps`.
- Päivämäärä saa olla myös `P.K.VVVV` tai `PP.KK.VVVV` (esimerkiksi `3.1.2026`).
- UTF-8-BOM otsikon edessä ohitetaan.

## GitHub Pages -julkaisu

1. Luo uusi repository nimellä `punnerruslaski`
2. Kopioi kaikki tiedostot repositoryyn
3. Mene **Settings → Pages**
4. Valitse Source: **Deploy from a branch → main → / (root)**
5. Tallenna – sivu julkaistaan minuuteissa

Sovelluksessa ei ole build-vaihetta. Sivut julkaistaan suoraan repositorion juuresta.

## Tiedostorakenne

```
Punnerrus/
├── index.html
├── manifest.json
├── service-worker.js
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    └── apple-touch-icon.png
```
