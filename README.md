# IVHB Grundontologie für IFC-Prüfung + Erweiterungen Kanton Zürich

Maschinenlesbare Fassung der harmonisierten Baubegriffe der Schweiz (IVHB, Anhang 1). Dazu gehören die Messweisen, mit denen ein
Mass aus einem IFC-Modell entsteht, die Regeln des Kantons Zürich (PBG, ABV) und die IFC-Merkmale, die eine automatische Prüfung
eines Baugesuchs aus einem BIM-Modell braucht.

Eingefroren: Version 1.0 (11.12.2026). Neueste Fassung unter `latest/`: 1.0.1 (19.12.2026). Autoren: Liane Keller ([@DPPIP3](https://github.com/DPPIP3)) und David Müller ([@BIMAEC](https://github.com/BIMAEC)), MSc VDC FHNW, HS 2026.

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
Ein Beispiel für die Anwendung ist [IVHB-Check](https://github.com/BIMAEC/ivhb-viewer), online unter <https://ivhb-check.ch>.

## Adresse
Der Namensraum der Begriffe ist `https://w3id.org/ivhb#` (Präfix `ivhb:`). Die Adressen `https://w3id.org/ivhb/…` sind dauerhafte
Bezeichner (w3id.org). Sie leiten auf die Seiten dieses Repositories weiter, je nach gewünschtem Format als Turtle, JSON-LD oder HTML.

## Aufbau
| Pfad | Inhalt |
|---|---|
| `latest/` | Neueste Fassung: je Modul `<modul>.ttl`, `<modul>.jsonld` und `<modul>.html` |
| `latest/modul/` | Jedes Modul genau so, wie es ist (`https://w3id.org/ivhb/modul/<name>`) |
| `latest/zonen/` | Zonendateien je Gemeinde und Zone (`https://w3id.org/ivhb/zonen/<Zone>`) |
| `1.0/` | Eingefrorene Version 1.0 (`https://w3id.org/ivhb/1.0/…`) |
| `index.html` | Übersicht aller Module |

Die Module unter `latest/modul/` gehören zu vier Gruppen. Die Rechtsebenen bauen aufeinander auf (Gemeinde → Zürich → IVHB);
IVHB und Werkzeuge verweisen gegenseitig aufeinander. Ein anderer Kanton ersetzt `zuerich` und `gemeinden`.

| Schicht | Modul | Inhalt |
|---|---|---|
| 1 Kern | `ivhb` | Begriffe der IVHB und Prüfmodell, Messvorschriften, IVHB-Regeln, SIA 416, Wortlaut IVHB |
| 2 Werkzeug | `regelkern`, `geo3d`, `geo3d-funktionen` | Allgemeiner Regelkern und Vokabular der Messung; 3D-Geometrie als Funktionen und ihre Beschreibung (Vorschlag im Stil von GeoSPARQL, kein Standard) |
| 2 Werkzeug | `erkennung`, `merkmale`, `kontext`, `erlasse-kontrolle`, `quellen` | Erkennung der Begriffe im IFC; Merkmale aus dem IFC; Kontext der Parzelle; Kontrolle der Gesetzesstellen; Quellen der Daten |
| 3 Kanton | `zuerich` | Zürcher Begriffe, Vorlagen, Zahlen, Messparameter und Regeln (PBG, ABV), Wortlaut |
| 4 Gemeinde | `gemeinden` | Werte der Gemeinden ohne eigene Zonendatei, Wortlaut der Bau- und Zonenordnungen |

Je Namensraum gibt es unter `latest/` eine Seite mit allen seinen Begriffen: `ivhb`, `ableitung`, `baukasten`, `sia416`, `geo3d`,
`ifcm`, `ifcp`, `merkmale`, `erlasse`, `regeln`, `regeldatei` und `quelle`.


## Zitierweise
Keller, L., Müller, D., 2026. IVHB Grundontologie für IFC-Prüfung + Erweiterungen Kanton Zürich, Version 1.0.
Zenodo. DOI: _DOI folgt beim GitHub-Release_. https://w3id.org/ivhb

Die Angaben zum Zitieren stehen auch in `CITATION.cff`. GitHub zeigt sie über «Cite this repository» an.

## Grenzen
- **Nur Kanton Zürich.** Die Rechtsdaten gelten für den Kanton Zürich und sechs Zonen. Für andere Gemeinden gibt es nur die kantonalen Werte.
- **Nicht von einer Fachperson bestätigt.** Die Werte der Zonen wurden mit Hilfe eines Sprachmodells aus den Bau- und Zonenordnungen
  gelesen und gegen den Text geprüft. Eine unabhängige Fachperson hat sie nicht bestätigt. Auslegungen von
  Gesetzestexten sind als solche vermerkt.
- **Lücken im Data Dictionary.** Von 123 Begriffen haben 12 keine deutsche Definition (`skos:definition`) und 3 keine Fundstelle
  (`dct:source`). 37 Begriffe haben einen französischen Namen.
- **Stand.** Die Version 1.0 ist ein eingefrorener Stand. Spätere Änderungen erscheinen unter einer neuen Version.

Die Grenzen der Prüfung selbst beschreibt das README von [IVHB-Check](https://github.com/BIMAEC/ivhb-viewer#grenzen).

## Neue Zone beitragen
Die Ontologie enthält sechs Zürcher Zonen. Eine weitere Zone kommt so dazu:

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

