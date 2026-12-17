# MoersbergerSport Open Data (CC BY 4.0)

Kuratierte, quellenbelegte Sport-Datensätze im CSV-Format von [moersbergersport.de](https://www.moersbergersport.de/). Alle Daten stammen aus Primärquellen (Herstellerangaben, Verbandsordnungen, Normen) und stehen unter der Lizenz **Creative Commons Attribution 4.0 International (CC BY 4.0)** zur freien Nutzung bereit.

> **English summary:** Curated, source-verified open sports datasets (CSV, CC BY 4.0) covering cycling (hookless tires), running (World Athletics ≤ 40 mm road shoes), triathlon (DTU / World Triathlon wetsuit temperature limits), swimming (World Aquatics 2025 base times), strength & HYROX (IPF GL / DOTS / Wilks 2020 coefficients, HYROX division weights), and mountain sports (NWS windchill matrix, UIAA/DAV climbing & bouldering grades).

---

## Datensätze im Überblick

| Datei | Inhalt | Primärquellen | Interaktive Seite & Rechner |
|---|---|---|---|
| [`data/hookless-reifen.csv`](data/hookless-reifen.csv) | 141 Rennrad- und Gravelreifen mit Hookless-Freigabe, Höchstdruck (bar), Gewicht, ETRTO und Abrufdatum | Herstellerdatenblätter (Continental, Schwalbe, Pirelli, Vittoria, Michelin u. a.) | [Hookless-Reifenliste](https://www.moersbergersport.de/hookless-reifen/) · [Reifendruck-Rechner](https://www.moersbergersport.de/reifendruck/) |
| [`data/laufschuhe-world-athletics.csv`](data/laufschuhe-world-athletics.csv) | 40 Straßenlauf-Wettkampfschuhe und Super-Trainer mit Stack-Höhe (Ferse/Vorfuß), Sprengung, Gewicht, Platte und WA-Status (≤ 40 mm) | World Athletics Approved Shoe List & Herstellerangaben | [WA-Wettkampfschuhe](https://www.moersbergersport.de/laufen/wettkampfschuhe/) |
| [`data/triathlon-neopren-grenzen.csv`](data/triathlon-neopren-grenzen.csv) | Offizielle Wassertemperatur-Grenzen für Neoprenpflicht, Freigabe, Verbot und Absage | DTU Sportordnung § 21 & World Triathlon Competition Rules 4.2 | [Neopren-Temperaturgrenzen](https://www.moersbergersport.de/triathlon/neopren-grenzen/) |
| [`data/schwimmen-aqua-basiszeiten.csv`](data/schwimmen-aqua-basiszeiten.csv) | 34 offizielle Langbahn- (50 m) und Kurzbahn-Basiszeiten (25 m) für AQUA-/FINA-/DSV-Punkte inkl. 700- und 500-Punkte-Richtzeiten | World Aquatics Points Table 2025 | [AQUA-Punkterechner](https://www.moersbergersport.de/schwimmen/aqua-punkte/) |
| [`data/kraft-relativkraft-koeffizienten.csv`](data/kraft-relativkraft-koeffizienten.csv) | Alle 12 offiziellen Koeffizientensätze für IPF GL Points (2020), DOTS (2019) und Wilks 2020 (Männer/Frauen, Classic/Equipped) | IPF Technical Rules, OpenPowerlifting / DOTS, Wilks 2020 | [Relativkraft-Rechner](https://www.moersbergersport.de/kraft/relativkraft/) |
| [`data/kraft-hyrox-gewichte.csv`](data/kraft-hyrox-gewichte.csv) | Offizielle Stationsgewichte, Distanzen und Wall-Ball-Zielhöhen für alle 10 HYROX-Divisionen (Open, Pro, Doubles, Relay) | HYROX Official Rulebook 2025/2026 | [HYROX Split-Rechner](https://www.moersbergersport.de/kraft/hyrox/) |
| [`data/berg-windchill-nws.csv`](data/berg-windchill-nws.csv) | Gefühlte Temperatur nach der offiziellen NWS- / Environment-Canada-Formel (2001) für Lufttemperaturen ≤ 10 °C und Wind ≥ 4,8 km/h | NOAA / National Weather Service & Environment Canada (2001) | [Windchill-Rechner & Tabelle](https://www.moersbergersport.de/berg/windchill/) |
| [`data/berg-klettergrade.csv`](data/berg-klettergrade.csv) | 56 Schwierigkeitsstufen für Seilklettern (UIAA, Französisch, YDS, Ewbank, Britisch) und Bouldern (Fontainebleau, V-Scale) | UIAA / DAV Vergleichstabellen | [Klettergrade umrechnen](https://www.moersbergersport.de/berg/klettergrade/) |

---

## Spiegel & Zitierbare Archive

- **Zenodo (DOI):** [https://doi.org/10.5281/zenodo.25334971](https://doi.org/10.5281/zenodo.25334971) (`https://zenodo.org/records/25334971`)
- **Kaggle Dataset:** [https://www.kaggle.com/datasets/moersbergerit/moersbergersport-open-sports-datasets-122026](https://www.kaggle.com/datasets/moersbergerit/moersbergersport-open-sports-datasets-122026)
- **Hugging Face Dataset:** [https://huggingface.co/datasets/moersbergerit/moersbergersport-open-data](https://huggingface.co/datasets/moersbergerit/moersbergersport-open-data)

## Kostenlose Embed-Widgets für Vereine & Blogs

Alle zugehörigen Rechner lassen sich werbe- und trackingfrei per `<iframe>` auf Vereins-, Club- und Blogseiten einbinden:
[Übersicht & Einbettungscode auf moersbergersport.de/einbinden/](https://www.moersbergersport.de/einbinden/)

## Lizenz & Quellenangabe

Alle CSV-Dateien in diesem Repository stehen unter **CC BY 4.0** ([Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)).

Beispiel für die Quellenangabe:
> Daten: MoersbergerSport (`https://www.moersbergersport.de/`), Lizenz CC BY 4.0.

## Hinweis

Alle Tabellen und Rechenmodelle dienen als unverbindliche Orientierung. Maßgeblich sind stets die jeweils aktuellen Herstellerfreigaben, Verbandsordnungen und die eigene Beurteilung vor Ort.

Stand: 2026-12-17 · Betreiber: Marvin Mörsberger ([moersbergersport.de](https://www.moersbergersport.de/))
