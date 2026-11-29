# Punnerruslaskin 💪

PWA-sovellus päivittäisten punnerrusten ja lihaskunnon seurantaan. Käyttöliittymä on suomeksi.

## Ominaisuudet

- 📈 Kertyvä viiva viikolle, kuukaudelle ja vuodelle, edellinen jakso haaleana taustalla
- 🎯 Päivätavoite liukusäätimellä: katkoviiva näyttää tahdin (tallennetaan puhelimeen, avain `punnerrus_paivatavoite`)
- 📋 Historia ja merkintöjen muokkaus
- 📱 Toimii offline (PWA)
- 💾 Merkinnät tallennetaan puhelimeen (`localStorage`, avain `punnerrus_data`)
- 📤 Varmuuskopio tiedostoon `punnerrukset.csv` ja tuonti takaisin ilman duplikaatteja
- 🏋️ Lihaskunto-osio: oma liikelista, päivän kuittaus, ajastin aikaliikkeille ja muistutus valittuina viikonpäivinä

Puhelimessa oleva punnerrustieto on edelleen muotoa `{ "VVVV-KK-PP": määrä }`. Vanhat merkinnät säilyvät. Kelvoton avain tai määrä ohitetaan, ja merkkijonona tallennettu luku (esim. `"20"`) muutetaan kokonaisluvuksi. Lihaskunto käyttää eri avaimia (`lihaskunto_exercises`, `lihaskunto_log`, `lihaskunto_days`) eikä muuta punnerrushistoriaa.

## Asennus iPhoneen / iPadiin

1. Avaa sivu Safarissa: `https://vdy8qdbddj-creator.github.io/Punnerrus/`
2. Paina **Jaa**-painiketta (neliö nuolella)
3. Valitse **Lisää Koti-valikkoon**
4. Paina **Lisää** – sovellus ilmestyy kotinäytölle

Kotinäytön kuvake tulee tiedostosta `icons/apple-touch-icon.png`.

Jos sovellus on jo kotinäytöllä, avaa se kerran verkossa päivityksen jälkeen. Palvelintyöntekijän välimuisti on `punnerrus-v4`, joten uusi versio korvaa vanhan.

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

Lihaskunto viedään samaan kansioon eri tiedostona. Paina **Jaa lihaskunto** (tai **Lataa lihaskunto.csv**) ja tallenna nimellä `lihaskunto.csv`. Se ei korvaa eikä muuta `punnerrukset.csv`-tiedostoa.

```text
/Terveys/lihaskunto.csv
```

Sovellus muistuttaa tilastojen yläreunassa, jos merkintöjä on eikä varmuuskopiota ole tehty 7 päivään. **Myöhemmin** piilottaa muistutuksen siksi aikaa, kun sovellus pidetään auki.

### Tuonti

**Varmuus → Tuo tiedosto** tunnistaa tiedoston otsikosta. `punnerrukset.csv` päivittää vain punnerrukset, `lihaskunto.csv` vain lihaskunnon.

Punnerrustiedosto yhdistetään puhelimen merkintöihin näin:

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

Lihaskuntopäivät ovat oletuksena tiistai ja perjantai. Jos kuluva päivä on valittu ja kaikki liikkeet eivät ole vielä tehtyjä, Tilastot-sivun yläreunassa on muistutus. Muistutus on sovelluksen sisällä. Push-ilmoituksia ei lähetetä.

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

## lihaskunto.csv

Tämä on eri tiedosto kuin `punnerrukset.csv`. Sitä ei kirjoiteta punnerrustiedoston sekaan, jotta vanha otsikko `paiva,punnerrukset` ja sen rivit säilyvät ennallaan.

| Asia | Arvo |
| --- | --- |
| Tiedostonimi | `lihaskunto.csv` |
| Dropbox-polku | `/Terveys/lihaskunto.csv` |
| Merkistö | UTF-8, ei BOM-tavua |
| Rivinvaihto | `\n` (tuonti hyväksyy myös `\r\n`) |
| Erotin | pilkku `,` |
| Otsikko | `paiva,liike,sarjat,toistot,yksikko,tehty` |
| Rivimäärä | yksi rivi per liike per päivä |

`#`-rivit eivät ole kuittauksia. Vienti kirjoittaa ne aina, jotta liikelista ja viikonpäivät palautuvat tuonnissa.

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
