# Zürich Open Data

## Anbieter

**destination.one GmbH** – Hersteller von one.data. Diese Extension gehört zum offiziellen Katalog
[onedata-ext](https://github.com/audioholic-78/onedata-ext) und wird mit one.data gepflegt.

- Web: [www.destination.one](https://www.destination.one)
- Kontakt: [info@destination.one](mailto:info@destination.one)

Die Daten stammen von Zürich Tourismus und stehen als offene Daten unter den dort genannten Lizenzen
(überwiegend CC BY-SA) bereit.

## Kurzbeschreibung

Unterkünfte, Gastronomie, Sehenswürdigkeiten und Freizeitangebote aus den offenen Daten von Zürich Tourismus übernehmen.

## Beschreibung

Der Konnektor liest die offene Schnittstelle von Zürich Tourismus ohne Zugangsdaten und legt die Einträge als Datensätze an:

| Bereich der Quelle | Datentyp in one.data |
|---|---|
| Übernachten | Unterkunft |
| Gastronomie (Restaurants, Bars, Nachtleben) | Gastronomie |
| Touren und Ausflüge | Tour |
| Orte (Kultur, Natur, Sport, Shopping, Wellness) | POI |
| Veranstaltungsorte | POI |

Steht ein Eintrag in mehreren Bereichen, zählt der erste aus dieser Reihenfolge.

**Was übernommen wird:** Name und Texte in Deutsch, Englisch, Französisch und Italienisch, Adresse, Kontakt, Koordinaten,
Öffnungszeiten, Preisangaben, Titelbild und Galerie mit Bildunterschrift, Urheber und Lizenz sowie die Kategorien.

**Kategorien zuordnen:** Die Quelle führt englische Kategorienamen. Für den Grundbestand von one.data sind die wichtigsten
zugeordnet, alle weiteren ordnest du im Konnektor unter *Zuordnungen* zu (oder blendest sie aus). Für Gastronomie ist die
Betriebsart eine Pflichtangabe: Bars, Clubs und Weingüter haben im Grundbestand keine passende Betriebsart – ordne
„Bars & Lounges“, „Clubs & Discos“ und „Winery“ zu, sonst lehnt der Lauf diese Einträge ab (mit den Vorgaben betrifft das etwa
jeden sechsten Gastronomie-Eintrag). Ebenso braucht jeder POI mindestens eine zugeordnete Kategorie; mit den Vorgaben
fehlt sie nur bei einzelnen Einträgen. Die Liste *Zuordnungen* zeigt alle Kategorienamen der Quelle, auch solche, die für
eine Liste nicht passen (zum Beispiel Küchen unter den Betriebsarten) – blende sie dort aus.

**Bilder:** Die Quelle liefert rund fünf Bilder je Eintrag, im ganzen Bestand mehrere tausend. Der erste Lauf lädt sie nach
und nach; grenze den Bestand vorher mit einem Filter ein, wenn du nur einen Teil brauchst.

**Abgleich:** Die Felder aus dem Mapping gehören dem Konnektor und sind in der Redaktion schreibgeschützt, alle übrigen Felder
pflegst du selbst. Neue Datensätze warten auf Freigabe. Was die Quelle nicht mehr liefert, kommt in den Papierkorb
(Löschbremse bei mehr als 30 %).

**Nicht übernommen:** Hinweise zu besonderen Öffnungszeiten (Freitext), Zusatzinformationen als Merkmale, Angaben zur
Zürich Card und Termine (die Quelle liefert keine). Die Lizenz gilt je Bild; Bilder mit einer Lizenz außerhalb von
Creative Commons kommen ohne Lizenzangabe an und müssen vor einer Veröffentlichung geprüft werden.

**Hinweis:** Prüfe vor dem ersten Lauf im Reiter *Testlauf*, was der Konnektor anlegen würde.

### Konfiguration

```json
{
  "id_path": "identifier",
  "urls": [
    { "url": "https://www.zuerich.com/en/api/v2/data?id=71", "add": { "_typ": "accommodation" } },
    { "url": "https://www.zuerich.com/en/api/v2/data?id=74", "add": { "_typ": "gastronomy" } },
    { "url": "https://www.zuerich.com/en/api/v2/data?id=359", "add": { "_typ": "tour" } },
    { "url": "https://www.zuerich.com/en/api/v2/data?id=73", "add": { "_typ": "poi" } },
    { "url": "https://www.zuerich.com/en/api/v2/data?id=75", "add": { "_typ": "poi" } }
  ],
  "sync": { "update_mode": "fields", "lock_fields": true, "delete_missing": true, "create_status": "pending" }
}
```

Die Zahl hinter `id=` ist ein Bereich der Quelle; eine Liste aller Bereiche liefert die Schnittstelle ohne `id`. Einen Bereich
lässt du weg, indem du seine Zeile entfernst. Das Mapping liegt bei (`mapping.json`) und lässt sich im Konnektor unter
*Mapping* anpassen – one.data legt dafür eine eigene Fassung für deinen Mandanten an.
