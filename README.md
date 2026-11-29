# Punnerruslaskin 💪

PWA-sovellus punnerrusten, leuanvetojen ja lihaskunnon seurantaan. Käyttöliittymä on suomeksi.

## Ominaisuudet

- 📈 Kertyvä viiva viikolle, kuukaudelle ja vuodelle, edellinen jakso haaleana taustalla
- 🎯 Päivätavoite liukusäätimellä: katkoviiva näyttää tahdin (tallennetaan puhelimeen, avain `punnerrus_paivatavoite`)
- 📋 Historia ja merkintöjen muokkaus
- 📱 Toimii offline (PWA)
- 💾 Merkinnät tallennetaan puhelimeen (`localStorage`, avain `punnerrus_data`)
- 📤 Yksi varmuuskopio `liikunta.csv`. Vanhat `punnerrukset.csv` ja `lihaskunto.csv` voi yhä tuoda.
- 🏋️ Lihaskunto-osio: oma liikelista, sarjojen kuittaus, **Tallenna päivän suoritus**, ajastin ja muistutus valittuina viikonpäivinä
- 💪 Leuanveto omalla välilehdellä: sama laskuri, tavoite ja kuvaaja kuin punnerruksissa

Alareunan välilehdet ovat **Punnerrus**, **Leuanveto**, **Lihaskunto**, **Historia** ja **Varmuus**. Otsikko on `Punnerruslaskin` tai `Leuanvetolaskin` sen mukaan, kumpi laskuri on auki. Historia näyttää saman päivän punnerrukset, leuanvedot ja lihaskunnon liikkeet (tehdyt sarjat sekä toistot tai sekunnit).

Puhelimessa punnerrukset ovat yhä muodossa `{ "VVVV-KK-PP": määrä }` avaimessa `punnerrus_data`. Leuanvedot ovat samassa muodossa avaimessa `leuanveto_data`, tavoite avaimessa `leuanveto_paivatavoite`. Vanhat punnerrukset säilyvät. Lihaskunto käyttää avaimia `lihaskunto_exercises`, `lihaskunto_log` ja `lihaskunto_days`.

## Asennus iPhoneen / iPadiin

1. Avaa sivu Safarissa: `https://vdy8qdbddj-creator.github.io/Punnerrus/`
2. Paina **Jaa**-painiketta (neliö nuolella)
3. Valitse **Lisää Koti-valikkoon**
4. Paina **Lisää** – sovellus ilmestyy kotinäytölle

Kotinäytön kuvake tulee tiedostosta `icons/apple-touch-icon.png`.

Jos sovellus on jo kotinäytöllä, avaa se kerran verkossa päivityksen jälkeen. Palvelintyöntekijän välimuisti on `punnerrus-v5`, joten uusi versio korvaa vanhan.

## Varmuuskopio iPhonessa

Merkinnät ovat vain tässä puhelimessa, kunnes ne viedään tiedostoon. Jos Safarin tiedot tyhjennetään, historia katoaa puhelimesta. Tiedosto Dropboxissa säilyy.

1. Avaa sovellus ja paina alareunasta **Varmuus**.
2. Paina **Jaa varmuuskopio**.
3. Valitse **Tallenna tiedostoihin**.
4. Valitse sijainniksi **Dropbox** ja kansio **Terveys**. Luo kansio, jos sitä ei ole.
5. Tiedoston nimeksi `liikunta.csv`. Jos tiedosto on jo olemassa, valitse **Korvaa**.

Dropbox-polku:

```text
/Terveys/liikunta.csv
```

Samassa tiedostossa ovat punnerrukset, leuanvedot ja lihaskunto. Älä avaa tiedostoa Numbersissa tai Excelissä ennen tallennusta. Tallenna jaon tuottama tiedosto sellaisenaan.

Jos jako ei tarjoa tiedostoa, käytä **Lataa liikunta.csv** ja siirrä ladattu tiedosto samaan kansioon.

Sovellus muistuttaa yläreunassa, jos merkintöjä on eikä `liikunta.csv`-kopiota ole tehty 7 päivään. **Myöhemmin** piilottaa muistutuksen siksi aikaa, kun sovellus pidetään auki.

### Tuonti

**Varmuus → Tuo tiedosto** tunnistaa tiedoston otsikosta.

- `liikunta.csv` tuo punnerrukset, leuanvedot ja lihaskunnon
- vanha `punnerrukset.csv` (`paiva,punnerrukset`) tuo vain punnerrukset
- vanha `lihaskunto.csv` tuo vain lihaskunnon

Puuttuva laji ei pyyhi muita merkintöjä. Punnerrus- ja leuanvetorivit yhdistetään näin:

- uusi päivä lisätään
- sama päivä ja sama määrä jätetään ennalleen (ei duplikaattia)
- sama päivä ja eri määrä: suurempi määrä jää voimaan
- puhelimessa olevia päiviä ei poisteta, vaikka niitä ei olisi tiedostossa
- tiedoston kahdesti esiintyvä päivä yhdistetään suurempaan määrään
- kelvoton rivi ohitetaan

## liikunta.csv

Vienti kirjoittaa aina tämän tiedoston. Yksi rivi on yksi suoritus: päivän punnerrussumma, päivän leuanvetosumma tai lihaskuntoliikkeen kuitatut sarjat.

| Asia | Arvo |
| --- | --- |
| Tiedostonimi | `liikunta.csv` |
| Dropbox-polku | `/Terveys/liikunta.csv` |
| Merkistö | UTF-8, ei BOM-tavua |
| Rivinvaihto | `\n` (tuonti hyväksyy myös `\r\n`) |
| Erotin | pilkku `,` |
| Otsikko | `paiva,laji,liike,sarjat,maara,yksikko` |

`#`-rivit eivät ole suorituksia.

| Kommentti | Merkitys |
| --- | --- |
| `# tavoite_punnerrus,25` | Punnerrusten päivätavoite, 1–300. Puuttuva rivi ei muuta puhelimen tavoitetta. |
| `# tavoite_leuanveto,8` | Leuanvetojen päivätavoite, samoin. |
| `# paivat,ti,pe` | Lihaskuntopäivät. Koodit `ma`, `ti`, `ke`, `to`, `pe`, `la`, `su`. |
| `# liikkeet` | Liikelista on mukana. |
| `# liike,tunnus,nimi,sarjat,toistot,yksikko,tarkenne` | Yksi liike. `yksikko` on `kpl` tai `s`. |

| Sarake | Esimerkki | Merkitys |
| --- | --- | --- |
| `paiva` | `2026-11-29` | Paikallinen päivä, `VVVV-KK-PP`. |
| `laji` | `punnerrus` | `punnerrus`, `leuanveto` tai `lihaskunto`. |
| `liike` | `Lankku` | Punnerruksella ja leuanvedolla nimi on `Punnerrus` tai `Leuanveto`. Lihaskunnolla liikkeen nimi. |
| `sarjat` | `3` | Lihaskunnolla kuitatut sarjat. Punnerruksella ja leuanvedolla tyhjä. |
| `maara` | `50` | Päivän punnerrukset tai leuanvedot, tai toistot/sekunnit yhdessä sarjassa. |
| `yksikko` | `kpl` | `kpl` tai `s`. |

```csv
# tavoite_punnerrus,25
# tavoite_leuanveto,8
# paivat,ti,pe
# liikkeet
# liike,kyykky,Kyykky,3,15,kpl,
# liike,lankku,Lankku,3,30,s,
paiva,laji,liike,sarjat,maara,yksikko
2026-11-29,punnerrus,Punnerrus,,50,kpl
2026-11-29,leuanveto,Leuanveto,,8,kpl
2026-11-29,lihaskunto,Lankku,3,30,s
```

Tuonti yhdistää rivit puhelimen tietoihin. Sama päivä ja sama laji: suurempi määrä tai suurempi sarjamäärä jää. Puhelimen muita päiviä ei poisteta. Lihaskuntopäivät ja liikelista tulevat kommenttiriveistä, jos ne ovat tiedostossa.

## CSV-muoto, vanha punnerrukset.csv

Vienti ei enää kirjoita tätä tiedostoa. Tuonti lukee sen yhä, jotta Dropboxissa oleva vanha varmuuskopio toimii. Muoto on ennallaan:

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
- Rivi, joka alkaa merkillä `#`, ei ole merkintä. Vanha tiedosto voi sisältää `# tavoite_paiva,40`. Luku on tavoite punnerruksia yhtä päivää kohti (0–300). Tuonti palauttaa tavoitteen tästä rivistä. Jos riviä ei ole, puhelimen tavoite jätetään ennalleen.

```csv
# tavoite_paiva,40
paiva,punnerrukset
2026-01-03,40
2026-01-05,25
```

Tuonti on vientiä väljempi, jotta käsin korjattu tiedosto ei hylkää koko historiaa. Vienti ei käytä näitä muunnelmia.

- Erotin saa olla puolipiste, jos otsikkorivillä on enemmän puolipisteitä kuin pilkkuja.
- Päiväsarakkeen otsikoksi kelpaa `paiva`, `päivä`, `pvm`, `date` tai `day`.
- Määrä-sarakkeen otsikoksi kelpaa `punnerrukset`, `punnerrus`, `maara`, `määrä`, `count`, `pushups`, `push-ups` tai `reps`.
- Päivämäärä saa olla myös `P.K.VVVV` tai `PP.KK.VVVV` (esimerkiksi `3.1.2026`).
- UTF-8-BOM otsikon edessä ohitetaan.

## Lihaskunto

Alareunan **Lihaskunto** on päivän kuittauslista. Oletusliikkeet:

| Liike | Tavoite | Yksikkö |
| --- | --- | --- |
| Kyykky | 3 × 15 | toistot |
| Askelkyykky | 3 × 10/jalka | toistot, tarkenne `jalka` |
| Lantionnosto | 3 × 15 | toistot |
| Lankku | 3 × 30 s | sekunnit |

Liikkeitä voi lisätä, nimetä uudelleen, poistaa ja niille voi asettaa sarjat sekä toistot tai sekunnit. Aikaliikkeessä **▶**-painike käynnistää lähtölaskennan. Ajan loppuessa sarja kuitataan. Sarjan voi kuitata myös ilman ajastinta.

Liike on tehty, kun sen kaikki sarjat on kuitattu. Yläreuna näyttää esimerkiksi `1/4` ja tekstin `liikettä tehty`. Aiemmat päivät listataan saman näkymän alaosassa.

Lihaskuntopäivät ovat oletuksena tiistai ja perjantai. Jos kuluva päivä on valittu ja kaikki liikkeet eivät ole vielä tehtyjä, punnerrus- ja leuanvetosivun yläreunassa on muistutus. Muistutus on sovelluksen sisällä. Push-ilmoituksia ei lähetetä. Sarjojen kuittaus jää puhelimeen heti. **Tallenna päivän suoritus** vahvistaa päivän, ja sama päivä näkyy Historiassa liikekohtaisesti (tehdyt sarjat sekä toistot tai sekunnit).

Puhelimen liikelista on taulukko avaimessa `lihaskunto_exercises`. Päiväkirja on avaimessa `lihaskunto_log`:

```json
{
  "2026-11-27": {
    "exercises": [
      { "id": "kyykky", "name": "Kyykky", "sets": 3, "reps": 15, "unit": "kpl", "qualifier": "", "done": 3 }
    ]
  }
}
```

`unit` on `kpl` (toistot) tai `s` (sekunnit). `done` on kuitattujen sarjojen määrä. Päivää ei tallenneta, jos yhtään sarjaa ei ole kuitattu. Viikonpäivät ovat avaimessa `lihaskunto_days` numeroina 0–6 (0 = sunnuntai). Jos avainta ei ole, käytössä ovat tiistai ja perjantai.

## lihaskunto.csv, vanha tuonti

Vienti ei enää kirjoita erillistä `lihaskunto.csv`-tiedostoa. Tuonti lukee sen yhä. Uusi vienti on `liikunta.csv`.

| Asia | Arvo |
| --- | --- |
| Tiedostonimi | `lihaskunto.csv` |
| Dropbox-polku | `/Terveys/lihaskunto.csv` |
| Merkistö | UTF-8, ei BOM-tavua |
| Rivinvaihto | `\n` (tuonti hyväksyy myös `\r\n`) |
| Erotin | pilkku `,` |
| Otsikko | `paiva,liike,sarjat,toistot,yksikko,tehty` |
| Rivimäärä | yksi rivi per liike per päivä |

`#`-rivit eivät ole kuittauksia. Vanha tiedosto voi sisältää ne, ja tuonti palauttaa niistä liikelistan ja viikonpäivät.

| Kommentti | Merkitys |
| --- | --- |
| `# liikkeet` | Liikelista on mukana tiedostossa. Jos yhtään `# liike`-riviä ei ole, lista on tyhjä. |
| `# paivat,ti,pe` | Lihaskuntopäivät. Koodit: `ma`, `ti`, `ke`, `to`, `pe`, `la`, `su`. `# paivat` ilman koodeja tarkoittaa, ettei yhtään päivää ole valittu. |
| `# liike,tunnus,nimi,sarjat,toistot,yksikko,tarkenne` | Yksi liike listan järjestyksessä. `yksikko` on `kpl` tai `s`. Tyhjä tarkenne päättyy pilkkuun. |

| Sarake | Esimerkki | Merkitys |
| --- | --- | --- |
| `paiva` | `2026-11-27` | Paikallinen kalenteripäivä, `VVVV-KK-PP`. |
| `liike` | `Kyykky` | Liikkeen nimi sinä päivänä. |
| `sarjat` | `3` | Sarjojen määrä, kokonaisluku 1–20. |
| `toistot` | `15` | Toistot sarjaa kohti, tai sekunnit jos yksikkö on `s`. Toistoilla 1–999, sekunneilla 1–3600. |
| `yksikko` | `kpl` | `kpl` = toistot, `s` = sekunnit. |
| `tehty` | `3` | Kuitatut sarjat, kokonaisluku 0–`sarjat`. Liike on tehty, kun `tehty` on yhtä suuri kuin `sarjat`. |

- Päivät ovat nousevassa järjestyksessä. Saman päivän liikkeet ovat silloisen listan järjestyksessä.
- Päivä kirjoitetaan vain, jos vähintään yksi sarja on kuitattu. Sen päivän muutkin liikkeet kirjoitetaan, myös `tehty`-arvolla 0.
- Jos nimi tai tarkenne sisältää pilkun, lainausmerkin tai rivinvaihdon, kenttä laitetaan lainausmerkkeihin ja lainausmerkki kahdentuu (`"Kyykky, syvä"`).
- Vienti ei lisää BOM-tavua.

```csv
# liikkeet
# paivat,ti,pe
# liike,kyykky,Kyykky,3,15,kpl,
# liike,askelkyykky,Askelkyykky,3,10,kpl,jalka
# liike,lantionnosto,Lantionnosto,3,15,kpl,
# liike,lankku,Lankku,3,30,s,
paiva,liike,sarjat,toistot,yksikko,tehty
2026-11-27,Kyykky,3,15,kpl,3
2026-11-27,Askelkyykky,3,10,kpl,3
2026-11-27,Lantionnosto,3,15,kpl,1
2026-11-27,Lankku,3,30,s,0
```

Tuonti yhdistää tiedoston puhelimen lihaskuntoon eikä koske punnerruksiin:

- uusi päivä lisätään
- sama päivä ja sama liike: suurempi `tehty` jää voimaan, pienempi ei korvaa puhelimen kuittausta
- puhelimen päiviä tai liikkeitä ei poisteta, vaikka niitä ei olisi tiedostossa
- jos puhelimessa ei ole vielä omia kuittauksia ja liikelista on yhä oletus, tiedoston liikelista korvaa oletuksen
- `# paivat` korvaa valitut viikonpäivät, jos rivi on mukana
- kelvoton rivi ohitetaan

Tuonti hyväksyy otsikossa myös `päivä` ja `yksikkö`, sekä yksikön kirjoitusasut `toistot` ja `sekuntia`. Vienti käyttää aina `paiva`, `yksikko`, `kpl` ja `s`.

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
