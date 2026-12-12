# summanen.org – nettisivut

Oskari Summasen henkilö- ja yrityssivu: Principal (Technology Operations), yrittäjä, kaupunginvaltuutettu ja isä. Sivu on yksi staattinen HTML-sivu, jonka taustalla on three.js:llä tehty 3D-metsä ja vierityksen mukana etenevä kamera.

**Sivu:** https://summanen.org/
**Julkaisu:** GitHub Pages, `main`-haaran juuresta. Verkkotunnus on määritelty `CNAME`-tiedostossa, ja DNS on GoDaddyssa.

## Rakenne

```
index.html            sivun sisältö suomeksi (ensisijainen kieli)
en/index.html         sama sivu englanniksi (polut ../css, ../js, ../img)
404.html              "sivua ei löytynyt" -sivu
evasteet/index.html   evästeet ja tietosuoja (englanniksi en/cookies/index.html)
CNAME                 GitHub Pagesin verkkotunnus (älä poista)
CHANGELOG.md          muutosloki: versiot ja mitä kussakin muuttui
favicon.ico           selainvälilehden kuvake (16/32/48 px)
favicon.svg           sama kuvake vektorina
apple-touch-icon.png  iPhonen ja iPadin kotivalikkokuvake (180 px)
site.webmanifest      Android-kuvakkeet ja sovelluksen nimi
robots.txt            ohjeet hakukoneille
llms.txt              tiivistelmä tekoälyhakukoneille ja kielimalleille (suomeksi ja englanniksi)
sitemap.xml           sivukartta hakukoneille
css/
  fonts.css           @font-face-määrittelyt
  style.css           sivun tyylit (osiot numeroitu, värit muuttujina :root-lohkossa)
js/
  consent.js          evästeilmoitus ja Google Analytics 4
  forest.js           3D-metsä (asetukset tiedoston alussa)
  animations.js       vieritysanimaatiot, edistymispalkki ja 3D-metsän käynnistys
  menu.js             valikko ja nykyisen osion seuranta
  copy.js             sähköpostin ja puhelinnumeron kopiointinapit
  vendor/             kolmannen osapuolen kirjastot (ei muokata; three.min.js kootaan, ks. Kirjastot)
fonts/                fonttitiedostot (woff2)
img/                  logot (WebP), henkilökuvat ja jakokuva (og-kuva.jpg)
  icons/              Android-kuvakkeet (192/512 px)
tools/
  three-entry.js      three.js:n osat, joista js/vendor/three.min.js kootaan
  julkaisu.ps1        julkaisu GitHubiin edistymisnäkymällä (käynnistys: julkaisu.cmd, ks. Julkaisu)
  julkaisu-vahti.ps1  etäjulkaisu: ajastettu tehtävä, joka julkaisee pyynnöstä
  logo.txt            julkaisunäkymän summanen.org-logo (värikoodit)
package.json          kirjastojen versiot (Dependabot) ja koontikomento (npm run build)
package-lock.json     kirjastojen tarkat versiot
SECURITY.md           haavoittuvuuksien ilmoittaminen
.github/dependabot.yml  viikoittainen riippuvuuksien tarkistus
```

## Esikatselu

Avaa `index.html` suoraan selaimessa. Jos haluat toimivat polut myös 404-sivulle, käynnistä kansiossa kevyt palvelin ja avaa http://localhost:8000:

```
python -m http.server
```

## Muokkaaminen

- **Kieliversiot:** suomi on `index.html` ja englanti `en/index.html`. Kun muutat tekstiä, muuta se molempiin. Kielivalinta FI / EN on yläreunassa valikkonapin vieressä. Sivut on linkitetty toisiinsa hakukoneille (`hreflang`), ja skriptien tekstit valitaan sivun `lang`-määrityksen mukaan (`js/menu.js`, `js/copy.js`).
- **Tekstit:** `index.html`. Jokainen rooli on oma `<section>`-osionsa, ja sen alla olevat laatikot ovat `.values`-elementin sisällä.
- **Värit ja fontit:** `css/style.css`, kohta 1. Läpinäkyvät sävyt käyttävät rgb-muuttujia, esim. `rgba(var(--ember-rgb), 0.3)`.
- **3D-metsä:** `js/forest.js`, `SETTINGS`-lohko tiedoston alussa: puiden määrä ja alue (erikseen tietokoneelle ja puhelimelle), kuvakulma (pystynäytöllä laajempi), piirtotaajuus (oletus 30 kertaa sekunnissa), värit, kameran pysähdyspaikat (yksi per osio), oranssi polku (`path`), kota (`kota`) ja nuotio (`fire`, myös kohta, jossa se syttyy).
- **3D-metsän käynnistysviive:** `js/animations.js`, `FOREST_FALLBACK_MS`.
- **Valikon roolitekstit** oikeassa ylänurkassa: `js/menu.js`, `SECTION_LABELS`.
- **Versionumero** valikon alareunassa: `js/menu.js`, `SITE_VERSION` (ks. Versiointi). Numero on linkki GitHubin muutoslokiin, ja sen vieressä oleva GitHub-logo vie repoon.
- Kun sivuun tehdään isompia muutoksia, päivitä `sitemap.xml`:n `lastmod`-päivämäärä.

## Julkaisu

Helpoin tapa on tuplaklikata repon juuressa olevaa `julkaisu.cmd`-tiedostoa. Se on vain tällä koneella (ei versionhallinnassa, ks. `.git/info/exclude`) ja käynnistää `tools/julkaisu.ps1`:n, joka näyttää jokaisen vaiheen omalla rivillään:

1. **Tuonti:** tuo Clauden toimittamat muutokset (`*.bundle` repon juuressa) ja poistaa tiedostot.
2. **Tarkistukset:** `js/menu.js`:n `SITE_VERSION` ja `CHANGELOG.md`:n ylin versio täsmäävät. Muutoslokin ensimmäinen kohta on commit-viestin otsikko ja tagin kuvaus. Jos versio on jo tagattu ja sivun tiedostot ovat muuttuneet sen jälkeen, julkaisu pysähtyy ja pyytää nostamaan versiota. Pelkät README-, työkalu- ja asetusmuutokset menevät ylläpitojulkaisuna ilman uutta numeroa.
3. **GitHub-tila:** hakee GitHubin muutokset (esim. Dependabot) ennen pushia.
4. **Koonti:** `npm ci` ja `npm run build` (three.js-kooste ja GSAP `js/vendor/`-kansioon). Jos koonti muuttaa sivun kirjastoja (esim. Dependabotin päivityksen jälkeen) eikä versiota ole nostettu, julkaisu pysähtyy ja pyytää nostamaan sen.
5. **Testit:** `npm audit`; julkaisu pysähtyy, jos kirjastoissa on tunnettuja haavoittuvuuksia.
6. **Tallennus:** commit ja versiotagi `vX.Y.Z`, jos sitä ei vielä ole.
7. **GitHub:** `git push --follow-tags`.
8. **Sivu:** odottaa enintään 5 minuuttia, että https://summanen.org/ näyttää uuden version.

Valinnat (komentoriviltä, esim. `julkaisu.cmd -Demo`):

- `-Demo` näyttää vaiheet muuttamatta mitään
- `-NoPush` kaikki paitsi GitHub
- `-EiKoontia` ilman koontia ja `npm auditia` (esim. ilman verkkoa)
- `-AsennaVahti` / `-PoistaVahti` etäjulkaisu (alla)

Jos Git tai Node.js puuttuu, julkaisu asentaa sen wingetillä (Windowsin paketinhallinta; asennus voi kysyä ylläpitäjän lupaa) ja jatkaa samassa ajossa.

Lokit ovat kansiossa `%TEMP%\summanen_org_julkaisu`. Virheessä lokin loppu näkyy vaiheiden alla.

**Etäjulkaisu puhelimella:** `julkaisu.cmd -AsennaVahti` asentaa ajastetun tehtävän, joka tarkistaa kolmen minuutin välein, onko repon juuressa tiedosto `julkaise.pyynto` (Claude tekee sen pyynnöstä). Vahti ajaa julkaisun ja kirjoittaa tuloksen tiedostoon `julkaisu-tulos.txt`. Se ei julkaise, jos kansiossa on tallentamattomia muutoksia. Kone on oltava päällä ja käyttäjä kirjautuneena.

Käsin:

```
git add -A
git commit -m "Kuvaus muutoksesta"
git push
```

Sivu päivittyy noin minuutin kuluttua. Jos `git push` hylätään, koska GitHubissa on uudempia muutoksia, aja ensin `git pull --rebase` ja sitten uudelleen `git push`.

## Versiointi

Versionumero on muotoa pää.osa.korjaus (esim. 1.7.0), ja se näkyy valikon alareunassa. Kun julkaiset muutoksen:

1. Nosta numeroa `js/menu.js`:n `SITE_VERSION`-kohdassa: kokonaan uusi sivu → pää, uusi osio tai ominaisuus → osa, pieni korjaus → korjaus.
2. Lisää `CHANGELOG.md`:n alkuun uusi versionumero ja lyhyt kuvaus muutoksista.
3. Tallenna, merkitse versio ja julkaise:

```
git add -A
git commit -m "Kuvaus muutoksesta"
git tag -a v1.7.1 -m "Lyhyt kuvaus"
git push --follow-tags
```

`--follow-tags` vie GitHubiin myös versiomerkinnät (tagit).

Kohdan 3 voi tehdä myös tuplaklikkaamalla `julkaisu.cmd` (ks. Julkaisu): se tekee commitin ja tagin muutoslokin perusteella ja vie ne GitHubiin.

## Analytiikka ja evästeet

Kävijämäärät mitataan Google Analytics 4:llä (`G-MMCSFYS9GC`) ja sivun käyttöä Microsoft Claritylla (`zh4hj173ay`, lämpökartat ja istuntotallenteet). Molemmat latautuvat vasta, kun kävijä hyväksyy evästeet (Google Consent Mode v2 ja Clarityn `consentv2`, oletuksena kielletty). Hylkäys poistaa sivuston omat evästeet (`_ga*`, `_clck`, `_clsk`). Valinta tallennetaan selaimeen, ja sitä voi muuttaa evästesivun kytkimellä (`evasteet/`, `en/cookies/`; valikon Evästeet-kohta ja evästeilmoituksen linkki vievät sinne). Evästesivulla on evästetaulukko, tietosuojateksti ja rekisterinpitäjä; kun lisäät tai poistat seurantapalvelun, päivitä taulukko molemmille kielille. Toteutus on tiedostossa `js/consent.js`.

Muuten sivu ei lataa mitään ulkopuolisilta palvelimilta (paitsi yllä olevat hyväksynnän jälkeen): kirjastot ja fontit ovat repositoriossa.

## Hakukoneet ja jakaminen

`index.html`:n `<head>`-osassa on otsikko, kuvaus, kanoninen osoite, Open Graph- ja Twitter-jakotiedot (jakokuva `img/og-kuva.jpg`, 1200 × 630 px) sekä JSON-LD-rakenteinen tieto (WebSite ja Person).

## Tietoturva

### Mitä suojattavaa on

Sivusto on staattinen: ei palvelinkoodia, tietokantaa, kirjautumista eikä lomakkeita. Yhteydenotto tapahtuu sähköposti- ja puhelinlinkeillä. Evästeitä käytetään vain analytiikkaan (Google Analytics ja Microsoft Clarity), ja nekin vasta kävijän suostumuksella (ks. Analytiikka ja evästeet).

| Riski | Miten hoidettu |
|---|---|
| GitHub-tili ja repo (joku muuttaa sivun sisältöä) | Kaksivaiheinen tunnistautuminen GitHub-tilillä; muutokset näkyvät git-historiassa |
| Haitallinen koodi sivulla (esim. muokattu kirjasto tai lisätty skripti) | Sisältöturvakäytäntö (Content-Security-Policy) jokaisen sivun `<head>`-osassa: skriptejä vain sivuston omista tiedostoista sekä Googlen ja Clarityn osoitteista, ei sivun sisäisiä skriptejä eikä yhteyksiä muihin palvelimiin |
| Kirjastojen haavoittuvuudet (three.js, GSAP) | Dependabot ja `npm audit`, ks. alla |
| Analytiikkapalvelut | Ladataan vasta suostumuksen jälkeen; palveluiden ylläpito on Googlen ja Microsoftin vastuulla |

Sisältöturvakäytäntö: jos lisäät sivulle uuden ulkoisen palvelun (skripti, kuva, fontti tai yhteys), lisää sen osoite `Content-Security-Policy`-riville kaikissa sivuissa (`index.html`, `en/index.html`, `evasteet/index.html`, `en/cookies/index.html`; 404-sivulla on oma, tiukempi rivi). Muuten selain estää sen ja kertoo siitä konsolissa.

### Mitä GitHub hoitaa

GitHub Pages ylläpitää palvelimet ja niiden päivitykset, HTTPS-yhteyden ja varmenteen sekä palvelunestosuojauksen. GitHub-tilin kaksivaiheinen tunnistautuminen on ylläpitäjän vastuulla.

### Riippuvuuksien seuranta

Sivu ei tarvitse npm:ää toimiakseen: kirjastot ovat valmiina `js/vendor/`-kansiossa. `package.json` kertoo niiden versiot, ja **Dependabot** (`.github/dependabot.yml`) tarkistaa ne viikoittain ja tekee päivityksistä pull requestin. Haavoittuvuushälytykset kytketään päälle repon asetuksista (Settings → Advanced Security → Dependabot alerts); ne eivät käytä GitHub Actionsia.

- **three.js** (`js/vendor/three.min.js`) on oma kooste: siinä ovat vain ne osat, joita `js/forest.js` käyttää (luettelo `tools/three-entry.js`-tiedostossa), ja se asettaa globaalin `THREE`-olion. Päivitys: vaihda versio `package.json`:iin (tai yhdistä Dependabotin pull request), nosta sivun versio ja aja `julkaisu.cmd`, joka kokoaa kirjastot (`npm ci` ja `npm run build`). Jos `forest.js` alkaa käyttää uutta three.js:n osaa, lisää se `tools/three-entry.js`-tiedostoon.
- **GSAP** (`gsap.min.js`, `ScrollTrigger.min.js`) kopioidaan sellaisenaan npm-paketin `dist`-kansiosta (`npm run build:gsap`, mukana `npm run build`-komennossa).
- **esbuild** on vain koontityökalu (`devDependencies`), eikä se päädy sivulle.
- Uusin three.js vaatii WebGL 2:n. Hyvin vanhoissa selaimissa (esim. iOS 14 tai vanhempi) 3D-metsä jätetään pois, ja muu sivu toimii normaalisti.
- **Käsin:** `npm audit`. Jokainen löydetty haavoittuvuus (CVE) verrataan CISAn KEV-luetteloon (tunnetusti hyödynnetyt haavoittuvuudet): KEV-luettelossa oleva korjataan heti, muut seuraavan päivityksen yhteydessä.

Haavoittuvuuksien ilmoittaminen: [SECURITY.md](SECURITY.md).

## Suorituskyky

Sivun skriptit ladataan vasta HTML:n jälkeen (`defer`). Raskas 3D-metsä käynnistyy vasta, kun sivu on latautunut ja kävijä vierittää tai liikuttaa hiirtä, tai viimeistään kuuden sekunnin kuluttua. Metsä piirretään 30 kertaa sekunnissa, piirtäminen pysähtyy kun välilehti on piilossa, ja puhelimessa puita on vähemmän ja piirtotarkkuus matalampi.

## Kolmannen osapuolen tiedostot ja oikeudet

| Tiedosto | Versio | Lisenssi tai oikeus |
|---|---|---|
| `js/vendor/three.min.js` | three.js r187 (oma kooste, vain käytetyt osat) | MIT |
| `js/vendor/gsap.min.js`, `ScrollTrigger.min.js` | GSAP 3.15.1 | GSAP Standard License (maksuton) |
| `fonts/archivo-*.woff2` (4 tiedostoa) | Archivo | SIL Open Font License 1.1 |
| `fonts/jetbrains-mono-*.woff2` (2 tiedostoa) | JetBrains Mono | SIL Open Font License 1.1 |
| `img/sitowise-logo.webp` | – | Sitowise Oy:n tavaramerkki |
| `img/paimio-logo.webp` | – | Paimion kaupungin tunnus |
| Some-logot yhteystiedoissa (`index.html`, `en/index.html`) | Bootstrap Icons 1.11.3; Google Maps: Simple Icons 13; drone: Phosphor Icons 2 | MIT (Bootstrap Icons, Phosphor Icons), CC0 (Simple Icons); logot ovat palveluiden tavaramerkkejä, käytetty linkkeinä omiin profiileihin |
| GitHub-logo valikossa (`index.html`, `en/index.html`) | Octicons 19 (mark-github) | MIT; GitHubin tavaramerkki, käytetty linkkinä omaan repoon |
| `img/oskari-summanen.jpg`, `img/virpi-lindvall.jpg` | – | Kuvaajan tekijänoikeus, käyttö luvalla |

Sivun omat tekstit, kuvat ja koodi: © Oskari Summanen. Kaikki oikeudet pidätetään.
