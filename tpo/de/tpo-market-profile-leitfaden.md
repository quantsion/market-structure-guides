# TPO (Time Price Opportunity) & Market Profile: Leitfaden für fortgeschrittene Trader

> **Herausgegeben von:** [Quantsion](https://quantsion.com/de/) · **Plattform:** [Quantsion Terminal](https://quantsion.com/de/terminal.html)

## Einleitung: Was ist TPO (Market Profile) und wie unterscheidet es sich vom Volume Profile?

Das ursprünglich von J. Peter Steidlmayer für die Chicago Board of Trade (CBOT) entwickelte und von James Dalton modernisierte **Market Profile** ordnet Marktdaten statt ausschließlich in Kerzen in sogenannten **TPO-Blöcken (Time Price Opportunity)** aus Buchstaben an.

Auf Grundlage der **Auction Market Theory (AMT)** misst TPO, wie viel **Zeit** der Markt auf einzelnen Preisniveaus verbringt. Um institutionelle Kapitalbewegungen zu verstehen, greifen **TPO** und **Volume Profile (VP)** nahtlos ineinander:

* **TPO (Zeitbasierte Analyse):** Misst anhand des Faktors Zeit, ob der Markt ein Preisniveau als fairen Wert akzeptiert. Je länger der Preis auf einem Niveau bleibt, desto stärker ist die zeitliche Akzeptanz.
* **Volume Profile (Volumenbasierte Analyse):** Misst den tatsächlichen Kapitalumsatz (Handelsvolumen) auf demselben Preisniveau.
* **Synergie-Regel:** TPO erzählt die zeitliche Geschichte und zieht strukturelle Grenzen, während das Volume Profile die reale Spur des Kapitals und die institutionelle Überzeugung bestätigt.

**Grundlegender Paradigmenwechsel:** TPO-Buchstaben sind kein mechanischer Kauf-/Verkaufsindikator, sondern eine Live-Auktionskarte, die das Kräfteverhältnis zwischen kurzfristigen Intraday-Akteuren und institutionellen Großakteuren (Other Timeframe — OTF) sichtbar macht.

---

## Abschnitt 1: Grundbegriffe und Anatomie des TPO-Profils

![TPO (Market Profile) Anatomie](../../assets/tpo-anatomy.svg)

### 1. Zentrale Bausteine und Niveaus

* **TPO-Blöcke (Buchstaben):** Der Handelstag wird in feste Zeitblöcke unterteilt und jeder Block durch einen Buchstaben (`A`, `B`, `C`, `D`…) dargestellt. Berührt der Preis in einer Periode bestimmte Preisstufen, wird dort der jeweilige Buchstabe eingetragen. Klassische Handelszeiten (z. B. US-`RTH`) nutzen **30-Minuten-Blöcke**; in 24/7-Märkten werden für die vollständige 24-Stunden-`UTC`-Session häufig **60-Minuten-Blöcke (1 Stunde)** genutzt, damit der gesamte Tag als durchgehendes Buchstabenprofil abgebildet wird.
* **Initial Balance (IB):** Die Hoch-Tief-Spanne der ersten Handelsstunde nach Session-Eröffnung (`IB High` und `IB Low`). Sie bildet den zentralen Referenzrahmen für den Tag — das Kontrollfeld kurzfristiger Akteure —, während Ausbrüche aus der IB (samt Erweiterungen wie `IB±½` und `IB±1`) institutionelle Aktivität (OTF) signalisieren.
* **TPO POC (`tPOC` — Time Point of Control):** Das Preisniveau mit den meisten TPO-Blöcken im Verlauf der Session, also dort, wo der Preis die längste Zeit verbracht hat. Es bildet den zeitlichen Schwerpunkt des Marktes.
* **TPO Value Area (VA):** Die Preisspanne, in der rund 70 % aller TPO-Blöcke der Session liegen. Sie markiert den zeitlich akzeptierten fairen Wertbereich des Tages.
* **TPO VAH und VAL (`tVAH` / `tVAL`):** Obere und untere Grenze der TPO Value Area. Keine automatischen Umkehrlinien, sondern Entscheidungsschwellen für Akzeptanz oder Ablehnung außerhalb des aktuellen Wertbereichs.

### 2. Fortgeschrittene TPO-Strukturen (Moderne Market-Profile-Konzepte)

* **Single Prints (`SP`):** Schmale vertikale Übergänge aus nur einer einzelnen Periodenspalte. Sie zeigen, dass der Preis diesen Bereich sehr schnell unter aggressiver einseitiger Kontrolle durchlaufen hat. Bei einem Rücklauf wirkt die Anfangskante der Single Prints häufig als deutliche Reaktionsmarke.
* **Buying Tail und Selling Tail:** Ausgeprägte Enden am Tief (`Buying Tail`) oder Hoch (`Selling Tail`) des Profils aus mindestens zwei oder mehr einzelnen TPO-Zeilen. Sie belegen eine entschiedene Preisablehnung (`Excess`) durch die Gegenseite.
* **Excess vs. Poor High / Poor Low (`PH` / `PL`):**
  * **Excess (Abgeschlossenes Extrem):** Ein deutlicher Tail am Hoch oder Tief zeigt eine sauber abgeschlossene Auktion.
  * **Poor High / Poor Low (Unvollständiges Extrem):** Fehlt ein Tail und enden zwei oder mehr Perioden bündig auf demselben Extrempreis, bleibt die Auktion unvollständig. Die dort vermutete Restliquidität erhöht die Wahrscheinlichkeit eines späteren Retests (Repair).
* **dPOC (Developing TPO POC):** Der stufenweise Verlauf des `tPOC` nach jeder abgeschlossenen Periode. Er zeigt live, ob die zeitliche Akzeptanz stabil bleibt oder sich gerichtet verschiebt.
* **Rotation Factor (`RF`):** Eine gerichtete Strukturkennzahl, die zählt, ob aufeinanderfolgende TPO-Perioden höhere Hochs/Tiefs (`+1`) oder tiefere Hochs/Tiefs (`-1`) ausbilden. Ein klar positiver `RF` weist auf anhaltende Käuferkontrolle, ein stark negativer `RF` auf Verkäuferkontrolle hin.
* **Ledges (Kanten / Regale):** Markante horizontale Abschlüsse im Profil, an denen mehrere Perioden exakt auf demselben Preisniveau enden. Sie zeigen kurzfristige Orderbündelungen; ihr Bruch löst oft dynamisches Momentum aus.
* **Virgin (Naked) TPO POC und Virgin Value Area:** `tPOC`- oder `tVAH/tVAL`-Niveaus früherer Sessions, die in den Folgetagen noch nicht wieder angelaufen wurden — offene Liquiditätsreferenzen und markante Erstkontakt-Zonen.

### 3. Was bedeuten 2-Tage- und 7-Tage-Composite-TPO-Profile und welchen Nutzen bieten sie?

![7-Tage- und 2-Tage-Composite TPO Profil](../../assets/tpo-7d-composite.svg)
*Tages-TPO-Spalten der letzten 7 abgeschlossenen Tage, das 2-Tage-Fenster (gestern + heute) und der heutige Live-Zeitanteil im kombinierten 7-Tage-TPO.*

Ein einzelnes Buchstaben-TPO zeigt nur die heutige Zeitverteilung. Für eine verlässliche Einordnung muss **die heutige Zeitakzeptanz mit den Vortagen verglichen werden**:

* **Welchen Nutzen hat das 2-Tage-TPO (Gestern + Heute)?**
  Es verbindet das abgeschlossene TPO von gestern mit den heutigen Live-Blöcken in einem kombinierten Profil und stellt beide Tage als Tages-TPO-Spalten nebeneinander. So beantwortet es sofort: **„Verbringt der Markt heute Zeit innerhalb des gestrigen Wertbereichs (`pVAH–pVAL`) oder baut er außerhalb ein neues Zeitgleichgewicht auf?“**
  * Überlappen sich beide Wertbereiche, herrscht zeitliche Balance und der kombinierte 2-Tage-`tPOC` wirkt als Schwerpunkt.
  * Sammeln sich heutige Live-Blöcke oberhalb oder unterhalb des gestrigen Wertbereichs, wird eine Wertverlagerung früh sichtbar.
* **Welchen Nutzen hat das 7-Tage-TPO (Letzte 7 abgeschlossene Tage + Heute)?**
  Es filtert eintägige Ausschläge heraus und zeigt, in welchem Preisbereich der Markt über die letzte Woche tatsächlich die meiste Zeit verbracht hat (Wochen-`tPOC`, `tVAH`, `tVAL`). Da der heutige Live-Zeitanteil farblich vom 7-Tage-Gesamtprofil getrennt ist, lässt sich sofort unterscheiden, ob die heutige Bewegung in die Wochenbalance zurückkehrt oder aus dem wöchentlichen Zeitbereich ausbricht.

---

## Abschnitt 2: Marktteilnehmer und Tagestypen (Day Types)

![Market Profile Tagestypen](../../assets/tpo-day-types.svg)
*Normal Day, Normal Variation, Trend Day und Double Distribution anhand von Initial-Balance-Breite (IB) und OTF-Erweiterung.*

Das zentrale Ziel der TPO-Analyse besteht darin, früh in der Session zu erkennen, wer die Marktkontrolle hält:

* **Day-Timeframe-Teilnehmer (Kurzfristige Trader):** Handeln innerhalb des fairen Werts (`IB`), verkaufen nahe `tVAH`, kaufen nahe `tVAL` und halten den Markt in Balance.
* **Other-Timeframe-Teilnehmer (OTF — Institutionell / Größerer Zeitrahmen):** Bewerten den aktuellen Wert als zu günstig oder zu teuer, brechen `IB`-Grenzen mit initiativen Orders und treiben Trends an.

| Tagestyp (Day Type) | Initial-Balance-Struktur (IB) | Profilbild & Marktdynamik | Strategischer Ansatz |
| :--- | :--- | :--- | :--- |
| **Normal Day** | Sehr breite IB entsteht früh. | Der Preis bleibt den gesamten Tag in der breiten IB und bildet ein symmetrisches D-Profil um die Mitte. | Mean Reversion von den IB-Rändern (`tVAH`/`tVAL`) zurück zum `tPOC`. |
| **Normal Variation Day** | Mittelgroße IB. | Im Tagesverlauf greift OTF ein, bricht die IB einseitig und dehnt die Spanne etwa um 1× IB aus. | Trendfolge bei Rückläufen in `Single Prints` oder an die gebrochene IB-Kante. |
| **Trend Day** | Sehr enge IB. | Einseitige OTF-Dominanz ab Eröffnung; jede Periode setzt neue Extreme mit zahlreichen Single Prints und langem, schmalem Profil. | Keine Gegenbewegungen handeln; nur Rücksetzer in Trendrichtung begleiten. |
| **Double Distribution Trend Day** | Enge/mittlere IB und erster Wertbereich. | In der Tagesmitte erfolgt ein Impuls mit Single Prints und Aufbau eines zweiten Wertbereichs (B-Struktur). | Trendfortsetzung in Ausbruchsrichtung an der Kante der mittleren Single Prints. |
| **Neutral Day** | Enge oder mittlere IB. | Der Preis bricht sowohl `IB High` als auch `IB Low` (beidseitige Erweiterung), schließt aber oft mittig oder nahe einem Extrem. | Hinweis auf Unsicherheit oder Richtungswechsel; Schlusskurslage beachten. |
| **Non-Trend Day** | Extrem enge, komprimierte IB. | Geringe Beteiligung (oft vor großen Makrodaten wie FOMC oder CPI); enge Seitwärtsbewegung. | Abwarten und erst nach dem Datenimpuls auf Ausbruch achten. |

---

## Abschnitt 3: Eröffnungstypen (Opening Types) und frühe Strukturhinweise

Die ersten 30–60 Minuten liefern die stärksten frühen Hinweise auf den entstehenden Tagestyp:

1. **Open-Drive (OD):** Der Preis löst sich direkt nach Eröffnung aggressiv in eine Richtung und testet den Eröffnungskurs nicht mehr. Stärkste OTF-Initiative — häufig Vorbote eines Trend Day oder Double Distribution Day.
2. **Open-Test-Drive (OTD):** Der Preis testet zunächst eine Schlüsselmarke wie `pVAH`, `pVAL` oder ein Vortagesextrem, findet dort keine Fortsetzung und treibt kräftig in die Gegenrichtung.
3. **Open-Rejection-Reverse (ORR):** Der Preis läuft zunächst in eine Richtung, stößt auf einen ausgeprägten Kauf- oder Verkaufs-`Tail`, dreht über die Eröffnung hinweg und etabliert Kontrolle auf der Gegenseite.
4. **Open-Auction (OA):** Ruhige Eröffnung innerhalb des Vortageswerts mit zweiseitiger Rotation ohne Dringlichkeit — begünstigt Normal Day oder Seitwärtsrotation.

---

## Abschnitt 4: Der professionelle 5-Schritte-TPO-Analyserahmen

Gehen Sie bei der strukturellen TPO-Auswertung in diesen fünf Schritten vor:

1. **Eröffnungslage vs. Vortageswert:** Hat die Session innerhalb, außerhalb oder mit Lücke zur Value Area von gestern (`pVAH–pVAL`) bzw. der letzten 2–7 Tage eröffnet?
   * *Eröffnung innerhalb:* Balance und Rotation zwischen den Wertbereichsgrenzen stehen im Vordergrund.
   * *Eröffnung außerhalb:* Hält der Preis außerhalb, beginnt ein neuer Trend; kehrt er in den Vortageswert zurück, greift die **80-%-Regel**.
2. **Initial Balance (IB), Erweiterungen und RF beobachten:** Messen Sie nach der ersten Stunde die IB-Breite. Eine enge IB deutet auf Ausbruchspotenzial hin. Prüfen Sie bei einem IB-Bruch, ob es sich um einen kurzen Fehlausbruch oder nachhaltige Akzeptanz mit `IB±½ / IB±1`-Erweiterungen, `dPOC`-Wanderung und gerichtetem `RF` handelt.
3. **Strukturelle Anomalien & Ziele kartieren:** Markieren Sie alle **Poor Highs / Poor Lows (`PH/PL`)**, **Single Prints (`SP`)**, **Ledges** und **Virgin TPO POCs**. Märkte neigen dazu, unvollständige Auktionen zu reparieren und Single-Print-Zonen anzulaufen.
4. **TPO + Volume Profile abgleichen:** Vergleichen Sie zeitliche Akzeptanz (`tPOC`) mit der Volumenkonzentration (`vPOC`, `HVN/LVN`). Liegen `tPOC` und `vPOC` übereinander, ist der Konsens besonders stark. Driften beide auseinander (z. B. viel Zeit oben, aber Hauptvolumen unten), steigt das Rückschlagsrisiko.
5. **Umsetzung & Orderflow-Bestätigung:** Erreicht der Preis eine definierte TPO-Entscheidungsmarke, bestätigen Sie die Live-Reaktion im Orderflow (Footprint-/Delta-Absorption oder initiativer Ausbruch), bevor Sie den Risikoplan umsetzen.

---

## Abschnitt 5: Strukturelle TPO-Szenarien (Playbook) und Risikomanagement

### Szenario 1: Die 80-%-Regel (Rotation durch die Value Area)

* **Marktbedingung:** Eröffnung außerhalb der gestrigen Value Area (über `pVAH` oder unter `pVAL`).
* **Auslöser:** Der Preis kehrt in den gestrigen Wertbereich zurück und verbringt zwei aufeinanderfolgende Standard-TPO-Perioden (im klassischen 30-Minuten-Raster eine volle Stunde zeitlicher Akzeptanz) darin.
* **Statistische Logik:** Nach Market-Profile-Beobachtungen rotiert der Preis nach bestätigter zeitlicher Akzeptanz im Wertbereich mit erhöhter Häufigkeit bis zur gegenüberliegenden Grenze (`pVAH → pVAL` oder `pVAL → pVAH`).
* **Bestätigung & Invalidierung (Stop-Loss-Logik):** Auswertung nach abgeschlossener Zeitakzeptanz oder bei kleinem Rücklauf an den Rand der Value Area; Invalidierung außerhalb des letzten Wendepunkts jenseits der Value Area.

### Szenario 2: Single-Print-Retest & Trendfortsetzung

* **Marktbedingung:** Ein Normal Variation oder Double Distribution Trend Day hinterlässt deutliche `Single Prints` nach einem starken Impuls.
* **Auslöser:** Gewinnmitnahmen führen den Preis zurück an die vordere Kante der Single-Print-Zone.
* **Bestätigungszone:** Berührt der Preis den Rand der Single Prints, ohne in den älteren Buchstabenblock zurückzufallen, wird nach Verteidigung im Orderflow gesucht.
* **Invalidierung (Stop-Loss-Logik):** Hinter dem Niveau, auf dem die Single-Print-Lücke vollständig geschlossen und der alte Wertbereich wieder betreten wird.
* **Strukturelle Zielmarken:** Tageshoch/-tief sowie eventuell offene unvollständige Extreme (`Poor High` / `Poor Low`).

### Szenario 3: Gescheiterte IB-Erweiterung & Tail-bestätigte Umkehr

* **Marktbedingung:** Ausgeglichenes Umfeld eines Normal Day oder Neutral Day.
* **Auslöser:** Der Preis überschreitet `IB High` (oder unterschreitet `IB Low`), hält sich dort nicht und kehrt mit einem deutlichen `Selling/Buying Tail` in die IB zurück.
* **Bestätigungszone:** Beim ersten Rücklauf nach dem Wiedereintritt in die IB wird nach gegengerichteter Strukturbestätigung gesucht.
* **Invalidierung (Stop-Loss-Logik):** Einige Ticks außerhalb der Spitze des Ablehnungs-`Tails`.
* **Strukturelle Zielmarken:** Erste Referenz ist der Session-`tPOC`, zweite Referenz die gegenüberliegende IB-Grenze.

### Zentrale Risikomanagement-Regeln & 5 häufige Fehler

* **Keine Stops direkt hinter einem Poor High / Poor Low:** Unvollständige Extreme sind Liquiditätsmagnete und werden häufig abgeräumt. Warten Sie stattdessen auf einen echten Ablehnungs-Tail nach dem Retest.
* **Die 80-%-Regel nicht an starken Trendtagen erzwingen:** Bei klarem `Open-Drive` und einseitigem OTF-Strom führt das Handeln gegen den Trend auf kurze Rücksetzer zu empfindlichen Verlusten.
* **Abweichungen zwischen `tPOC` und `vPOC` nicht übersehen:** `tPOC` zeigt die längste Verweildauer, `vPOC` den höchsten Kapitalumsatz. Liegen beide auseinander, reagiert der Markt oft zuerst am `vPOC`.
* **Kein voreiliges Tagestyp-Urteil vor Ablauf der ersten Stunde:** Bevor die `Initial Balance` abgeschlossen ist, sind Tagestyp-Einordnungen verfrüht.
* **Blockgröße an den Markt anpassen:** Klassische Futures (`ES`, `NQ` und US-`RTH`) arbeiten mit 30-Minuten-Blöcken, während 24/7-Kryptomärkte mit **60-Minuten-Blöcken** in der 24-Stunden-`UTC`-Session sowie **2-Tage- und 7-Tage-Composite-TPO** deutlich konsistentere Strukturen liefern.

---

## TPO (Market Profile) im Quantsion Terminal

In der Ansicht **LEVELS** des [Quantsion Terminal](https://quantsion.com/de/terminal.html) stehen Einzelsessions (`Session` UTC mit Buchstaben-TPO und `RTH`) sowie **kombinierte TPO-Profile** über **2 Tage** (gestern + heute) und **7 Tage** (letzte 7 abgeschlossene Tage + heute) live zusammen mit `tPOC`, `tVAH`, `tVAL`, `Initial Balance (IB)` inkl. `IB±½ / IB±1`-Erweiterungen, `Buying/Selling Tail`, `Poor High / Poor Low (PH/PL)`, `Single Prints (SP)`, `dPOC`-Verlauf, `Rotation Factor (RF)`, `pVAH/pVAL`-Eröffnungslage und `P / b / D / Thin`-Profilform zur Verfügung.

> **Haftungsausschluss:** Dieser Leitfaden dient ausschließlich Bildungs- und Informationszwecken und stellt weder eine Anlageberatung noch Handelsempfehlungen oder Signale dar. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/de/)
