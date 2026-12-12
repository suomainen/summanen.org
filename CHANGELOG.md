# Muutosloki

Sivuston versiot. Numero on muotoa **pää.osa.korjaus**:

- **pää** (1.x.x) nousee, kun sivu uudistetaan kokonaan
- **osa** (x.1.x) nousee, kun tulee uusi osio tai ominaisuus
- **korjaus** (x.x.1) nousee pienistä korjauksista ja hienosäädöistä

Nykyinen versio näkyy sivun valikon alareunassa. Jokaisella versiolla on samanniminen git-tagi (esim. `v1.7.0`).

## 1.12.7

- Vanhat selaimet (esim. Safari ennen 13.1:tä, Chrome ennen 79:ää): otsikoille ja teksteille varakoot, joten isot otsikot eivät enää jää pieniksi. Nykyselaimissa ulkoasu ei muutu.

## 1.12.6

- Ulkoisten linkkien nuoli (↗) näkyy tekstinä myös Samsungin puhelimissa, ei sinisenä emojina.

## 1.12.5

- Logossa piste on nyt oranssi kuten "org" (sama kuin käyntikortissa): yläpalkin, yhteystietojen ja yrittäjäosion logo sekä jakokuvat.

## 1.12.4

- Leveillä näytöillä osioiden sisältö ei enää kapene: laatikoiden otsikot ja tekstit eivät mene päällekkäin, eikä yhteystietokortti peitä otsikkoa. Neljä laatikkoa rinnakkain vasta yli 1080 px leveydellä.

## 1.12.3

- GSAP päivitetty versioon 3.15.1 (Dependabot). Julkaisu kokoaa kirjastot ja ajaa npm auditin aina.

## 1.12.2

- Uusi titteli Sitowisessa: Principal, Technology Operations (sivu, valikko, kuvaukset, hakukonetiedot ja llms.txt).

## 1.12.1
- Tietoturva: sisältöturvakäytäntö (Content-Security-Policy) kaikille sivuille
- Dependabot (`.github/dependabot.yml`), `SECURITY.md` ja README:n Tietoturva-osio
- Tarkistus: `npm audit` 0 haavoittuvuutta (three 0.187.0, gsap 3.12.5, esbuild 0.25.12); KEV-luettelossa (versio 2026.11.25) ei mitään näistä

## 1.12.0
- three.js päivitetty r128 → r187 (oma kooste vain käytetyistä osista, ulkoasu ennallaan)
- `package.json` kirjastojen versioille, jotta GitHubin Dependabot-hälytykset toimivat
- 3D-metsä jätetään pois selaimissa, joissa ei ole WebGL 2:ta

## 1.11.2
- Evästesivun pääotsikko kahdelle riville myös leveällä näytöllä

## 1.11.1
- Evästeilmoitus näkyy myös evästesivulla, kunnes kävijä valitsee: linkki ilmoituksesta evästesivulle ei enää ohita valintaa

## 1.11.0
- Oma evästesivu (evasteet/, en/cookies/): analytiikkakytkin, evästetaulukko, tietosuoja ja rekisterinpitäjä
- Valikon Evästeet-kohta ja evästeilmoituksen linkki vievät evästesivulle

## 1.10.0
- Microsoft Clarity (lämpökartat ja istuntotallenteet), latautuu vasta evästeiden hyväksynnän jälkeen
- Evästeilmoituksen teksti mainitsee Clarityn

## 1.9.2
- 3D-metsä näkyy paremmin puhelimissa: laajempi kuvakulma pystynäytöllä, tiheämpi metsä polun lähellä ja kevyempi tekstien taustahäivytys

## 1.9.1
- Korjaus: 3D-tausta jäi paikalleen, kun selaimen ikkunan kokoa muutettiin (pehmeä vieritys nyt JavaScriptillä)

## 1.9.0
- 3D-metsään himmeä oranssi polku kameran reitille
- Polun päähän kota, jonka edessä nuotio syttyy, kun sivu vieritetään loppuun
- Yhteys-osion taustahäivytys ohenee alareunassa, jotta kota näkyy

## 1.8.6
- Fontit kiinteiksi tiedostoiksi, jotta ne näkyvät oikein myös vanhemmissa iPhoneissa (ulkoasu ennallaan)
- Varafontiksi Menlo tasalevyiselle tekstille

## 1.8.5
- VLiNdATA-laatikon teksti: kumppani, jolla on yli 20 vuoden kokemus paikkatietoalalta

## 1.8.4
- Uusi kuva yhteystietoihin

## 1.8.3
- Some-logoille enemmän tilaa ympärille

## 1.8.2
- Local Guide -kuvalinkin logoksi drone

## 1.8.1
- Some-riville toinen Google Maps Local Guide -linkki (kuvat), logot kahdelle riville

## 1.8.0
- Yhteystietojen LinkedIn-rivin tilalle some-rivi: LinkedIn, GitHub, Instagram, Threads, Facebook, YouTube ja Google Maps Local Guide logoina

## 1.7.1
- Versionumero linkiksi muutoslokiin ja GitHub-logo linkiksi sivuston lähdekoodiin

## 1.7.0
- Versionumero valikon alareunaan
- Muutosloki (tämä tiedosto) ja git-tagit myös aiemmille versioille

## 1.6.2
- Laatutarkistuksen korjaukset: kielivalinnan ruudunlukijanimet, 3D-tausta piiloon ruudunlukijalta, 404-sivun sisältö main-elementtiin
- Alempien kuvien lataus vasta tarvittaessa
- llms.txt myös englanniksi
- X:n jakokuvalle oma kuvaus, Paimion logon alt-teksti "Paimion kaupunki"

## 1.6.1
- 404-sivu molemmilla kielillä joka kohdassa
- Mobiilinäkymä väljemmäksi

## 1.6.0
- Englanninkielinen versio (`/en/`) ja kielivalinta FI / EN

## 1.5.0
- Koodin siistiminen: CSS numeroituihin osiin, JavaScript omiin tiedostoihinsa

## 1.4.1
- Selain ei tummenna sivua itse (`color-scheme: dark`)
- Sivun voi asentaa puhelimeen sovelluksena

## 1.4.0
- Nopeus: 3D-metsä käynnistyy vasta sivun latauduttua, logot WebP-muotoon
- llms.txt tekoälyhakukoneille

## 1.3.1
- Yläotsikkoon SDLC
- README selkeämmäksi
- three.js-varoituksen korjaus

## 1.3.0
- Oma verkkotunnus summanen.org
- Favicon, hakukoneoptimointi, jakokuva ja 404-sivu

## 1.2.0
- Google Analytics 4 ja evästeilmoitus: seuranta latautuu vasta suostumuksen jälkeen
- Evästeet-kohta valikkoon

## 1.1.0
- Sivun rakenne kansioihin: css, js, fonts ja img

## 1.0.1
- Paimio-teksti oikeaan alakulmaan
- Sitowisen ja Paimion logot linkeiksi, näkyvät linkit sitowise.com ja paimio.fi

## 1.0.0
- Ensimmäinen versio: neljä roolia, 3D-metsä, valikko ja yhteystiedot
