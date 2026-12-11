# Changelog

## 1.3.0

- Nach dem ersten Lauf holt der Konnektor nur noch, was sich in tourdata.meta geändert hat. Ein Lauf dauert damit Sekunden statt Minuten.
- Einmal am Tag holt er wieder den ganzen Bestand und legt in den Papierkorb, was die Quelle nicht mehr liefert.
- Braucht one.data ab 3.0.14.

## 1.2.0

- Veranstaltungen: Wiederkehrende Termine (täglich, wöchentlich, monatlich, jährlich) kommen als Serie an, nicht mehr nur mit dem ersten Termin.
- Öffnungszeiten: Einzelne Tage, tägliche und jährliche Zeiten werden übernommen. Auch Zeiten „jeden n-ten Wochentag im Monat“ und Abstände über eine Woche kommen an.
- Braucht one.data ab 3.0.14.

## 1.1.0

- Touren: Länge in Kilometern und Verlauf der Strecke als Linie.
- Bilder: Titelbild und bis zu fünf Bilder der Galerie.
- Öffnungszeiten: Saisonzeiträume werden übernommen; Zeiträume über ein Jahr gelten als ganzjährig.
- Braucht one.data ab 3.0.14.

## 1.0.0

- Erste Fassung: Unterkünfte, Veranstaltungen, Gastronomie, Touren und POI aus tourdata.meta (Format ET2014A), mit
  Blättern, Mapping, Terminen, Öffnungszeiten, Titelbild und Standard-Zuordnungen für die Kategorien des Grundbestands.
