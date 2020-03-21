Erklärung der unterschiedlichen Ansichten inklusive rudimentärer Spiellogik:

## Basis geschützt (Grün / Default)
Der Spieler befindet sich im geofence (Zuhause) und erhält eine Belohnung nach Zeitraum X

CSS Klasse zum triggern: keine (default)

![basisgruen](https://user-images.githubusercontent.com/62447454/77231643-a7a68600-6b9c-11ea-964e-aa9dcbf8ed80.jpg)

## Basis verlassen - "Übergangsphase" (Orange)
  Der Spieler hat den geofence verlassen. Seine Basis befindet sich nun in der Übergangsphase. 
  Sollte der Spieler innerhalb von 30 Minuten zurückkehren, setzt sich der Status wieder auf "Grün / Default (0%)". 
  (Jeglicher Fortschritt der progressbar wird mit dem Verlassen der Basis resetted)

CSS Klasse zum triggern: **.baseOrangeStatusActive** (ion-content oder body)

![basisorange](https://user-images.githubusercontent.com/62447454/77231645-a9704980-6b9c-11ea-96c2-c73a44512f38.jpg)

## Basis ungeschützt (Rot)
Der Spieler verliert im 10 Minuten Takt Punkte und seine Basis ist "verwundbar".

CSS Klasse zum triggern: **.baseRedStatusActive** (ion-content oder body)

![basisrot](https://user-images.githubusercontent.com/62447454/77231646-aa08e000-6b9c-11ea-8542-82d865f4db25.jpg)
