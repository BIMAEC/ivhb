# IVHB Grundontologie für IFC-Prüfung + Erweiterungen Kanton Zürich

Maschinenlesbare Fassung der harmonisierten Baubegriffe der Schweiz (IVHB, Anhang 1). Dazu gehören die Messweisen, mit denen ein
Mass aus einem IFC-Modell entsteht, die Regeln des Kantons Zürich (PBG, ABV) und die IFC-Merkmale, die eine automatische Prüfung
eines Baugesuchs aus einem BIM-Modell braucht.

Version 1.0, Stand 31.12.2026. Autoren: Liane Keller ([@DPPIP3](https://github.com/DPPIP3)) und David Müller ([@BIMAEC](https://github.com/BIMAEC)), MSc VDC FHNW, HS 2026.

Die Ontologie ist keine amtliche Veröffentlichung. Sie gibt weder die Organe der IVHB noch den Kanton Zürich, die Gemeinden oder den
SIA wieder. Massgebend ist immer der Rechtstext.

## Was ist das?
- Die Begriffe der IVHB mit Definition und Fundstelle als RDF/OWL (Turtle). Dazu kommen die Zürcher Begriffe und Vorlagen.
- Die Messweisen: Wie entsteht ein Mass wie die Gesamthöhe, der Grenzabstand oder die Ausnützungsziffer aus einem IFC-Modell?
- Rechtsdaten: Grenzwerte des Kantons und von sechs Zürcher Zonen, je mit Fundstelle.
- Regeln (SHACL und SPARQL): Sie vergleichen den Istwert mit dem Grenzwert. Fehlt eine Angabe, gibt es kein Urteil, sondern einen Grund.

## Für wen?
Für alle, die Baurecht und BIM verbinden wollen: Forschende, Softwareentwickelnde und Behörden. Die Ontologie trennt Begriffe,
Messweisen und Recht von der Software. Wer eine andere Prüfsoftware baut, kann dieselbe Ontologie nutzen.
Ein Beispiel für die Anwendung ist [IVHB-Check](https://github.com/BIMAEC/ivhb-check), online unter <https://ivhb-check.ch>.

## Adresse
Der Namensraum der Begriffe ist `https://w3id.org/ivhb#` (Präfix `ivhb:`). Die Adressen `https://w3id.org/ivhb/…` sind dauerhafte
Bezeichner (w3id.org). Sie leiten auf die Seiten dieses Repositories weiter, je nach gewünschtem Format als Turtle, JSON-LD oder HTML.

## Aufbau
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/aufbau-dunkel.svg">
  <img src="bilder/aufbau.svg" alt="Aufbau der Ontologie: drei Rechtsebenen und die Werkzeugmodule">
</picture>

Die Ontologie hat drei Rechtsebenen und dazu Werkzeugmodule. Jede Ebene baut auf der darüber auf.

| Ebene | Modul | Inhalt |
|---|---|---|
| **IVHB** | `ivhb` | Begriffe und Messvorschriften der IVHB, SIA 416, Wortlaut. Keine Grenzwerte. Gilt für jeden Kanton mit den Begriffen der IVHB. |
| **Kanton Zürich** | `zuerich` | PBG und ABV: Vorlagen, kantonale Werte und Regeln, Wortlaut |
| **Gemeinde** | `gemeinden` und die Zonendateien unter `zonen/` | Bau- und Zonenordnung (BZO): Grenzwerte je Zone, Wortlaut |

Die Werkzeugmodule gehören zu keiner Rechtsebene, alle nutzen sie gemeinsam:

| Werkzeugmodul | Datei | Inhalt |
|---|---|---|
| **Merkmale** | `merkmale` | Eigenschaften aus dem IFC-Modell |
| **Erkennung** | `erkennung` | Begriffe im IFC-Modell finden |
| **Kontext** | `kontext`, `quellen` | Geodaten der Parzelle zuordnen, Quellen der Daten |
| **3D-Geometrie** | `geo3d`, `geo3d-funktionen` | Funktionen für die Messung (Vorschlag im Stil von GeoSPARQL, kein Standard) |
| **Regelkern** | `regelkern` | Bedingung, Vorrang, Zuschlag, Urteil |
| **Kontrolle der Erlasse** | `erlasse-kontrolle` | prüft die Fundstellen, nicht das Gebäude |

Für Gebäude und Geschosse verwendet die Ontologie die Building Topology Ontology (BOT).

### Wo liegt was?
| Pfad | Inhalt |
|---|---|
| `latest/` | Neueste Fassung: je Modul `<modul>.ttl`, `<modul>.jsonld` und `<modul>.html` |
| `latest/modul/` | Jedes Modul genau so, wie es ist (`https://w3id.org/ivhb/modul/<name>`) |
| `latest/zonen/` | Zonendateien je Gemeinde und Zone (`https://w3id.org/ivhb/zonen/<Zone>`) |
| `1.0/` | Version 1.0 (`https://w3id.org/ivhb/1.0/…`) |
| `index.html` | Übersicht aller Module |

Je Namensraum gibt es unter `latest/` eine Seite mit allen seinen Begriffen: `ivhb`, `ableitung`, `baukasten`, `sia416`, `geo3d`,
`ifcm`, `ifcp`, `merkmale`, `erlasse`, `regeln`, `regeldatei` und `quelle`.


## Beispiel: Grenzabstand in Elgg
In der Zone W2A in Elgg gelten drei Grenzabstände. So stehen sie in der Ontologie:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/beispiel-grenzabstand-elgg-dunkel.svg">
  <img src="bilder/beispiel-grenzabstand-elgg.svg" alt="Graph der drei Grenzabstände der Zone W2A in Elgg mit Vorlage, Bedingung und Messabfrage">
</picture>

Von rechts nach links gelesen:

- **Grau, Gemeinde:** Die Zonendatei nennt nur die Zahl, die Zone und den Artikel, hier 4.0 m nach BZO Elgg, Art. 47.
- **Dunkelblau, Kanton:** Die Vorlage sagt, was die Zahl bedeutet und wo sie gilt. Der grosse Grenzabstand (8.0 m) gilt an der Hauptwohnseite,
  der kleine (4.0 m) an den übrigen Seiten. Der Wert für Kleinbauten (3.5 m) geht vor.
- **Hellblau, IVHB:** Der Begriff Grenzabstand trägt die Definition (IVHB 7.1) und die Messabfrage in SPARQL.
- **Orange, Werkzeug:** Die 3D-Geometrie liefert den Baukörper, an dem gemessen wird.

In der Zonendatei sieht der kleine Grenzabstand so aus (gekürzt):

```turtle
rd:Zone_Elgg_W2A__grenzabstand_klein a ivhb:Grenzwert ;
  ivhb:inZone rd:Zone_Elgg_W2A ;
  ivhb:vorlage ivhb:ZH_KleinerGrundabstand ;
  ivhb:wert "4.0"^^xsd:decimal ;
  ivhb:fundstelle "BZO Elgg, Art. 47" ;
  rd:pruefstand "durchgesehen" .
```

## Beispiel: Nachvollziehbarkeit eines Urteils
Eine Seite eines Wohnhauses in Elgg steht 3.974 m von der Grenze entfernt, verlangt sind 4 m. Das Urteil lautet «verletzt».

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/weg-eines-urteils-dunkel.svg">
  <img src="bilder/weg-eines-urteils.svg" alt="Graph eines Urteils zum Grenzabstand mit dem Weg zurück zu Gebäude, Artikel und Messabfrage">
</picture>

Die dicken Linien zeigen den Weg vom Urteil zurück: links zur Gebäudeseite und zum Gebäude, in der Mitte zum Begriff der IVHB und
zur Messabfrage, rechts zum Grenzwert und zum Artikel der Gemeinde. So lässt sich jedes Urteil nachprüfen.

## Ontologie erweitern
Immer auf der tiefsten Ebene ergänzen, die ausreicht. So bleibt gleich, was für alle gilt.

| Was fehlt? | Wo ergänzen? | Was ist zu tun? | Programm ändern? |
|---|---|---|---|
| **Eine Zone** einer Zürcher Gemeinde | neue Zonendatei | Werte mit Fundstelle eintragen, siehe [Neue Zone beitragen](#neue-zone-beitragen) | nein |
| **Eine Bestimmung**, für die es noch keine Vorlage gibt | `zuerich` | Vorlage anlegen: für welches Mass, mindestens oder höchstens, unter welcher Bedingung, mit welcher Ausnahme und welchem Vorrang | nein, solange die Bedingung schon vorgesehen ist |
| **Ein Mass** oder Begriff der IVHB | `ivhb` | Begriff mit Definition und Ziffer anlegen, dazu die Messabfrage in SPARQL | nur, wenn eine Geometriefunktion fehlt |
| **Ein anderer Kanton** | eigenes Kantonsmodul und eigene Zonendateien statt `zuerich` und `gemeinden` | Vorlagen, Werte und Messparameter des Kantons; `ivhb` und die meisten Werkzeugmodule bleiben | ja, für die Geodienste des Kantons |

Dabei gilt:

1. **Jeder Wert hat eine Fundstelle** (`ivhb:fundstelle`) mit Artikel und Absatz. Wo die BZO nichts regelt, wird auch das festgehalten.
2. **Keine Grenzwerte im IVHB-Modul.** Zahlen gehören zum Kanton oder zur Gemeinde.
3. **Bestehende Begriffe nicht umdeuten.** Lieber einen neuen Begriff anlegen. Eine veröffentlichte Version bleibt unverändert.
4. **Auslegungen kennzeichnen** (`skos:editorialNote`), damit sichtbar ist, was nicht wörtlich im Gesetz steht.
5. **Prüfen.** Mit einem Modell testen, dessen Ergebnis man vorher von Hand hergeleitet hat, je einmal eingehalten und einmal verletzt.

Braucht eine Bestimmung eine neue Vorlage, müssen die bestehenden Zonendateien um den neuen Wert ergänzt werden.
Vorschläge bitte als [Issue](https://github.com/BIMAEC/ivhb/issues) einreichen.

**Wie weit reicht das Vokabular?** Für je eine Wohnzone der 63 Zürcher Gemeinden mit harmonisierter BZO wurden die Festlegungen mit dem
Baurechtsassistenten Atlas abgefragt. Es fehlte kein Begriff. Nicht abbildbar war nur das halbe anrechenbare Untergeschoss in Oberrieden.

## Zitierweise
Keller, L., Müller, D., 2026. IVHB Grundontologie für IFC-Prüfung + Erweiterungen Kanton Zürich, Version 1.0.
Zenodo. DOI: _DOI folgt beim GitHub-Release_. https://w3id.org/ivhb

Die Angaben zum Zitieren stehen auch in `CITATION.cff`. GitHub zeigt sie über «Cite this repository» an.

## Grenzen
- **Nur Kanton Zürich.** Die Rechtsdaten gelten für den Kanton Zürich und sechs Zonen. Für andere Gemeinden gibt es nur die kantonalen Werte.
- **Nicht von einer Fachperson bestätigt.** Die Werte der Zonen wurden mit Hilfe eines Sprachmodells aus den Bau- und Zonenordnungen
  gelesen und gegen den Text geprüft. Eine unabhängige Fachperson hat sie nicht bestätigt. Auslegungen von
  Gesetzestexten sind als solche vermerkt.

Die Grenzen der Prüfung selbst beschreibt die Seite [Grenzen von IVHB-Check](https://github.com/BIMAEC/ivhb-check/blob/main/docs/grenzen.md).

## Neue Zone beitragen
Die Ontologie enthält sechs Zürcher Zonen: Bassersdorf W2L 1.5, Dürnten W 2.9, Elgg W2A, Embrach W3, Neftenbach WG2/45 und
Richterswil W2/30. Eine weitere Zone kommt so dazu:

1. **Erzeugen.** Im Viewer die Funktion «Neue Zone erkunden» öffnen. Sie fragt den Baurechtsbot Atlas dreimal.
   Jeden Wert mit der Bau- und Zonenordnung (BZO), dem kantonalen Recht und der IVHB vergleichen.
   Mit «Freigeben» entsteht die Zonendatei mit dem Prüfstand «durchgesehen». Auf dem eigenen Rechner ist sie sofort nutzbar (im Browser gespeichert, gekennzeichnet als lokal).
   Dafür braucht es eine Anmeldung bei Atlas im Viewer.
2. **Einreichen.** Ein [Issue](https://github.com/BIMAEC/ivhb/issues) in diesem Repository eröffnen,
   die Zonendatei (`.ttl`) anhängen und die Links zur BZO angeben.
3. **Aufnahme.** Die Werte werden noch einmal gegen die Rechtstexte gelesen. Danach kommt die Zone in die Ontologie und
   erscheint unter `latest/zonen/`. Viewer und Kommandozeile nutzen sie dann ohne Update.

Bis zur Aufnahme ist die Zone nur eine lokale Datei und nicht Teil der Ontologie.

## Lizenz
Die Ontologie steht unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) (Namensnennung), siehe `LICENSE`.
Die zitierten Rechtstexte (IVHB, PBG, ABV, BZO der Gemeinden) sind amtliche Erlasse. Normtexte wie die SIA 416 sind nur mit Begriff
und Fundstelle genannt. Nicht enthalten ist die lokale Kopie der IFC-4.3-Klassen aus dem buildingSMART Data Dictionary (bSDD); sie hat
eine eigene Lizenz, und das Quellenregister nennt sie.
Die Software IVHB-Check, die diese Ontologie nutzt, steht unter MPL-2.0; das gilt nicht für dieses Repository.

## Kontakt
Fragen, Fehler und Vorschläge bitte als [Issue auf GitHub](https://github.com/BIMAEC/ivhb/issues). Es gibt keine E-Mail-Adresse.

