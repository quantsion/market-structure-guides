# TPO (Time Price Opportunity) et Market Profile : Guide Avancé du Trader

> **Publié par :** [Quantsion](https://quantsion.com/fr/) · **Plateforme :** [Quantsion Terminal](https://quantsion.com/fr/terminal.html)

## Introduction : Qu'est-ce que le TPO (Market Profile) et en quoi diffère-t-il du Volume Profile ?

Développé par J. Peter Steidlmayer pour le Chicago Board of Trade (CBOT) et modernisé par James Dalton, le **Market Profile (Profil de Marché)** organise les données de marché sous forme de blocs alphabétiques **TPO (Time Price Opportunity)** plutôt qu'en simples chandeliers.

Fondé sur la **Théorie des Marchés d'Enchères (Auction Market Theory — AMT)**, le TPO mesure le **temps** passé par le marché sur chaque niveau de prix. Pour comprendre le comportement des capitaux institutionnels, le **TPO** et le **Volume Profile (VP)** forment deux lectures complémentaires :

* **TPO (Analyse par le temps) :** Mesure si le marché accepte un niveau de prix comme juste valeur grâce au temps. Plus le prix séjourne sur un niveau, plus l'acceptation temporelle est forte.
* **Volume Profile (Analyse par le volume) :** Mesure l'échange réel de capitaux (volume traité) sur ce même niveau de prix.
* **Règle de synergie :** Le TPO trace l'histoire du temps et les frontières structurelles, tandis que le Volume Profile confirme l'empreinte du capital et la conviction institutionnelle.

**Changement de paradigme :** Les lettres TPO ne sont pas un indicateur mécanique d'achat/vente ; elles dessinent une carte d'enchère en direct révélant l'équilibre des forces entre les intervenants intrajournaliers et les grands acteurs institutionnels (Other Timeframe — OTF).

---

## Section 1 : Concepts fondamentaux et anatomie du profil TPO

![Anatomie du TPO (Market Profile)](../../assets/tpo-anatomy.svg)

### 1. Briques de base et niveaux clés

* **Blocs TPO (Lettres) :** La journée de marché est découpée en tranches horaires fixes, chacune représentée par une lettre (`A`, `B`, `C`, `D`…). Chaque niveau de prix visité pendant une période reçoit la lettre correspondante. Les séances classiques (comme la `RTH` américaine) utilisent des blocs de **30 minutes**, tandis que sur les marchés ouverts 24/7, des blocs de **60 minutes (1 heure)** sur la session `UTC` complète de 24 heures permettent d'afficher toute la journée en un seul profil continu par lettres.
* **Initial Balance (IB — Équilibre Initial) :** La plage entre le plus haut (`IB High`) et le plus bas (`IB Low`) formée durant la première heure de la session. Elle sert de cadre de référence pour la journée — zone de contrôle des acteurs de court terme — tandis que la cassure de l'IB (et des extensions `IB±½`, `IB±1`) signale l'intervention institutionnelle (OTF).
* **TPO POC (`tPOC` — Time Point of Control) :** Le niveau de prix affichant le plus grand nombre de lettres/blocs TPO sur la session, c'est-à-dire là où le prix a passé le plus de temps. Il représente le centre de gravité temporel du marché.
* **TPO Value Area (VA — Zone de Valeur) :** La plage de prix regroupant environ 70 % des blocs TPO de la session, définissant la zone d'équilibre temporel jugée juste par le marché.
* **TPO VAH et VAL (`tVAH` / `tVAL`) :** Bornes supérieure et inférieure de la Zone de Valeur TPO. Ce ne sont pas des lignes automatiques de retournement, mais des seuils de décision testant l'acceptation hors valeur.

### 2. Structures TPO avancées (Concepts modernes du Market Profile)

* **Single Prints (`SP` — Impressions Uniques) :** Segments verticaux fins composés d'une seule colonne de période. Ils traduisent un passage rapide du prix sous contrôle agressif d'un seul camp. Lors d'un retour, le bord d'entrée des Single Prints agit souvent comme zone de réaction structurelle marquée.
* **Buying Tail et Selling Tail (Queues d'achat et de vente) :** Extrémités allongées en bas (`Buying Tail`) ou en haut (`Selling Tail`) du profil composées d'au moins deux lignes TPO uniques. Elles prouvent un rejet net du prix (`Excess`) et une défense agressive de la contrepartie.
* **Excess vs Poor High / Poor Low (`PH` / `PL`) :**
  * **Excess (Extrémité achevée) :** Présence d'une queue (`Tail`) nette en sommet ou en creux, signalant la fin saine de l'enchère dans cette direction.
  * **Poor High / Poor Low (Extrémité inachevée) :** Absence de queue au sommet ou au creux, avec deux périodes ou plus alignées sur le même prix extrême. Cela signale une enchère inachevée laissant de la liquidité ouverte et une forte probabilité de retest ultérieur (réparation).
* **dPOC (Developing TPO POC) :** Trajectoire en escalier montrant l'évolution du `tPOC` après chaque période clôturée. Elle indique en direct si l'acceptation temporelle reste ancrée ou migre directionnellement.
* **Rotation Factor (`RF` — Facteur de Rotation) :** Score structurel directionnel mesurant si chaque période TPO successive inscrit un plus haut/plus bas supérieur (`+1`) ou inférieur (`-1`) à la période précédente. Un `RF` nettement positif traduit un contrôle acheteur durable dans le temps ; un `RF` fortement négatif traduit un contrôle vendeur.
* **Ledges (Rebords / Plateaux) :** Alignements horizontaux nets au milieu ou sur les bords du profil lorsque plusieurs périodes s'arrêtent sur le même prix. Ils reflètent une concentration d'ordres à court terme ; leur cassure déclenche souvent une accélération rapide.
* **Virgin (Naked) TPO POC et Virgin Value Area :** Niveaux `tPOC` ou `tVAH/tVAL` de séances passées que le prix n'a pas encore revisités — références de liquidité ouvertes et zones de réaction au premier contact.

### 3. Que signifient les profils TPO composites 2 jours et 7 jours et quel est leur intérêt ?

![Profil Composite TPO 7 jours et 2 jours](../../assets/tpo-7d-composite.svg)
*Colonnes TPO quotidiennes des 7 derniers jours clos, fenêtre 2 jours (hier + aujourd'hui) et part temporelle en direct du jour au sein du TPO combiné 7 jours.*

Un profil TPO journalier isolé ne montre que la répartition du temps d'aujourd'hui. Pour lire le contexte avec justesse, il faut **comparer l'acceptation temporelle du jour aux séances précédentes** :

* **À quoi sert le TPO 2 jours (Hier + Aujourd'hui) ?**
  Il réunit la structure TPO clôturée d'hier et les blocs en direct d'aujourd'hui dans un profil combiné, tout en permettant la comparaison quotidienne côte à côte. Il répond immédiatement à la question clé : **« Passons-nous aujourd'hui du temps dans la valeur d'hier (`pVAH–pVAL`), ou construisons-nous un nouvel équilibre temporel à l'extérieur ? »**
  * Lorsque les deux zones de valeur se chevauchent, l'équilibre temporel domine et le `tPOC` combiné 2 jours agit comme aimant principal.
  * Lorsque les blocs en direct s'accumulent au-dessus ou en dessous de la valeur d'hier, la migration de valeur devient visible tôt.
* **À quoi sert le TPO 7 jours (7 derniers jours clos + Aujourd'hui) ?**
  Il filtre les excès d'une seule journée et met en lumière la zone où le marché a réellement passé le plus de temps sur la semaine (`tPOC`, `tVAH`, `tVAL` hebdomadaires). Comme la part de temps en direct d'aujourd'hui est distinguée par sa couleur des 7 jours précédents, le trader sépare immédiatement un retour dans l'équilibre hebdomadaire d'une véritable sortie de structure.

---

## Section 2 : Participants du marché et types de journées (Day Types)

![Types de journées Market Profile](../../assets/tpo-day-types.svg)
*Normal Day, Normal Variation, Trend Day et Double Distribution selon la largeur de l'Initial Balance (IB) et l'extension OTF.*

L'objectif central du TPO est d'identifier tôt dans la session qui détient le contrôle du marché :

* **Participants Day Timeframe (Court terme) :** Interviennent à l'intérieur de la juste valeur (`IB`), vendent près du `tVAH`, achètent près du `tVAL` et maintiennent l'équilibre.
* **Participants Other Timeframe (OTF — Institutionnels / Long terme) :** Jugent la valeur actuelle sous-évaluée ou surévaluée, cassent les bornes de l'`IB` par des ordres d'initiative et lancent les tendances.

| Type de journée (Day Type) | Structure de l'Initial Balance (IB) | Aspect du profil et dynamique | Approche stratégique |
| :--- | :--- | :--- | :--- |
| **Normal Day** | IB très large dès le début. | Le prix reste toute la séance dans cette large IB et forme un profil symétrique en D centré. | Retour vers la moyenne depuis les bords de l'IB (`tVAH`/`tVAL`) vers le `tPOC`. |
| **Normal Variation Day** | IB de largeur modérée. | Plus tard dans la séance, l'OTF intervient, casse l'IB d'un côté et l'étend d'environ 1× sa hauteur. | Suivi de tendance sur repli vers les `Single Prints` ou la borne IB cassée. |
| **Trend Day** | IB très étroite. | Domination unidirectionnelle de l'OTF dès l'ouverture ; chaque période inscrit un nouvel extrême avec de nombreux Single Prints et un profil fin et allongé. | Éviter tout contre-tendance ; accompagner uniquement les replis dans le sens du mouvement. |
| **Double Distribution Trend Day** | IB étroite/modérée avec première zone de valeur. | Impulsion en milieu de journée laissant des Single Prints puis création d'une seconde zone de valeur (forme en B). | Poursuite dans le sens de la cassure depuis le bord des Single Prints centraux. |
| **Neutral Day** | IB étroite ou modérée. | Le prix dépasse à la fois `IB High` et `IB Low` (extension bilatérale) avant de clôturer souvent au milieu ou près d'une extrémité. | Signal d'indécision ou de bascule potentielle ; observer vers quel extrême se fait la clôture. |
| **Non-Trend Day** | IB très étroite et comprimée. | Faible participation (souvent avant FOMC, CPI ou annonces majeures) ; dérive latérale serrée. | Rester en retrait et attendre l'expansion post-publication. |

---

## Section 3 : Types d'ouverture (Opening Types) et indices précoces

Les 30 à 60 premières minutes offrent les indices structurels les plus fiables sur le type de journée en formation :

1. **Open-Drive (OD) :** Le prix quitte l'ouverture de manière agressive dans une seule direction sans jamais revenir tester le prix d'ouverture. Conviction OTF maximale — précède souvent un Trend Day ou un Double Distribution Day.
2. **Open-Test-Drive (OTD) :** Le prix teste d'abord une référence clé (`pVAH`, `pVAL` ou extrême précédent), y est rejeté faute de liquidité, puis accélère vivement dans le sens opposé.
3. **Open-Rejection-Reverse (ORR) :** Le prix pousse dans une direction à l'ouverture, rencontre une queue (`Tail`) d'achat ou de vente marquée, franchit l'ouverture en sens inverse et impose un nouveau contrôle.
4. **Open-Auction (OA) :** Ouverture calme à l'intérieur de la valeur de la veille, avec rotation bilatérale sans urgence — favorable à un Normal Day ou à une journée d'équilibre.

---

## Section 4 : Cadre d'analyse TPO professionnel en 5 étapes

Suivez cette discipline en cinq étapes pour lire une structure TPO :

1. **Position d'ouverture et relation à la valeur :** Évaluez si la séance ouvre à l'intérieur, à l'extérieur ou en gap par rapport à la Zone de Valeur d'hier (`pVAH–pVAL`) ou des 2–7 derniers jours.
   * *Ouverture à l'intérieur :* Privilégiez l'équilibre et les rotations entre bornes de valeur.
   * *Ouverture à l'extérieur :* Le maintien hors valeur lance une tendance ; la réintégration active la **Règle des 80 %**.
2. **Suivi de l'Initial Balance (IB), des extensions et du RF :** Mesurez la hauteur de l'IB au bout de la première heure. Une IB étroite annonce un fort potentiel d'expansion. En cas de cassure, vérifiez s'il s'agit d'un simple débordement ou d'une acceptation soutenue par les extensions `IB±½ / IB±1`, la migration du `dPOC` et un `RF` directionnel.
3. **Cartographie des anomalies structurelles :** Repérez tous les **Poor High / Poor Low (`PH/PL`)**, **Single Prints (`SP`)**, **Ledges** et **Virgin TPO POC**. Le marché tend naturellement à réparer les enchères inachevées et à tester les vides de Single Prints.
4. **Alignement TPO + Volume Profile :** Comparez l'acceptation temporelle (`tPOC`) à la concentration du volume (`vPOC`, `HVN/LVN`). Lorsque `tPOC` et `vPOC` coïncident, le consensus institutionnel est fort. Lorsqu'ils divergent (beaucoup de temps passé en haut mais volume concentré plus bas), le risque de retour rapide augmente.
5. **Exécution et confirmation par le flux d'ordres :** Lorsque le prix atteint un seuil TPO clé, confirmez la réaction en direct dans le flux d'ordres (absorption sur Footprint / Delta ou cassure agressive) avant d'appliquer votre plan de risque.

---

## Section 5 : Scénarios structurels TPO (Playbook) et gestion du risque

### Scénario 1 : La Règle des 80 % (Rotation interne de la Zone de Valeur)

* **Condition de marché :** Ouverture hors de la Zone de Valeur de la veille (au-dessus du `pVAH` ou sous le `pVAL`).
* **Déclencheur :** Le prix réintègre la Zone de Valeur précédente et y passe deux périodes TPO standard consécutives (soit 1 heure complète d'acceptation temporelle en blocs classiques de 30 minutes).
* **Logique statistique :** Selon les observations Market Profile, une fois le prix revenu de l'extérieur avec une acceptation temporelle confirmée à l'intérieur, la rotation jusqu'à la borne opposée (`pVAH → pVAL` ou `pVAL → pVAH`) présente une fréquence élevée.
* **Confirmation et invalidation (logique de stop-loss) :** Évalué après confirmation de l'acceptation temporelle ou sur un léger repli vers la borne de valeur ; l'invalidation se place au-delà de l'extrême extérieur à la zone de valeur.

### Scénario 2 : Retest de Single Prints et poursuite de tendance

* **Condition de marché :** Journée Normal Variation ou Double Distribution Trend ayant laissé des `Single Prints` nets derrière une impulsion forte.
* **Déclencheur :** Les prises de bénéfices ramènent le prix vers le bord d'entrée de la zone de Single Prints.
* **Zone de confirmation :** Au contact du bord des Single Prints, sans réintégration des lettres plus anciennes, rechercher une défense confirmée dans le flux d'ordres.
* **Invalidation (logique de stop-loss) :** Placée derrière le niveau de comblement complet des Single Prints avec retour dans la zone de valeur antérieure.
* **Objectifs structurels :** Sommet/creux du jour et éventuelle extrémité inachevée (`Poor High` / `Poor Low`).

### Scénario 3 : Fausse extension d'IB et retournement confirmé par Tail

* **Condition de marché :** Environnement équilibré de type Normal Day ou Neutral Day.
* **Déclencheur :** Le prix déborde au-dessus d'`IB High` (ou sous `IB Low`) sans tenir dans le temps et laisse une `Selling/Buying Tail` marquée en réintégrant l'IB.
* **Zone de confirmation :** Sur le premier repli après réinstallation dans l'IB, rechercher une confirmation structurelle en sens inverse.
* **Invalidation (logique de stop-loss) :** Placée quelques ticks au-delà de la pointe de la queue de rejet (`Tail`).
* **Objectifs structurels :** Première référence au `tPOC` de la session ; seconde référence sur la borne IB opposée.

### Règles essentielles de gestion du risque et 5 erreurs à éviter

* **Ne jamais placer de stop juste derrière un Poor High / Poor Low :** Les extrémités inachevées attirent fortement la liquidité et provoquent des stop-outs répétés ; mieux vaut attendre une vraie queue de rejet après réparation.
* **Ne pas forcer la Règle des 80 % lors d'une journée tendancielle :** En présence d'un `Open-Drive` porté par l'OTF, jouer la contre-tendance sur de brèves incursions expose à de lourdes pertes.
* **Ne pas négliger la divergence `tPOC` / `vPOC` :** Le `tPOC` reflète le temps le plus long, le `vPOC` le plus fort volume. Quand ils s'écartent, le prix réagit souvent d'abord au `vPOC`.
* **Ne pas figer le type de journée avant la fin de la première heure :** Tirer des conclusions avant la clôture de l'`Initial Balance` mène à un positionnement prématuré.
* **Adapter la durée des blocs au marché :** Les contrats à terme classiques (`ES`, `NQ` et `RTH` US) utilisent des blocs de 30 minutes, tandis que les marchés crypto 24/7 offrent une lecture nettement plus cohérente avec des **blocs de 60 minutes** sur la session `UTC` de 24 h associés aux **profils TPO combinés 2 jours et 7 jours**.

---

## Le TPO (Market Profile) dans Quantsion Terminal

Dans la vue **LEVELS** de [Quantsion Terminal](https://quantsion.com/fr/terminal.html), les profils TPO de session unique (`Session` UTC par lettres et `RTH`) ainsi que les **profils combinés** **2 jours** (hier + aujourd'hui) et **7 jours** (7 derniers jours clos + aujourd'hui) sont suivis en direct avec `tPOC`, `tVAH`, `tVAL`, `Initial Balance (IB)` et extensions `IB±½ / IB±1`, `Buying/Selling Tail`, `Poor High / Poor Low (PH/PL)`, `Single Prints (SP)`, trajectoire `dPOC`, `Rotation Factor (RF)`, position d'ouverture face à `pVAH/pVAL` et forme de profil `P / b / D / Thin`.

> **Avertissement :** Ce guide est fourni uniquement à des fins éducatives et informatives ; il ne constitue ni un conseil en investissement, ni une recommandation d'achat/vente, ni un service de signaux. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/fr/)
