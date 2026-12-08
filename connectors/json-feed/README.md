# JSON-Feed

## Anbieter

**destination.one GmbH** – Hersteller von one.data. Diese Extension gehört zum offiziellen Katalog
[onedata-ext](https://github.com/destination-one/onedata-ext) und wird mit one.data gepflegt.

- Web: [www.destination.one](https://www.destination.one)
- Kontakt: [info@destination.one](mailto:info@destination.one)

## Kurzbeschreibung

Allgemeine Vorlage: einen JSON-Feed per Adresse abrufen und mit einem eigenen Mapping übernehmen.

## Beschreibung

Viele Quellen liefern ihre Daten als eine einzige JSON-Datei unter einer festen Adresse – etwa der
Veranstaltungskalender einer Stadt. Für solche Einzelfeeds brauchst du keine eigene Extension: Du legst
aus dieser Vorlage einen Konnektor an, trägst die Adresse ein und beschreibst im Mapping, welches Feld
der Quelle in welches Feld von one.data gehört.

So gehst du vor:

1. Unter *Administration → Konnektoren* einen Konnektor aus der Vorlage **JSON-Feed** anlegen.
2. Adresse des Feeds eintragen und ein **eigenes Quellsystem je Feed** vergeben (z. B. `stadtkalender-a`).
   Das Quellsystem ist der Namensraum der externen IDs – zwei Feeds mit demselben Quellsystem würden
   sich gegenseitig Datensätze überschreiben oder löschen.
3. Im Reiter **Mapping** die Felder zuordnen (eigene Version des Mandanten).
4. Im Reiter **Testlauf** prüfen, was der Lauf anlegen, ändern und löschen würde – er schreibt nichts.
5. Kategorien der Quelle unter **Zuordnungen** auf eure Kategorien legen, dann den Konnektor aktivieren.

Die Vorlage schickt keine Zugangsdaten mit. Braucht ein Feed eine Anmeldung, hinterlege sie nur als
**Name eines Secrets** (`credentials_ref`).

### Konfiguration

```json
{
  "url": "https://www.example.org/feed.json",
  "items_path": "events",
  "id_path": "id",
  "sync": {
    "update_mode": "fields",
    "lock_fields": true,
    "delete_missing": true,
    "create_status": "pending"
  }
}
```

| Angabe | Bedeutung |
|---|---|
| `url` | Adresse des Feeds. Mehrere Adressen derselben Quelle: `urls` statt `url`. |
| `items_path` | Pfad zur Liste der Datensätze. Entfällt, wenn die Antwort selbst die Liste ist. |
| `id_path` | Feld mit der eindeutigen ID der Quelle. |
| `sync.update_mode` | `fields`: gelieferte Felder gehören der Quelle, alles andere bleibt in eurer Hand. |
| `sync.lock_fields` | Gelieferte Felder sind in der Eingabemaske gesperrt. |
| `sync.delete_missing` | Was die Quelle nicht mehr liefert, kommt in den Papierkorb. |
| `sync.create_status` | Neue Datensätze warten auf Freigabe (`pending`). |

### Beispiel: Veranstaltungskalender

Zwei typische Formen, beide mit erfundenen Daten unter `samples/`. Der Datentyp `event` verlangt Name
und Kategorie; Kategorien kommen über die Zuordnungsliste `kategorien` (Regel `lookup`).

**Stadtkalender A** (`samples/stadtkalender-a.json`): Die Antwort ist die Liste. Termine stehen als
Zeitpunkte mit Zeitversatz in `intervals`; ist `hideEnd` gesetzt, hat die Quelle nur einen Platzhalter
als Ende geliefert (23:59) – der Termin bekommt dann kein Ende. Texte und Adressen wählt das Mapping
über einen Wert aus (`[type=text/html]`, `[rel=location]`).

```json
{
  "entity_type": "event",
  "id": "id",
  "fields": [
    { "target": "designation", "source": "title", "transform": ["trim"], "required": true },
    { "target": "name", "i18n": { "de-DE": "title" }, "transform": ["trim"], "required": true },
    { "target": "texts.descriptionSummer", "i18n": { "de-DE": "texts[type=text/html].value" } },
    { "target": "venue.name", "source": "addresses[rel=location].name" },
    { "target": "venue.street", "source": "addresses[rel=location].street" },
    { "target": "venue.postalCode", "source": "addresses[rel=location].zip", "transform": ["string"] },
    { "target": "venue.city", "source": "addresses[rel=location].city" },
    { "target": "organizer.name", "source": "addresses[rel=organizer].name" },
    { "target": "organizer.email", "source": "addresses[rel=organizer].email" },
    { "target": "organizer.phone", "source": "addresses[rel=organizer].phone" },
    { "target": "geo.latitude", "source": "geo.latitude", "transform": ["float"] },
    { "target": "geo.longitude", "source": "geo.longitude", "transform": ["float"] },
    { "target": "dates", "convert": "dates", "source": "intervals[*]",
      "options": { "start": "start", "end": "end", "hide_end": "hideEnd" } },
    { "target": "media", "each": "images[*]", "fields": [
        { "target": "url", "source": "url", "required": true },
        { "target": "title", "i18n": { "de-DE": "caption" } },
        { "target": "copyright", "source": "copyright" },
        { "target": "license", "source": "license", "map": { "CC-BY-SA": "cc-by-sa-4.0", "CC-BY": "cc-by-4.0", "CC0": "cc0-1.0" }, "unmapped": "drop" } ] },
    { "target": "categories", "source": "categories[*]", "lookup": "kategorien" }
  ]
}
```

**Stadtkalender B** (`samples/stadtkalender-b.json`, `items_path: "events"`, `id_path: "nr"`): Termine
ohne Zeitversatz (Ortszeit). Beginn um 00:00 ohne Ende oder mit Ende um 00:00 heißt hier „ganztägig“
(`midnight_all_day`); ein Ende vor dem Beginn am selben Tag (22:00–00:45) gilt als Ende am Folgetag.
Die Koordinate steht als „Breite, Länge“ in einem Text und wird mit `regex` zerlegt.

```json
{
  "entity_type": "event",
  "id": "nr",
  "fields": [
    { "target": "designation", "source": "titel", "transform": ["trim"], "required": true },
    { "target": "name", "i18n": { "de-DE": "titel" }, "transform": ["trim"], "required": true },
    { "target": "texts.teaserSummer", "i18n": { "de-DE": "untertitel" } },
    { "target": "texts.descriptionSummer", "i18n": { "de-DE": "beschreibung" } },
    { "target": "venue.name", "source": "ort.name" },
    { "target": "venue.street", "source": "ort.strasse" },
    { "target": "venue.postalCode", "source": "ort.plz", "transform": ["string"] },
    { "target": "venue.city", "source": "ort.stadt" },
    { "target": "organizer.name", "source": "veranstalter" },
    { "target": "geo.latitude", "source": "ort.koordinate", "transform": ["regex:^\\s*(-?[0-9.]+)\\s*,", "float"] },
    { "target": "geo.longitude", "source": "ort.koordinate", "transform": ["regex:,\\s*(-?[0-9.]+)\\s*$", "float"] },
    { "target": "dates", "convert": "dates", "source": "termine[*]",
      "options": { "start": "von", "end": "bis", "midnight_all_day": true } },
    { "target": "prices.adult", "source": "termine[0].preis", "transform": ["float"] },
    { "target": "prices.info", "i18n": { "de-DE": "termine[0].preisinfo" } },
    { "target": "media", "each": "bilder[*]", "fields": [
        { "target": "url", "source": "url", "required": true },
        { "target": "copyright", "source": "titel", "transform": ["regex:^(?:©\\s*)?(.+)$", "trim"] } ] },
    { "target": "categories", "source": "rubriken[*]", "lookup": "kategorien" }
  ]
}
```

**Grenzen:** Preise und Absagen je Termin kennt der Datentyp nur einmal je Veranstaltung – das Beispiel
nimmt die Angaben des ersten Termins. Bilder ohne Lizenzangabe werden übernommen, aber erst nach eurer
Prüfung ausgespielt.

### Beispiel: ein Datensatz je Termin

Manche Quellen liefern jede Aufführung als eigenen Datensatz (`samples/stadtkalender-c.json`). `group` in der
Konfiguration des Konnektors (Reiter Verbindung, Ansicht JSON) fasst sie nach dem Abruf zu einer Veranstaltung zusammen:

```json
"group": { "by": "reihe", "as": "termine", "sort": "beginn" }
```

Datensätze mit derselben `reihe` werden einer; der früheste liefert Titel und Beschreibung, alle Mitglieder
stehen als Liste in `termine`. Datensätze ohne `reihe` bleiben einzeln und stehen ebenfalls in `termine` –
dasselbe Mapping gilt für beide:

```json
{
  "entity_type": "event",
  "fields": [
    { "target": "designation", "source": "titel", "required": true },
    { "target": "name", "i18n": { "de-DE": "titel" } },
    { "target": "dates", "convert": "dates", "source": "termine[*]",
      "options": { "start": "beginn", "end_time": "bis", "timezone": "Europe/Berlin" } },
    { "target": "venue.name", "source": "ort" },
    { "target": "categories", "source": "rubrik", "lookup": "kategorien" }
  ]
}
```

Die Reihe wird die externe ID der Veranstaltung (`id` im Mapping entfällt). Hat die Quelle keine Reihen-ID,
gruppiert `"by": ["titel", "ort"]` mit `"id": "hash"` nach gleichen Texten – ändert die Quelle den Titel,
entsteht dann eine neue Veranstaltung. Zusammenfassen gibt es nicht zusammen mit einem Delta-Abruf.

Die vollständige Referenz der Mapping-Regeln steht in der one.data-Dokumentation (Entwicklerhandbuch,
Abschnitt Mapping).
