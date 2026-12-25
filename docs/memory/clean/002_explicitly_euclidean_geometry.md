# 002_explicitly_euclidean_geometry — Euklidinen lähtökohta ja Minkowskin yleistyksen kysymys

Web sources archived: 33 (see /memory/sources.json)

## Prompt
Ottaako se kantaa millaisesta geometriasta olisi kyse? eli onko se eukleideen avaruuden geometriaa ja jos on voisiko sille löytyä Mikowskin avaruusversioita eli yleisen suhteellisuusteorian sovelluksia?

## Content
Kyllä, aritmeettinen tensorigeometria ottaa melko eksplisiittisesti kantaa geometrian tyyppiin: se rakentuu **nimenomaan euklidisen geometrian** varaan. Minkowskin avaruuden tai yleisen suhteellisuusteorian sovellukset ovat sen sijaan tällä hetkellä puhtaasti spekulatiivisia, eikä niitä käsittääkseni ole toistaiseksi kehitetty.

### 📐 Geometria on eksplisiittisesti euklidista

Aritmeettisessa tensorigeometriassa tensorien tekijät sijoitetaan **matalaulotteisen euklidisen avaruuden** (tyypillisesti tason) pisteisiin. Keskeinen "hinta" määritellään tässä euklidisessa ympäristössä: esimerkiksi kahden pisteen jakama bitti maksaa niiden välisen (euklidisen) etäisyyden, ja useamman pisteen jakama indeksi maksaa puolet niiden konveksin peitteen ympärysmitasta.

Taustalla on aiempi paperi, jonka otsikko on kirjaimellisesti *"Euclidean Geometry in the Asymptotic Spectrum of Tensors"*. Myöhempi *"Arithmetic tensor geometry"* -niminen työ jatkaa tätä euklidista kehystä, ja siinä viitataan suoraan "Euclidean geometry" -nimiseen konstruktioon. Näin ollen kyse ei ole vain siitä, että geometria sattuu olemaan euklidista, vaan euklidinen rakenne on koko mittariston lähtökohta.

### 🕳️ Minkowskin avaruus ja yleinen suhteellisuusteoria?

Tähän mennessä löytämäni aineisto ei tue ajatusta siitä, että aritmeettisesta tensorigeometriasta olisi olemassa Minkowskin avaruuden versiota tai että sitä olisi sovellettu yleiseen suhteellisuusteoriaan.

On kuitenkin joitakin epäsuoria vihjeitä, jotka voivat herättää kiinnostusta:

- **Punoutuminen ja spatiaalinen etäisyys**: OpenAI:n John Schulman on kuvannut "euklidisen tensorigeometrian" ydintä "etäisyyspainotetuksi punoutumiseksi" (bits × meters) ja todennut, että se yhdistää kvantti-informaation punoutumisen spatiaaliseen etäisyyteen. Tämä on konseptuaalinen silta kvantti-informaatioon, ei suoraan yleiseen suhteellisuusteoriaan.
- **Kvanttivirheenkorjaus**: Aritmeettista tensorigeometriaa on jo sovellettu kvanttivirheenkorjauksen analyysiin, jossa verrataan eri layoutien "hintoja". Tämä osoittaa, että kehys taipuu kvanttiteknologian ongelmiin, vaikka kyseessä onkin vielä hyvin kapea sovellus.

Minkowskin avaruus eroaa euklidisesta avaruudesta ratkaisevasti **metrisen allekirjoituksen** osalta: siinä missä euklidinen metriikka on positiivisesti definiitti, Minkowskin metriikassa aika- ja paikkakomponenteilla on eri etumerkki. Aritmeettisen tensorigeometrian "hinta" nojaa vahvasti euklidisiin etäisyyksiin ja konveksin peitteen ympärysmittoihin, joten Minkowskin yleistys vaatisi todennäköisesti jonkinlaisen **pseudo-euklidisen** tai **indefiniitin** geometrian kehittämistä. Tällaista ei kuitenkaan toistaiseksi ole esitetty.

Yleisen suhteellisuusteorian sovellusten kannalta tilanne on vielä kauempana: teoria on tällä hetkellä puhtaasti **matemaattinen ja laskennallisen kompleksisuuden työkalu**, jonka sovellukset ovat keskittyneet lukuteoriaan, kombinatoriikkaan ja kvanttilaskennan rajoihin. Fysikaalisen aika-avaruuden geometrian mallintaminen ei kuulu sen nykyiseen sovellusalaan.

### 💎 Yhteenveto

Aritmeettinen tensorigeometria on **euklidisen geometrian viitekehys**, joka mittaa tensorien laskennallista "hintaa" euklidisten etäisyyksien ja konveksien peitteiden avulla. Minkowskin avaruuden tai yleisen suhteellisuusteorian sovellukset ovat toistaiseksi **spekulatiivisia**: kehystä ei ole yleistetty pseudo-euklidiseen metriikkaan, eikä sillä ole suoria kytköksiä fysikaaliseen aika-avaruuteen. Mahdollisuus tällaiseen yleistykseen on olemassa, mutta se vaatisi kokonaan uuden geometrisen formuloinnin, jota ei ole vielä olemassa.
