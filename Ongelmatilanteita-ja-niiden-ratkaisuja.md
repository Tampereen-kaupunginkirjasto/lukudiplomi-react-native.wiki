Kehitykstyössä kohdattavia ongelmia ja niiden ratkaisuja.

## Virheilmoitus: "Cannot run program 'aapt'"

Ilmeisesti ongelma johtuu eräistä puuttuvista 32bit ohjelmakirjastoista. Ongelma näyttäisi korjaantuvan seuraavalla komennolla (Ubuntu):

```bash
sudo apt-get install lib32stdc++6 lib32z1
```

Lähde: https://stackoverflow.com/questions/33427893/can-not-run-android-sdk-build-tools-23-0-2-aapt

## Käynnistysikkuna (engl. launch or splash screen)

Tämän kanssa on ollut ongelmia. Käyetty `react-native-splash-screen` paketti on päivittämättä (siis paketin tekijä ei ole päivittänyt kuukausiin pakettia) ja ongelmia (engl. issues) ja yhdistämispyyntöjä (engl. pull requests) on avoinna ja ratkaisematta.

Miten ratkaista? 

- Ohjelmoida itse (ohjeet tähän on olemassa netissä)
- Expo SDK (pelkistetty työnkulku; engl. bare workflow)

Näillä näkymin valitaan Expo (pelkistetty työnkulku). Näyttäisi siltä, että Expon kirjastoja voi käyttää yksittäin pelkässä React Native -projektissa. Tämä vaikuttaisi tällä hetkellä hyvältä ratkaisulta.

Päivitetään tätä informaatiota, jos jotakin muuta ilmenee.