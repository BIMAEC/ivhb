# IVHB Grundontologie für IFC-Prüfung + Erweiterungen Kanton Zürich

Maschinenlesbare Fassung der harmonisierten Baubegriffe der Schweiz (IVHB, Anhang 1). Dazu gehören die Messweisen, mit denen ein
Mass aus einem IFC-Modell entsteht, die Regeln des Kantons Zürich (PBG, ABV) und die IFC-Merkmale, die eine automatische Prüfung
eines Baugesuchs aus einem BIM-Modell braucht.

Version 0.3, Stand 10.12.2026. Autoren: Liane Keller ([@DPPIP3](https://github.com/DPPIP3)) und David Müller ([@BIMAEC](https://github.com/BIMAEC)), MSc VDC FHNW, HS 2026.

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
Ein Beispiel für die Anwendung ist der [IVHB-IFC-Checker](https://github.com/BIMAEC/IVHB-IFC-Checker).

## Adresse
Der Namensraum der Begriffe ist `https://w3id.org/ivhb#` (Präfix `ivhb:`). Die Adressen `https://w3id.org/ivhb/…` sind dauerhafte
Bezeichner (w3id.org). Sie leiten auf die Seiten dieses Repositories weiter, je nach gewünschtem Format als Turtle, JSON-LD oder HTML.

## Aufbau
| Pfad | Inhalt |
|---|---|
| `latest/` | Neueste Fassung: je Modul `<modul>.ttl`, `<modul>.jsonld` und `<modul>.html` |
| `latest/modul/` | Jedes Modul genau so, wie es ist (`https://w3id.org/ivhb/modul/<name>`) |
| `0.3/` | Version 0.3, vorerst eine Kopie von `latest/` |
| `index.html` | Übersicht aller Module |

Die Module sind in vier Schichten geordnet. Eine Datei nennt nur Begriffe aus tieferen Schichten oder aus ihrer eigenen Schicht.

| Schicht | Modul | Inhalt |
|---|---|---|
| 1 Kern | `ivhb` | Begriffe der IVHB und das Prüfmodell (Prüfgrösse, Grenzwert, Vorlage, Rechtsebene) |
| 2 Messen | `messung`, `geo3d`, `geo3d-funktionen` | Rezepte und Messparameter; 3D-Geometrie als Funktionen; Beschreibung dieser Funktionen zum Nachbauen (Vorschlag im Stil von GeoSPARQL, kein Standard) |
| 2 Messen | `ableitung`, `baukasten` | Namensräume der Messbegriffe: je eine Datei mit allen Begriffen dieses Namensraums |
| 2 Messen | `sia416`, `merkmale`, `erlasse`, `quellen` | Flächenarten nach SIA 416; Merkmale aus dem IFC; Erlasse und Gesetzesstellen; Quellen der Geodaten |
| 3 Kanton | `ivhb-zh`, `recht-zh`, `recht-gemeinden` | Zürcher Begriffe und Vorlagen; Rechtsdaten des Kantons und der Gemeinden |
| 4 Regeln | `regeln`, `erkennung`, `kontext`, `erlasse-kontrolle` | Regeln und Formen; Erkennung der Begriffe im IFC; Kontext der Parzelle; Kontrolle der Gesetzesstellen |

Je Namensraum gibt es eine Seite gleichen Namens mit allen seinen Begriffen. Zu den Modulen oben kommen darum die Seiten `ifcm`, `ifcp`, `regeldatei` und `quelle`; `zh` ist dieselbe Seite wie `ivhb-zh`.


## Zitierweise
Keller, L., Müller, D., 2026. IVHB Grundontologie für IFC-Prüfung + Erweiterungen Kanton Zürich, Version 0.3.
Zenodo. DOI: _DOI folgt beim GitHub-Release_. https://w3id.org/ivhb

Die Angaben zum Zitieren stehen auch in `CITATION.cff`. GitHub zeigt sie über «Cite this repository» an.

## Grenzen
- **Nur Kanton Zürich.** Die Rechtsdaten gelten für den Kanton Zürich und sechs Zonen. Für andere Gemeinden gibt es nur die kantonalen Werte.
- **Nicht von einer Fachperson bestätigt.** Die Werte der Zonen wurden mit Hilfe eines Sprachmodells aus den Bau- und Zonenordnungen
  gelesen und gegen den Text geprüft. Eine unabhängige Fachperson hat sie nicht bestätigt. Auslegungen von
  Gesetzestexten sind als solche vermerkt.
- **Lücken im Data Dictionary.** Von 111 Begriffen haben 0 keine deutsche Definition (`skos:definition`) und 2 keine Fundstelle
  (`dct:source`). 37 Begriffe haben einen französischen Namen.
- **Vorläufig.** Die Version 0.3 ist ein Zwischenstand. Begriffe können sich noch ändern.

Genauer beschreibt die Grenzen der Ontologie und ihrer Anwendung das README des
[IVHB-IFC-Checkers](https://github.com/BIMAEC/IVHB-IFC-Checker).

## Lizenz
Die Ontologie steht unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) (Namensnennung), siehe `LICENSE`.
Die zitierten Rechtstexte (IVHB, PBG, ABV, BZO der Gemeinden) sind amtliche Erlasse. Normtexte wie die SIA 416 sind nur mit Begriff
und Fundstelle genannt. Nicht enthalten ist die lokale Kopie der IFC-4.3-Klassen aus dem buildingSMART Data Dictionary (bSDD); sie hat
eine eigene Lizenz, und das Quellenregister nennt sie.
Die Software, die diese Ontologie nutzt (IVHB-IFC-Checker), steht unter MIT, die Viewer-Teile unter MPL-2.0; das gilt nicht für dieses Repository.

## Kontakt
Fragen, Fehler und Vorschläge bitte als [Issue auf GitHub](https://github.com/BIMAEC/ivhb/issues). Es gibt keine E-Mail-Adresse.

