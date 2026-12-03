# JARVIS / ULTRON — mistä on kyse ja missä mennään

> Tämä tiedosto on tarkoitettu **liitettäväksi keskusteluun** silloin kun
> vastapuoli (uusi Claude-sessio, toinen työkalu tai ihminen) ei tiedä
> projektista mitään. Lyhyt ja ajantasainen. Tekninen yksityiskohta ja
> "miksi näin" -perustelut ovat CLAUDE.md:ssä, joka on noin kymmenen kertaa
> pidempi eikä sovi tähän tarkoitukseen.
>
> **Päivitä tämä kun jotain isoa valmistuu tai suunta muuttuu.**
> Viimeksi päivitetty 3.12.2026, versio 8.0.

---

## Mistä on kyse

Henkilökohtainen tekoälyassistentti, jonka Lassi on rakentanut itselleen.
Ei tuote eikä asiakastyö — yksi käyttäjä, omat tarpeet.

Kantava ajatus: **Lassi ei halua olla kirjastonhoitaja.** Kone hoitaa
järjestelyn, muistamisen ja kirjanpidon; ihminen vain elää ja puhuu.
Siksi melkein kaikki syntyy itsestään: päiväkirjasivut, muistiinpanot
keskusteluista, treenien linkitys kelloon, ruokien makroarviot.

Toinen kova vaatimus: **yksi yhtenäinen käyttöliittymä.** Ei viittä
sovellusta vaan yksi, joka on chat, tietopankki, oppimisalusta ja
personal trainer samassa.

Kaksi persoonaa, vaihdettavissa napista: **U.L.T.R.O.N.** (oletus, kylmä
ja ylimielinen, dark triad -käyttäytymissäännöillä) ja **J.A.R.V.I.S.**
(kohtelias hovimestari).

---

## Miten se on rakennettu

```
Selain (GitHub Pages)  →  Cloudflare Worker  →  Claude API
       jarvis.html            worker.js            + KV-muisti
                                   ↑
                        Telegram-botti, Garmin, uutiset, TTS
```

- **`jarvis.html`** — koko käyttöliittymä yhdessä tiedostossa (HTML + CSS +
  JS). Julkaistaan GitHub Pagesiin, asennetaan puhelimeen ja tablettiin
  PWA:na. Tämä on repossa.
- **`worker.js`** — Cloudflare Worker: välittää Claude-kutsut (API-avain
  pysyy palvelimella), säilöö muistin KV:hen, ajaa ajastukset, hoitaa
  Telegram-botin, uutiset, puheen ja Garmin-datan.
  **Tämä EI ole repossa eikä saa koskaan päätyä sinne.**
- Muisti elää **Cloudflare KV:ssä**, ei laitteessa → kaikki laitteet
  näkevät saman. PIN kysytään laitteella ja elää vain localStoragessa.
- **Malli tehtävän mukaan**: Claude Sonnet 5 kaikkeen missä laatu
  ratkaisee (persoona, luennot, treeniohjelmat, ruoka-arviot), Haiku 4.5
  mekaanisiin JSON-kutsuihin. Automaattinen fallback Sonnet 4.6:een.

---

## Mitä siinä on nyt (v8.0)

**Chat** — persoona, markdown, historia säilyy yli latausten, nollautuu
vuorokauden vaihtuessa. Pitkä keskustelu tiivistyy automaattisesti.

**Tietopankki** — pitkä muisti. Sivut syntyvät pääosin itsestään: joka yö
klo 23 palvelin kokoaa päivästä päiväkirjasivun ja louhii keskusteluista
sen mikä kannattaa muistaa. Raakaa tekstiä, tiedostoja ja kuvia voi myös
kaataa sisään jäsennettäväksi.

**Treeni & ravinto (PT)** — projektin isoin osa.
- Treeniohjelma kootaan keskustellen, ei yhdellä napilla. Ohjelma myös
  oppii tehdyistä treeneistä.
- Vapaa treeni: aloita tyhjästä salilla ja lisää liikkeet sitä mukaa.
- Painoehdotukset edellisestä kerrasta, lepokello, jumituksen tunnistus.
- Ruoan kirjaus arkikielellä tai kuvasta → Claude arvioi makrot.
  Tavoitteet Mifflin–St Jeorilla, ruokavalio ateriaehdotuksineen.
- Garmin-kello tuo lenkit, unen ja palautumisen. Kellon salitreeni
  linkittyy kirjattuun treeniin itsestään.

**Telegram-botti** — sama assistentti puhelimessa, sama muisti. Ääniviestit
litteroidaan, lautasen kuva kirjaa aterian, vapaasta puheesta poimitaan
ruoat ja painot. Lähettää aamubriiffin, muistutukset ja iltakyselyn —
mutta vain kun niillä on asiaa.

**Oppi & luennot** — SM-2-kertauskortit, Claude kirjoittaa luennon joka
luetaan ääneen ja ladataan offline-kuunteluun.

**Muut** — uutiset (haetaan ja suodatetaan kiinnostusten mukaan), salkun
seuranta, HUD-etusivu säineen ja sähkönhintoineen.

---

## Missä mennään

Sovellus on **käytössä päivittäin** ja toimii. Viimeisin työ (v8.0):

1. Botin ruoka-arviot korjattiin — ne olivat pahasti pielessä, koska
   kaikki Telegram-kirjaukset kulkivat Haiku-polun läpi ilman viitearvoja.
   Nyt sama Sonnet-polku kaikelle, ja Lassin omat aiemmat kirjaukset
   menevät promptiin, joten sama rahka saa saman luvun kuin viime viikolla.
2. Vapaa treeni ja ohjelman oppiminen tehdyistä treeneistä.
3. Kellon salitreenit ja treeniloki yhdistettiin.
4. Chat osaa nyt itse kertoa mikä sovellus on ja missä mennään.

**Kesken juuri nyt:** workerin viimeisin muutos odottaa deployta, koska
wrangler-kirjautuminen on vanhentunut (`npx wrangler login`). Sovellus
toimii normaalisti siihen asti.

**Seuraavaksi suunnitteilla:** MUISTI-ARKKITEHTUURI.md:n siirtymäpolku eli
privaatti tietorepo → Python-työkalut → `retrieve()`-endpoint workeriin →
automaattinen muistilouhinta luottamus- ja tärkeysarvoineen. Lisäksi
yksityisyystasot tietopankkiin (`secret`-merkityt sivut eivät kulje
promptiin) on aloitettu mutta kesken.

---

## Säännöt jotka pitää tietää ennen kuin koskee koodiin

- **Puhu Lassille suomea.** Hän ei ole ammattikehittäjä — selitä selkokielellä.
- **`worker.js` ei koskaan GitHubiin.** `.gitignore` hoitaa, mutta älä kierrä sitä.
  Secretit elävät vain Cloudflaressa.
- **Workerin deploy: `npx wrangler deploy`**, ei kopioimalla koodia
  Cloudflaren selainruutuun. Unohtunut deploy on tämän projektin
  toistuvin vika. Tarkista aina osoitteesta `/api/version`.
- **Versiot**: nosta `jarvis.html`:n `VERSION`ia kun toiminnallisuus
  muuttuu, ja `worker.js`:n `WORKER_VERSION`ia kun workeri muuttuu —
  pidä `WORKER_MIN` samana.
- **Syntaksitarkistus**: aja `node --check` irrotetulle skriptilohkolle
  ennen pushia. `worker.js`:lle se ei riitä — tarkista `import()`illa.
- **Sovellus voi olla workeria vanhempi** (selaimen välimuisti), joten
  uusi endpoint tarvitsee aina fallbackin.
- **Julkaistut tiedostot** (`jarvis.html`, `manifest.json`, `sw.js`,
  ikonit) committoidaan ja pushataan muokkauksen jälkeen — GitHub Pages
  päivittyy pushista.
- Repo on julkinen: ei koordinaatteja, tunnuksia eikä henkilötietoja koodiin.
