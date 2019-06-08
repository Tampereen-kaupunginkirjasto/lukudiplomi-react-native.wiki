Kehitykstyössä kohdattavia ongelmia ja niiden ratkaisuja.

## Virheilmoitus: "Cannot run program 'aapt'"

Ilmeisesti ongelma johtuu eräistä puuttuvista 32bit ohjelmakirjastoista. Ongelma näyttäisi korjaantuvan seuraavalla komennolla (Ubuntu):

```bash
sudo apt-get install lib32stdc++6 lib32z1
```

Lähde: https://stackoverflow.com/questions/33427893/can-not-run-android-sdk-build-tools-23-0-2-aapt