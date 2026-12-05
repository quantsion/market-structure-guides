# Volume Profile et Théorie des Marchés d'Enchères : Guide Avancé du Trader

> **Publié par :** [Quantsion](https://quantsion.com/fr/) · **Plateforme :** [Quantsion Terminal](https://quantsion.com/fr/terminal.html)

## Introduction : Qu'est-ce que le Volume Profile et en quoi diffère-t-il des indicateurs classiques ?

Les indicateurs techniques traditionnels et les barres de volume verticales indiquent combien de volume a été échangé pendant un intervalle de temps donné, mais ne révèlent pas à quels niveaux de prix précis le capital institutionnel a accumulé des positions ou rejeté le prix. Le **Volume Profile (Profil de Volume)** est une méthode d'analyse structurelle qui projette le volume échangé directement sur l'axe des prix sous forme d'histogramme horizontal plutôt que sur l'axe du temps.

Cette approche repose sur la **Théorie des Marchés d'Enchères (Auction Market Theory — AMT)**. Les marchés financiers fonctionnent comme une enchère bilatérale permanente :

* **Le prix annonce l'opportunité :** Il baisse pour trouver des acheteurs et monte pour attirer des vendeurs.
* **Le temps régule l'opportunité :** La durée passée par le prix sur un niveau indique si le marché accepte ce prix comme juste valeur.
* **Le volume mesure le succès de l'enchère :** Un volume élevé sur un niveau confirme une véritable participation institutionnelle des deux côtés, tandis qu'un faible volume prouve que le prix a traversé la zone rapidement sans consensus.

**Changement de paradigme :** Le Volume Profile n'est ni un signal mécanique d'achat/vente ni une ligne statique de support/résistance. C'est une carte structurelle qui montre où l'enchère a trouvé un équilibre, où le prix a été rejeté et où la liquidité se concentre.

---

## Section 1 : Concepts fondamentaux et anatomie du profil

![Anatomie du Volume Profile](../../assets/volume-profile-anatomy.svg)

### 1. Niveaux clés

* **POC (Point of Control — Point de Contrôle) :** Le niveau de prix unique présentant le plus fort volume échangé sur la période choisie. Il agit comme centre de gravité du marché. Dans un marché équilibré (en range), le prix tend à revenir vers le POC. Ce n'est pas un point d'entrée ou de prise de profit automatique, mais la référence du plus fort consensus de liquidité.
* **Value Area (VA — Zone de Valeur) :** La plage de prix concentrant environ 70 % du volume total échangé sur la période (statistiquement un écart-type). Elle représente la zone jugée équitable par la majorité des intervenants.
* **VAH (Value Area High) :** La borne supérieure de la Zone de Valeur. Ce n'est pas un niveau de vente automatique, mais un seuil de décision où le marché teste l'acceptation de prix plus élevés.
* **VAL (Value Area Low) :** La borne inférieure de la Zone de Valeur. Ce n'est pas un niveau d'achat automatique, mais un seuil de décision où le marché teste l'acceptation de prix plus bas.

### 2. Nœuds de volume (Nodes)

* **HVN (High Volume Node — Nœud à Fort Volume) :** Renflements saillants du profil où d'importants volumes bilatéraux ont été échangés. Ils reflètent les zones d'accumulation ou de distribution institutionnelle. Lorsque le prix revient sur un HVN, l'intérêt des deux camps tend à ralentir le momentum et à favoriser la consolidation.
* **LVN (Low Volume Node — Nœud à Faible Volume) :** Creux étroits entre deux HVN caractérisés par très peu d'échanges. Le marché y a transité rapidement sans consensus. Les LVN jouent le rôle de couloirs à faible résistance : dès que le prix y pénètre, il accélère souvent vers le prochain HVN.

### 3. Structures avancées (Perspective Order Flow moderne)

* **nPOC (Naked / Virgin POC) :** Points de Contrôle de séances antérieures que le prix n'a pas encore revisités. Ils restent inscrits dans la mémoire du marché comme références de liquidité ouvertes et suscitent souvent de fortes réactions au premier contact.
* **Single Prints :** Couloirs de déséquilibre très fins créés lorsqu'un flux d'ordres agressif unidirectionnel déplace rapidement le prix en laissant un volume minimal. Lors d'un retour, le bord de la zone déclenche fréquemment une réaction nette.
* **Enchère terminée vs inachevée (Finished vs. Unfinished Auction) :** Lorsque le volume décroît progressivement à l'extrémité d'un mouvement (taper), l'enchère s'est achevée naturellement par un rejet. À l'inverse, un HVN net au sommet ou au creux (Poor High ou Poor Low) signale une liquidité encore en attente et une forte probabilité de retest ultérieur.
* **Formes de profil (P, b, D et B) :**
  * **Profil en D :** POC centré et distribution symétrique. Indique un marché en équilibre en attente de direction.
  * **Profil en P :** Volume concentré en haut avec une base fine. Reflète souvent des rachats de positions vendeuses (short covering) ou une impulsion acheteuse créant une nouvelle valeur plus haut.
  * **Profil en b :** Volume concentré en bas avec un sommet fin. Reflète souvent des liquidations acheteuses (long liquidation) ou une pression vendeuse établissant une nouvelle valeur plus bas.
  * **Profil en B :** Deux HVN distincts séparés par un LVN marqué sur la même période. Typique des fortes journées tendancielles où le marché quitte une zone de valeur pour en construire une seconde.

![Formes de Volume Profile : D, P, b et B](../../assets/volume-profile-shapes.svg)
*Signatures structurelles : D (équilibre), P (valeur haute), b (valeur basse) et B (double distribution / migration de valeur).*

---

## Section 2 : Fenêtres de profil et hiérarchie temporelle multi-jours

Un trader professionnel ne fonde pas sa lecture sur une seule journée isolée ; il analyse le marché du macro au micro à travers plusieurs fenêtres complémentaires :

| Fenêtre de profil | Périmètre | Objectif principal |
| :--- | :--- | :--- |
| **Profil Composite 7 jours** | 7 derniers jours clos + aujourd'hui (en direct) | Identifier les zones de coût institutionnel hebdomadaires, les HVN majeurs et les grands vides LVN. |
| **Profil Composite 2 jours** | Hier + aujourd'hui (en direct) | Comparer la zone de valeur d'hier au volume en direct d'aujourd'hui pour détecter équilibre ou migration de valeur. |
| **Profil de Séance (UTC / RTH)** | Une seule journée (ex. UTC 00:00–24:00 ou RTH US) | Suivre la juste valeur intrajournalière, l'équilibre achat/vente, les bornes VAH/VAL/POC et les rotations du jour. |
| **Profil en Développement (Developing)** | POC et VA mis à jour en temps réel durant la séance | Suivre en direct si la valeur migre (journée de tendance) ou reste stable (journée d'équilibre). |

### Que signifient les profils composites 2 jours et 7 jours et quel est leur intérêt ?

![Profil Composite Volume Profile 7 jours et 2 jours](../../assets/volume-profile-7d-composite.svg)
*Profils quotidiens des 7 derniers jours clos, fenêtre 2 jours (hier + aujourd'hui) et part de volume en direct du jour au sein du profil combiné 7 jours.*

Un profil journalier isolé ne montre que l'activité du jour. Pour savoir si un niveau compte réellement, il faut **comparer aujourd'hui aux séances précédentes** :

* **À quoi sert le Profil 2 jours (Hier + Aujourd'hui) ?**
  Il combine le profil clôturé d'hier avec l'activité en direct d'aujourd'hui dans une vue unifiée, tout en permettant la comparaison quotidienne côte à côte. En quelques secondes, il répond à la question clé : **« Sommes-nous aujourd'hui confinés dans la valeur d'hier ou en train d'en construire une nouvelle ? »**
  * Si les deux zones de valeur se chevauchent, le marché est en équilibre et les rotations des extrêmes vers le POC dominent.
  * Si le volume en direct d'aujourd'hui s'accumule au-dessus du VAH d'hier ou sous son VAL, la migration de valeur (début de tendance) apparaît immédiatement.
* **À quoi sert le Profil 7 jours (7 derniers jours clos + Aujourd'hui) ?**
  Il élimine le bruit d'une seule séance et révèle la véritable cartographie hebdomadaire du volume institutionnel. Comme la part de volume en direct d'aujourd'hui est distinguée du cumul des 7 jours précédents, le trader différencie immédiatement un retour dans l'équilibre hebdomadaire d'une cassure hors d'un HVN majeur.
  * Si un rallye intrajournalier vigoureux bute directement sur un gros HVN 7 jours, le risque de piège à la cassure est repéré tôt.
  * Si le prix entre dans un vide LVN 7 jours, une accélération vers le prochain HVN hebdomadaire peut être anticipée.

---

## Section 3 : Dynamique de marché — Acceptation vs Rejet

La compétence centrale en Volume Profile consiste à lire le comportement du prix au contact d'un niveau structurel clé (comme VAH ou VAL). Le même seuil peut produire deux issues opposées :

### 1. Scénario de Rejet (Rejection)

* Le prix franchit le VAH mais ne parvient ni à y rester ni à y bâtir du volume significatif.
* Dans le flux d'ordres (Order Flow), les achats agressifs s'essoufflent, les vendeurs passifs absorbent le mouvement et le prix réintègre la Zone de Valeur sous le VAH.
* **Résultat :** La cassure a échoué. Les prix plus élevés sont rejetés et une rotation vers le POC, puis vers la borne opposée (VAL), devient probable.

### 2. Scénario d'Acceptation (Acceptance)

* Le prix dépasse le VAH et se maintient au-dessus lors des replis.
* Un échange bilatéral soutenu s'installe sur les nouveaux niveaux, un nouvel HVN se forme et le Developing POC migre vers le haut.
* **Résultat :** Le marché accepte ces prix plus élevés comme juste valeur. L'ancien VAH devient le socle de la nouvelle zone de valeur, favorisant la poursuite vers le prochain HVN macro ou un nPOC non testé.

---

## Section 4 : Cadre d'analyse professionnel en 5 étapes

Avant toute évaluation de marché, suivez cette hiérarchie en cinq étapes :

1. **Contexte (Context) :** Le marché est-il en équilibre (Balance) ou en déséquilibre/tendance (Imbalance) ? La séance a-t-elle ouvert dans la Zone de Valeur d'hier ou des 2–7 derniers jours, à l'extérieur ou dans un vide LVN ? En équilibre, privilégiez le retour vers le POC ; en déséquilibre, la continuation dans le sens de la cassure.
2. **Valeur (Value) :** Où le marché a-t-il le plus récemment accepté les échanges ? Repérez les principaux HVN et POC sur les profils 7 jours, 2 jours et de séance.
3. **Emplacement (Location) :** Quelle zone structurelle donne du sens à la prochaine interaction ? Cartographiez les bornes VAH/VAL précédentes, les creux LVN multi-jours, les nPOC vierges et les confluences VWAP. Évitez d'agir au milieu du vide ; attendez les zones de décision.
4. **Réaction et confirmation par le flux d'ordres :** N'utilisez jamais d'ordres limites aveugles sur un niveau. Surveillez le graphique Footprint, le Delta, le Cumulative Volume Delta (CVD) et le carnet d'ordres (DOM). Vérifiez si une absorption, une divergence de delta ou un déséquilibre agressif (imbalance) confirme la réaction.
5. **Exécution et gestion du risque :** N'agissez qu'après confirmation ; patientez si la structure reste floue ; abstenez-vous sans réaction. Définissez toujours le point d'invalidation avant toute décision.

---

## Section 5 : Scénarios structurels (Playbook) et gestion du risque

### Scénario 1 : Fausse cassure et retour dans la valeur (Mean Reversion)

* **Condition de marché :** Marché équilibré (en range) ou ouverture près de la Zone de Valeur de la veille.
* **Déclencheur :** Le prix déborde au-dessus du VAH (ou sous le VAL) sans réussir à construire du volume, puis réintègre la Zone de Valeur.
* **Zone de confirmation :** Sur le premier repli vers le bord LVN le plus proche du profil de séance ou 2 jours après la réintégration, observer un flux d'ordres agressif en sens inverse sur le Footprint et le Delta.
* **Invalidation (logique de stop-loss) :** Placée quelques ticks au-delà de la mèche de fausse cassure ou de la zone d'absorption agressive.
* **Objectifs structurels :** Première référence au POC de la Zone de Valeur actuelle ; seconde référence sur la borne opposée (VAL après rejet depuis le VAH).

### Scénario 2 : Déséquilibre et migration de valeur (Continuation de tendance)

* **Condition de marché :** Le prix s'extrait d'un HVN par une impulsion nette et montre une acceptation au-dessus du VAH (ou sous le VAL).
* **Déclencheur :** L'impulsion de cassure laisse un creux LVN bien visible vers lequel le prix effectue un repli.
* **Zone de confirmation :** Lorsque le prix teste le LVN en cohérence avec la direction du VWAP, rechercher une défense agressive acheteuse (ou vendeuse) dans le flux d'ordres.
* **Invalidation (logique de stop-loss) :** Placée à l'extérieur de la structure HVN située juste derrière le LVN.
* **Objectifs structurels :** Poursuite à travers le couloir LVN ouvert jusqu'au prochain HVN multi-jours (2j/7j) ou un nPOC non testé.

### Règles essentielles de gestion du risque et 5 erreurs à éviter

* **Placement du stop :** Ne placez jamais un stop au milieu d'un LVN — ces zones sont balayées rapidement et exposent aux chasses aux stops. Placez l'invalidation derrière un HVN structurel ou une extrémité de rejet nette.
* **Intervenir au milieu du POC :** Le POC est une zone d'équilibre et de bataille, pas un signal directionnel. Entrer en plein POC impose un stop large et dégrade le ratio risque/rendement.
* **Poursuivre des cassures dans un HVN :** Chercher des cassures au cœur d'un HVN dense conduit au bruit latéral et aux stop-outs répétés. Les HVN servent généralement de zones cibles ; les LVN sont des zones de réaction structurelle.
* **Ignorer le contexte :** Vendre aveuglément le VAH lors d'une forte journée tendancielle est l'une des erreurs les plus coûteuses. Distinguez toujours d'abord acceptation et rejet.
* **Se fier uniquement aux niveaux :** Les niveaux du Volume Profile ne sont que la carte ; c'est toujours la réaction en direct du flux d'ordres qui valide la décision.

---

## Le Volume Profile dans Quantsion Terminal

Dans la vue **LEVELS** de [Quantsion Terminal](https://quantsion.com/fr/terminal.html), les profils de volume de session unique (`Session` UTC et `RTH`) ainsi que les **profils combinés** **2 jours** (hier + aujourd'hui) et **7 jours** (7 derniers jours clos + aujourd'hui) sont suivis en direct avec `vPOC`, `vVAH`, `vVAL`, `HVN/LVN`, la répartition volume acheteur/vendeur agressif et le `VWAP`.

> **Avertissement :** Ce guide est fourni uniquement à des fins éducatives et informatives ; il ne constitue ni un conseil en investissement, ni une recommandation d'achat/vente, ni un service de signaux. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/fr/)
