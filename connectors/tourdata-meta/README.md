# tourdata.meta

## Anbieter

**destination.one GmbH** – Hersteller von one.data. Diese Extension gehört zum offiziellen Katalog
[onedata-ext](https://github.com/destination-one/onedata-ext) und wird mit one.data gepflegt.

- Web: [www.destination.one](https://www.destination.one)
- Kontakt: [info@destination.one](mailto:info@destination.one)

Die Daten stammen aus tourdata.meta. Den Zugang (Experience und Lizenzschlüssel) bekommst du vom Betreiber der Quelle;
dort erfährst du auch, unter welchen Bedingungen du Daten und Bilder verwenden darfst.

## Kurzbeschreibung

Unterkünfte, Veranstaltungen, Gastronomie, Touren und Ausflugsziele aus tourdata.meta übernehmen.

## Beschreibung

Der Konnektor liest die Suche von tourdata.meta (Format ET2014A) seitenweise und legt die Einträge als Datensätze an:

| Art in der Quelle | Datentyp in one.data |
|---|---|
| Hotel | Unterkunft |
| Event | Veranstaltung |
| Gastro | Gastronomie |
| Tour | Tour |
| POI | POI |

Orte (City), Gebiete (Area), Angebote (Package) und Artikel übernimmt diese Fassung noch nicht.

**Einrichten:**

1. Extension im Mandanten aktivieren und in den Einstellungen die **Experience** eintragen – die Kennung deines
   Datenbestands bei tourdata.meta.
2. Unter *Administration → Konnektoren* einen Konnektor aus der Vorlage anlegen.
3. Im Konnektor im Abschnitt *Zugangsdaten* den Lizenzschlüssel eintragen.
4. Im Reiter *Testlauf* prüfen, was der Konnektor anlegen würde, dann den ersten Lauf starten.

**Was übernommen wird:** Name, Kurz- und Langtext (Sommer und Winter), Preisangaben, Adresse, Kontakt, Koordinaten,
Titelbild und bis zu fünf Bilder der Galerie mit Bildtitel, Urheber und Lizenz sowie die Kategorien. Dazu je Art:

- Veranstaltung: Termine und Veranstaltungsort. Veranstaltungen ohne kommenden Termin überspringt der Konnektor.
- Gastronomie und POI: Öffnungszeiten je Wochentag mit Saisonzeitraum (Zeiträume über ein Jahr gelten als ganzjährig),
  bei Gastronomie zusätzlich Betriebsart und Küche.
- Tour: Länge, Dauer, Höhenmeter im Auf- und Abstieg, der Verlauf als Linie und der Link zur GPX-Datei, wenn die
  Quelle einen nennt.

**Kategorien zuordnen:** Für den Grundbestand von one.data sind die häufigsten Kategorien der Quelle zugeordnet, alle
weiteren ordnest du im Konnektor unter *Zuordnungen* zu (oder blendest sie aus). Für POI, Veranstaltung und Tour ist
mindestens eine Kategorie Pflicht, für Gastronomie die Betriebsart: Einträge ohne Zuordnung lehnt der Lauf ab und nennt
sie im Korrektur-Feed. Ordne deshalb vor dem ersten Lauf zu, was der Testlauf als offen meldet.

**Abgleich:** Die Felder aus dem Mapping gehören dem Konnektor und sind in der Redaktion schreibgeschützt, alle übrigen
Felder pflegst du selbst. Neue Datensätze warten auf Freigabe. Was die Quelle nicht mehr liefert, kommt in den Papierkorb
(Löschbremse bei mehr als 30 %).

**Vollimport und Änderungen:** Der erste Lauf holt den ganzen Bestand. Danach holt jeder Lauf nur, was sich in
tourdata.meta seit dem letzten Lauf geändert hat. Einmal am Tag läuft wieder ein Vollimport; erst er entfernt, was die
Quelle gelöscht hat. Die Frist stellst du am Konnektor unter *Abgleich* ein, mit *Vollimport starten* holst du sofort alles.

**Nicht übernommen:**

- Mehr als fünf Bilder der Galerie – die Quelle liefert im Schnitt rund neun je Eintrag. Die Grenze steht im Mapping
  des Konnektors an der Regel `media` (`limit`).
- Ansprechpersonen, Merkmale, Bewertungen und fremdsprachige Texte.

Bilder ohne Creative-Commons-Lizenz kommen ohne Lizenzangabe an und müssen vor einer Veröffentlichung geprüft werden.

### Konfiguration

```json
{
  "items_path": "items",
  "id_path": "global_id",
  "urls": [
    { "url": "https://meta-ai.tourdata.at/meta/search?template=ET2014A.json&experience={{config.experience}}&mkt=de&type=Hotel", "add": { "_typ": "accommodation" } }
  ],
  "paging": { "type": "offset", "param": "offset", "size": 200, "size_param": "limit", "total_path": "overallcount" },
  "auth": { "type": "query", "name": "licensekey" }
}
```

Die vollständige Vorlage mit allen fünf Adressen steht in `extension.json`, ein gekürztes Beispiel der Quelle in
`samples/beispiel.json`.
