# Volume Profile & Auction Market Theory: Leitfaden für fortgeschrittene Trader

> **Herausgegeben von:** [Quantsion](https://quantsion.com/de/) · **Plattform:** [Quantsion Terminal](https://quantsion.com/de/terminal.html)

## Einleitung: Was ist das Volume Profile und wie unterscheidet es sich von klassischen Indikatoren?

Klassische technische Indikatoren und vertikale Volumenbalken zeigen zwar, wie viel Volumen in einem bestimmten Zeitintervall gehandelt wurde, verraten jedoch nicht, auf welchen konkreten Preisniveaus institutionelles Kapital Positionen aufgebaut oder Preise abgelehnt hat. Das **Volume Profile** ist eine strukturelle Marktanalysemethode, die das Handelsvolumen statt auf der Zeitachse direkt als horizontales Histogramm auf der Preisachse darstellt.

Die theoretische Grundlage bildet die **Auction Market Theory (AMT)**. Finanzmärkte funktionieren als fortlaufende zweiseitige Auktion:

* **Der Preis kündigt Chancen an:** Er bewegt sich abwärts, um Käufer zu finden, und aufwärts, um Verkäufer anzuziehen.
* **Die Zeit reguliert Chancen:** Wie lange der Preis auf einem Niveau verweilt, zeigt, ob der Markt dieses Niveau als fairen Wert akzeptiert.
* **Das Volumen misst den Erfolg der Auktion:** Hohes Volumen auf einem Preisniveau bestätigt echte zweiseitige institutionelle Beteiligung; geringes Volumen zeigt, dass der Preis diesen Bereich schnell durchlaufen und keinen fairen Wert etabliert hat.

**Grundlegender Paradigmenwechsel:** Das Volume Profile ist weder ein mechanisches Kauf-/Verkaufssignal noch eine statische Unterstützungs- oder Widerstandslinie. Es ist eine strukturelle Evidenzkarte, die sichtbar macht, wo die Marktauktion Konsens gefunden hat, wo Preise abgelehnt wurden und wo sich Liquidität konzentriert.

---

## Abschnitt 1: Grundbegriffe und Anatomie des Profils

![Volume Profile Anatomie](../../assets/volume-profile-anatomy.svg)

### 1. Zentrale Niveaus

* **POC (Point of Control):** Das einzelne Preisniveau mit dem höchsten Handelsvolumen im gewählten Zeitraum. Es wirkt als Schwerpunkt des Marktes. In ausgeglichenen (seitwärts gerichteten) Märkten neigt der Preis dazu, zum POC zurückzukehren. Der POC ist kein automatischer Einstiegs- oder Zielpunkt, sondern das Referenzniveau des stärksten Liquiditätskonsenses.
* **Value Area (VA — Wertbereich):** Die Preisspanne, in der rund 70 % des gesamten Handelsvolumens im gewählten Zeitraum (statistisch eine Standardabweichung) umgesetzt wurden. Sie markiert den Bereich, den die Mehrheit der Marktteilnehmer als fairen Wert akzeptiert hat.
* **VAH (Value Area High):** Die obere Grenze der Value Area. Kein automatisches Short-Niveau, sondern eine Entscheidungsschwelle, an der geprüft wird, ob der Markt höhere Preise akzeptiert.
* **VAL (Value Area Low):** Die untere Grenze der Value Area. Kein automatisches Long-Niveau, sondern eine Entscheidungsschwelle, an der geprüft wird, ob der Markt tiefere Preise akzeptiert.

### 2. Volumenknoten (Nodes)

* **HVN (High Volume Node):** Ausbuchtungen im Profil, an denen intensiver zweiseitiger Handel stattgefunden hat. Hier bauen institutionelle Akteure Positionen auf oder ab. Kehrt der Preis zu einem HVN zurück, verlangsamt das beidseitige Interesse häufig das Momentum und begünstigt Konsolidierungen.
* **LVN (Low Volume Node):** Schmale Einbuchtungen zwischen zwei HVNs mit sehr geringem Handelsvolumen. Diese Bereiche hat der Markt rasch durchlaufen, ohne Einigkeit zu erzielen. LVNs wirken wie Korridore mit geringem Widerstand: Sobald der Preis in einen LVN eintritt, beschleunigt er häufig bis zum nächsten HVN.

### 3. Fortgeschrittene Profilstrukturen (Moderne Orderflow-Perspektive)

* **nPOC (Naked / Virgin POC):** Points of Control früherer Sessions, die der Preis in nachfolgenden Sessions noch nicht erneut erreicht hat. Sie bleiben als offene Liquiditätsreferenzen im Marktgedächtnis und lösen beim ersten Test oft deutliche Reaktionen aus.
* **Single Prints:** Dünne Ungleichgewichtskorridore, die entstehen, wenn aggressiver einseitiger Orderflow den Preis schnell verschiebt und kaum Volumen hinterlässt. Bei einem Rücklauf reagiert der Markt häufig scharf am Rand dieser Zone.
* **Abgeschlossene vs. unvollständige Auktion (Finished vs. Unfinished Auction):** Nimmt das Volumen am Ende einer Trendbewegung allmählich ab (Taper), wurde die Auktion sauber abgeschlossen und der Preis abgelehnt. Bildet sich dagegen direkt am Hoch oder Tief ein markanter HVN (Poor High oder Poor Low), liegt dort meist noch unerledigte Liquidität, sodass ein späterer Retest wahrscheinlich ist.
* **Profilformen (P-, b-, D- und B-Profile):**
  * **D-Profil:** Der POC liegt im Zentrum, das Volumen ist symmetrisch verteilt. Signalisiert einen ausgeglichenen Markt ohne klare Richtungsentscheidung.
  * **P-Profil:** Das Volumen ballt sich im oberen Bereich, der untere Teil bleibt dünn. Entsteht häufig durch Short-Covering oder einen starken Kaufimpuls mit neuem Wertaufbau oben.
  * **b-Profil:** Das Volumen ballt sich im unteren Bereich, der obere Teil bleibt dünn. Typisch für Long-Liquidationen oder aggressiven Verkaufsdruck mit neuem Wertaufbau unten.
  * **B-Profil:** Zwei ausgeprägte HVNs mit einem klaren LVN dazwischen im selben Zeitraum. Typisch für starke Trendtage, an denen der Markt einen Wertbereich verlässt und einen zweiten etabliert.

![Volume Profile Formen: D, P, b und B](../../assets/volume-profile-shapes.svg)
*Strukturelle Profilformen: D (Balance), P (oberer Wertaufbau), b (unterer Wertaufbau) und B (Doppelverteilung / Wertverlagerung).*

---

## Abschnitt 2: Profilfenster und mehrtägige Zeithierarchie

Professionelle Trader treffen Entscheidungen nicht anhand eines einzelnen Tagesprofils, sondern lesen den Markt top-down von der mehrtägigen Struktur bis zum Intraday-Entscheidungspunkt:

| Profilfenster | Umfang | Hauptzweck |
| :--- | :--- | :--- |
| **7-Tage-Composite-Profil** | Letzte 7 abgeschlossene Tage + heute (live) | Wöchentliche institutionelle Kostenzonen, zentrale HVN-Cluster und große LVN-Lücken identifizieren. |
| **2-Tage-Composite-Profil** | Gestern + heute (live) | Den gestrigen Wertbereich direkt mit dem heutigen Live-Volumen vergleichen, um Balance oder Wertverlagerung sofort zu erkennen. |
| **Session-Profil (UTC / RTH)** | Einzelner Handelstag (z. B. UTC 00:00–24:00 oder US-RTH) | Fairen Intraday-Wert, Kauf-/Verkaufsvolumen-Verteilung, VAH/VAL/POC-Grenzen und Intraday-Rotationen verfolgen. |
| **Developing Profile** | Laufend aktualisierter POC und VA im Session-Verlauf | In Echtzeit beobachten, ob sich der Wertbereich gerichtet verschiebt (Trendtag) oder stabil bleibt (Seitwärtstag). |

### Was bedeuten 2-Tage- und 7-Tage-Composite-Profile und welchen Nutzen bieten sie?

![7-Tage- und 2-Tage-Composite Volume Profile](../../assets/volume-profile-7d-composite.svg)
*Tagesprofile der letzten 7 abgeschlossenen Tage, das 2-Tage-Fenster (gestern + heute) sowie der heutige Live-Volumenanteil im kombinierten 7-Tage-Profil.*

Ein einzelnes Session-Profil zeigt nur das heutige Geschehen. Um einzuschätzen, ob ein Niveau wirklich Gewicht hat, muss **heute mit den Vortagen verglichen werden**:

* **Welchen Nutzen hat das 2-Tage-Profil (Gestern + Heute)?**
  Es verbindet das abgeschlossene Vortagesprofil mit dem heutigen Live-Handel in einer gemeinsamen Ansicht und ermöglicht den direkten Vergleich Tag für Tag. In Sekunden beantwortet es die Kernfrage: **„Bleibt der Markt heute im gestrigen Wertbereich oder baut er neuen Wert außerhalb auf?“**
  * Überlappen sich beide Wertbereiche, befindet sich der Markt in Balance — Rotationen von den Rändern zurück zum POC stehen im Vordergrund.
  * Bildet das heutige Live-Volumen oberhalb des gestrigen VAH oder unterhalb des gestrigen VAL einen neuen Schwerpunkt, wird eine Wertverlagerung (früher Trend) unmittelbar sichtbar.
* **Welchen Nutzen hat das 7-Tage-Profil (Letzte 7 abgeschlossene Tage + Heute)?**
  Es filtert eintägiges Rauschen heraus und legt die tatsächliche wöchentliche Volumenkarte institutioneller Teilnehmer offen. Da der heutige Live-Volumenanteil getrennt vom 7-Tage-Gesamtvolumen sichtbar ist, lässt sich sofort unterscheiden, ob die heutige Bewegung in die Wochenbalance zurückkehrt oder aus einem zentralen Wochen-HVN ausbricht.
  * Läuft eine starke Intraday-Rallye direkt in ein massives 7-Tage-HVN-Cluster, wird das Risiko einer Ausbruchsfalle frühzeitig erkannt.
  * Tritt der Preis in eine dünne 7-Tage-LVN-Zone ein, ist eine beschleunigte Bewegung bis zum nächsten Wochen-HVN wahrscheinlich.

---

## Abschnitt 3: Marktdynamik — Akzeptanz (Acceptance) und Ablehnung (Rejection)

Die wichtigste Fähigkeit in der Volume-Profile-Analyse besteht darin, das Verhalten des Preises an strukturellen Schlüsselmarken wie VAH oder VAL richtig zu lesen. Dasselbe Niveau kann zwei gegensätzliche Ergebnisse hervorbringen:

### 1. Ablehnung (Rejection)

* Der Preis steigt über den VAH, kann dort jedoch weder Zeit verbringen noch relevantes Volumen aufbauen.
* Im Orderflow versiegt das aggressive Kaufinteresse, passive Verkäufer absorbieren die Bewegung und der Preis fällt unter den VAH in den vorherigen Wertbereich zurück.
* **Ergebnis:** Der Ausbruch ist gescheitert. Höhere Preise wurden abgelehnt; eine Rotation zunächst zum POC und anschließend zur gegenüberliegenden Grenze (VAL) wird wahrscheinlich.

### 2. Akzeptanz (Acceptance)

* Der Preis bricht über den VAH aus und behauptet sich bei Rücksetzern oberhalb dieser Marke.
* Auf dem neuen Preisniveau entsteht reger zweiseitiger Handel, ein neuer HVN bildet sich aus und der Developing POC wandert nach oben.
* **Ergebnis:** Der Markt akzeptiert höhere Preise als fairen Wert. Der frühere VAH wird zur Basis des neuen Wertbereichs und unterstützt eine Fortsetzung Richtung nächstem Makro-HVN oder ungetestetem nPOC.

---

## Abschnitt 4: Der professionelle 5-Schritte-Analyserahmen

Gehen Sie vor jeder Marktbewertung systematisch nach diesen fünf Schritten vor:

1. **Kontext (Context):** Befindet sich der Markt in Balance oder in Imbalance (Trend)? Hat die aktuelle Session innerhalb der Value Area von gestern bzw. der letzten 2–7 Tage, außerhalb oder in einer LVN-Lücke eröffnet? In Balance dominieren Rückkehrstrategien zum POC, in Imbalance Trendfortsetzungen.
2. **Wert (Value):** Wo hat der Markt zuletzt Handel akzeptiert? Lokalisieren Sie die wichtigsten HVN-Cluster und POCs im 7-Tage-, 2-Tage- und Session-Profil.
3. **Standort (Location):** An welcher strukturellen Zone gewinnt die nächste Preisreaktion Bedeutung? Markieren Sie VAH/VAL-Grenzen der Vortage, mehrtägige LVN-Einbuchtungen, ungetestete nPOCs sowie VWAP-Überschneidungen. Vermeiden Sie Aktionen im luftleeren Raum; warten Sie auf Entscheidungszonen.
4. **Reaktion & Orderflow-Bestätigung:** Verlassen Sie sich an einem Niveau niemals auf blinde Limit-Orders. Beobachten Sie Footprint-Chart, Delta, Cumulative Volume Delta (CVD) und das Orderbuch (DOM). Prüfen Sie, ob Absorption, Delta-Divergenz oder aggressive Ungleichgewichte (Imbalance) die Reaktion bestätigen.
5. **Umsetzung & Risikomanagement:** Handeln Sie erst nach bestätigter Reaktion; warten Sie bei unklarer Struktur; lassen Sie Setups ohne Bestätigung aus. Definieren Sie den Invalidierungspunkt immer vorab.

---

## Abschnitt 5: Strukturelle Szenarien (Playbook) und Risikomanagement

### Szenario 1: Gescheiterter Ausbruch & Rückkehr in den Wertbereich (Mean Reversion)

* **Marktbedingung:** Ausgeglichener Markt oder Eröffnung nahe der Value Area des Vortages.
* **Auslöser:** Der Preis überschreitet den VAH (oder unterschreitet den VAL), baut jedoch kein Volumen auf und kehrt in die Value Area zurück.
* **Bestätigungszone:** Beim ersten Rücklauf an die nächstgelegene LVN-Kante des aktuellen Session- oder 2-Tage-Profils nach dem Wiedereintritt wird gegengerichteter aggressiver Orderflow im Footprint und Delta beobachtet.
* **Invalidierung (Stop-Loss-Logik):** Einige Ticks jenseits des gescheiterten Ausbruchshochs/-tiefs oder der Absorptionszone.
* **Strukturelle Zielmarken:** Erste Referenz ist der POC der aktuellen Value Area, zweite Referenz die gegenüberliegende Grenze (VAL nach Ablehnung am VAH).

### Szenario 2: Ungleichgewicht & Wertverlagerung (Trendfortsetzung)

* **Marktbedingung:** Der Preis löst sich mit starkem Impuls von einem HVN und zeigt Akzeptanz oberhalb des VAH (oder unterhalb des VAL).
* **Auslöser:** Die Ausbruchsbewegung hinterlässt eine klare LVN-Zone, in die der Preis anschließend korrigiert.
* **Bestätigungszone:** Erreicht der Preis die LVN-Zone in Einklang mit der VWAP-Richtung, wird nach aggressiver Verteidigung im Orderflow gesucht.
* **Invalidierung (Stop-Loss-Logik):** Außerhalb der direkt hinter dem LVN liegenden vorherigen HVN-Struktur.
* **Strukturelle Zielmarken:** Fortsetzung durch den offenen LVN-Korridor bis zum nächsten mehrtägigen (2T/7T) HVN-Cluster oder einem ungetesteten nPOC.

### Zentrale Risikomanagement-Regeln & 5 häufige Fehler

* **Stop-Platzierung:** Platzieren Sie Stops niemals mitten in einem LVN — diese Zonen werden rasch durchlaufen und führen häufig zu Stop-Sweeps. Invalidierungen gehören hinter einen strukturellen HVN oder ein klares Ablehnungsextrem.
* **Einstiege mitten am POC:** Der POC ist eine Konsens- und Kampfzone, kein Richtungssignal. Einstiege direkt am POC erfordern weite Stops und verschlechtern das Chance-Risiko-Verhältnis.
* **Ausbrüche innerhalb eines HVN jagen:** Innerhalb dichter HVN-Cluster auf dynamische Ausbrüche zu setzen führt zu Seitwärtsrauschen und wiederholten Stop-Outs. HVNs sind typischerweise Zielzonen, LVNs strukturelle Reaktionszonen.
* **Kontext ignorieren:** An einem starken Trendtag blind am VAH gegen den Trend zu handeln gehört zu den teuersten Fehlern. Unterscheiden Sie stets zuerst zwischen Akzeptanz und Ablehnung.
* **Sich allein auf Niveaus verlassen:** Volume-Profile-Niveaus sind nur die Landkarte — erst die Live-Reaktion im Orderflow bestätigt die Entscheidung.

---

## Volume Profile im Quantsion Terminal

In der Ansicht **LEVELS** des [Quantsion Terminal](https://quantsion.com/de/terminal.html) stehen Einzelsessions (`Session` UTC und `RTH`) sowie **kombinierte Profile** über **2 Tage** (gestern + heute) und **7 Tage** (letzte 7 abgeschlossene Tage + heute) live zusammen mit `vPOC`, `vVAH`, `vVAL`, `HVN/LVN`, aggressiver Kauf-/Verkaufsvolumen-Aufteilung und `VWAP` zur Verfügung.

> **Haftungsausschluss:** Dieser Leitfaden dient ausschließlich Bildungs- und Informationszwecken und stellt weder eine Anlageberatung noch Handelsempfehlungen oder Signale dar. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/de/)
