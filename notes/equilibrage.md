# Équilibrage

Chiffres provisoires, estimés à vue : à vérifier avec `npx storylines chart` une fois les arcs écrits, et à affiner arc par arc.

## Le temps

Le moteur ne connaît pas le temps : chaque étape des arcs principaux a une **durée en jours**, retirée de `r.vivres` et `r.eau` dans son `on_display` (`r.vivres -= 10`, `r.eau -= 10`). Certains choix l'allongent (attendre le vent, réparer, faire escale).

## Pas de hasard

Le moteur ne tire rien au sort. Les « risques » (échouage, alerte, perte du canot…) dépendent de l'état : coque, choix de Kerbrat, artificier, moral, drapeaux. Chaque malheur est la conséquence d'une décision.

## Les défaites

Toutes doivent être atteignables avant le comptoir.

| Défaite            | Déclencheur                                                                                                            | Ce qui y mène                                                                   |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Mutinerie**      | `r.moral <= 0`, ou l'emprise de Vernier à son dénouement (`cote_espagnole`)                                           | punitions, injustices, faim, présages ; faiblesse face à Vernier                |
| **Naufrage**       | `r.coque <= 0`                                                                                                         | forcer le détroit, mauvais chenal, combats, refus de réparer                    |
| **Navire fantôme** | `r.equipage < 15` : plus assez d'hommes pour manœuvrer, le navire dérive (écho à la _Sainte Bénédicte_ retrouvée vide) | scorbut, combats, homme à la mer, pendaisons…                                   |
| **Famine**         | `r.vivres <= 0` : événement d'interruption (poids 100 à 199) répétable                                                     | chaque issue coûte (cargaison, moral, hommes), jusqu'à l'une des fins ci-dessus |
| **Soif**           | `r.eau <= 0` : idem, plus brutal                                                                                       | idem                                                                            |

Famine et soif sont des événements d'interruption (poids 100 à 199) **répétables**, dans la storyline `crises`, sans drapeau de blocage : chaque action redonne des vivres ou de l'eau, ce qui fait sortir de l'événement. S'il n'y en a toujours pas assez à l'étape suivante, l'événement revient. Il n'y a pas d'option « ne rien faire ».

**Famine** :

- entamer la cargaison du comptoir : `r.cargaison -= 15`, vivres +30 (seulement si `r.cargaison >= 15`) ;
- manger le cuir et les rats : vivres +5, moral −10, équipage −1.

**Soif** :

- boire le vin du comptoir : `r.cargaison -= 10`, eau +15, mais ivresse et prise pour Vernier (seulement si `r.cargaison >= 10`) ;
- distiller l'eau de mer dans le chaudron du cuisinier (décrit par della Porta, _Magia naturalis_, 1589), en brûlant cloisons et espars de rechange : eau +10, coque −20 ;
- faire boire de l'eau de mer : eau +5, moral −10.

**Répétabilité** : pas besoin de compteur de temps. Famine et soif sont écrites de façon assez générique pour être relues, et chacune de leurs actions redonne des vivres ou de l'eau : l'événement fait forcément sortir de la situation qui l'a déclenché, donc pas de boucle. Le rythme du reste se règle par les chapitres et les `weight`.

**Scènes en plusieurs événements** : une interruption ne coupe jamais une scène en cours (le jugement, le dîner et son cauchemar, la fête, le négrier, le carénage). Les événements qui doivent suivre directement le précédent prennent un poids de 200 + leur poids habituel, et passent donc devant famine et soif ; l'interruption tombe juste après la scène. Le détail par arc est dans son README.

## Échelles

- **Moral** (0–100, départ 40) : ±5 petit choix, ±15 gros choix, −25 catastrophe (pendaison injuste, faim).
- **Coque** (0–100, départ 100) : −10 rafale, −20 combat, −30 échouage. Réparer (carénage) : +15, coûte 10 jours.
- **Cargaison** (0–100) : part de ce que le comptoir attend. Fixée par le chargement ; chaque prélèvement se paiera au comptoir.
- **Équipage** : −1 à −3 incident, −5 à −8 scorbut ou combat. Minimum pour manœuvrer : 15.
- **`g.humanite`** (départ 0, positive ou négative).
- **`g.influence_vernier`** (départ 0, non bornée) : +1/+2 par faiblesse ou échec, −1/−2 quand le capitaine lui tient tête avec justesse. Les seuils du dénouement (démasqué, mutinerie tentée, mutinerie réussie) se fixeront une fois `detroit` et `cote_espagnole` écrits. Un joueur qui sert toujours Vernier atteint 17 à la fin de `atlantique` ; un joueur qui lui tient toujours tête descend à −5.

**Simulation de `atlantique`** (20 000 parties aux choix tirés au hasard, après le rééquilibrage des cuisiniers ; des tendances, pas les chiffres d'un vrai lecteur) :

|                                   | Piquet | Goupil |
| --------------------------------- | ------ | ------ |
| Arrivent au détroit               | 90 %   | 68 %   |
| … dont passés par la famine       | 94 %   | 64 %   |
| … dont passés par la grève        | 17 %   | 45 %   |
| Vivres à l'entrée du détroit (médiane) | 8 jours | 8 jours |
| Humanité (médiane, 90e centile)   | −7, −3 | −6, −2 |
| Influence de Vernier (médiane, 90e centile, max) | 7, 11, 17 | 7, 11, 17 |

Avec Goupil, on meurt du moral (grève, puis mutinerie) ; avec Piquet, on passe presque toujours par la famine, qui coûte de la cargaison. La famine est devenue l'ordinaire du voyage plutôt qu'une crise : 30 jours de détroit avec 8 jours de vivres. Le choix du chargement ne change presque rien (vivres −4 à 0) : pour en faire un vrai choix de difficulté, il faut creuser l'écart (à −15 / −5 / +10, la famine touche 98 % / 96 % / 88 % des survivants avec Piquet, 84 % / 71 % / 45 % avec Goupil). **Tout changement de chiffre dans `embarquement` ou `atlantique` doit être revérifié.**

**Cible** : un joueur prudent arrive au comptoir exsangue (~20 % de coque, ~20 jours de vivres, moral 20–30). Trois ou quatre mauvais choix tuent. Pas de chemin confortable.

## Embarquement

| Choix                                                          | Effet                                                                             |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Recrutement (toujours)                                         | `r.equipage = 30`                                                                 |
| Partir avec ces 30 hommes compétents                           | moral +10                                                                         |
| Ajouter les 15 repris de justice du prévôt                     | équipage +15, moral −10, Vernier +2                                               |
| Vivres et eau chargés au quai (introduction)                   | vivres +60, eau +60                                                               |
| Chargement : [FACILE] équipage / [MOYEN] équilibré / [DIFFICILE] comptoir | vivres 0 / −2 / −4 ; eau +60 / +40 / +20 ; cargaison 60 / 80 / 100                 |
| Piquet                                                         | moral +15 (et des vols plus tard)                                                 |
| Goupil                                                         | moral −10, vivres +15                                                             |
| Vernier : lui ôter ses fers / les lui garder jusqu'à la mer    | Vernier +1 / humanité −1                                                          |

## Atlantique (~85 jours, 95 avec le carénage)

| Étape                      | Durée | Choix et effets                                                                                                                  |
| -------------------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------- |
| Premiers jours             | 10    | pli : révéler la destination : moral −10, humanité +1, Vernier +1 ; mentir : humanité −1                                         |
| Mal de mer (repris)        | 0     | les faire travailler : moral +5, humanité −1, Vernier −1 ; les laisser : moral −5, vivres −10, humanité +1                               |
| Première soupe             | 0     | Piquet : clé du vin : moral −5 ; trinquer : moral +5, vivres −5 · Goupil : lard : moral +5, vivres −10 ; ses comptes : moral −5  |
| Superstitions              | 0     | laisser la coiffe : moral +5 ; la jeter : moral −10, Vernier +1 ; la faire bénir : moral +3                                      |
| Exercice du canon          | 0     | tirer pour de bon : cargaison −3, moral +10 ; rester à vide : —                                                                  |
| Premier dimanche           | 0     | prier sans messe : moral −5, Vernier −1 ; insister : moral −5 (second prétexte) ; Vernier lit : moral +5, Vernier +1             |
| Test d'autorité            | 10    | fouet : moral −5, humanité −1, Vernier −1 ; cale : moral −10, humanité −2, Vernier +1 ; clémence : moral +5, humanité +1, Vernier +2 · Goupil : main clouée au mât : moral −15, humanité −3, Vernier +1 |
| Canaries (mensonge)        | 0     | avouer : moral −10, humanité +1, Vernier +1 ; montrer la lettre : moral −5, Vernier +2 ; « à vos postes » : moral −15, humanité −1, Vernier +1 |
| Kerbrat                    | 0     | rendre la carte : — ; la garder : — ; l'écarter du commandement : moral −10, humanité −1, Vernier +2                             |
| Poissons volants           | 0     | toujours : vivres +5 ; en plus, la poudre de l'artificier : Mauduit cargaison −3, vivres +15, moral +5 ; Vargas cargaison −8, vivres +15, moral +10 |
| Dîner des officiers        | 0     | aucun effet chiffré ; le secret livré (`g.secret_diner`) sert à Vernier dans `vernier_parle`                                     |
| Pot-au-Noir                | 20    | demi-ration pour tous : eau −30, moral −10 ; ration entière : eau −45, humanité +1 ; rationner les passagères (Kerbrat) : eau −25, moral +5, humanité −1 |
| Poudre humide (Vargas)     | 0     | le laisser faire : coque −10 ; l'interdire : cargaison −10 ; éteindre le foyer : moral −5                                        |
| Eau croupie                | 0     | jeter les tonneaux : eau −25 ; filtrer et boire : moral −5, équipage −1, humanité −2 ; faire bouillir : eau −10, vivres −10, moral −5, coque −5 |
| Vernier parle              | 0     | avouer : moral −10, humanité +1, Vernier −1 ; « un faussaire » : moral −5, humanité −1, Vernier +2 ; aux fers : moral −5, humanité −1, Vernier +3 ; regarder Solange : Vernier −2 ; regarder Lhuillier : Vernier +1 ; regarder Kerbrat (écarté) : moral −5, Vernier +2 |
| La vergue                  | 0     | toujours : coque −5 ; vin du comptoir pour Lhuillier : cargaison −1 ; opérer à jeun : moral −10, équipage −1                     |
| La relève (Kerbrat écarté) | 0     | sans condition : moral +5, Vernier −1 ; sous la surveillance de Ballu : moral −5                                                 |
| Le grain                   | 0     | toujours : moral +5 ; repartir aussitôt : eau +10 ; recueillir la pluie : eau +25, vivres −5                                     |
| Passage de la Ligne        | 10    | autoriser la fête : moral +15 ; l'interdire : moral −10, Vernier +1                                                              |
| Dérapage (fête)            | 0     | monter dans le baquet : Vernier −1 ; refuser : moral −5, Vernier +1 ; payer le gage : cargaison −5, moral +5, Vernier +1 |
| Sauterie (Piquet)          | 0     | toujours : vivres −10 ; tendre son gobelet : moral +5, vivres −5, eau −5 ; retenir sur sa part : moral −5, humanité −1 ; aux fers : moral −5, vivres +5, humanité −1, Vernier +1 |
| Une voile au loin          | 15    | approcher : — ; passer au large : humanité −1, Vernier +1                                                                        |
| Plaidoyer (passé au large) | 0     | virer de bord : vers le négrier ; garder le cap : humanité −1                                                                    |
| Le négrier                 | 0     | abandonner : moral −10, humanité −2 ; piller : vivres +15, eau +10, moral +5, équipage −1, humanité −5, Vernier +1 ; aider : vivres −20, eau −20, moral −5, humanité +3 ; volontaires (repris) : idem, et équipage −2 |
| Le froid                   | 20    | toujours : coque −15 ; caréner : +10 jours, moral +5 ; continuer : —                                                             |
| Carénage                   | 0     | toujours : coque +15 ; envoyer chasser : vivres +10 (et les fumées)                                                              |
| Aiguade                    | 0     | quelques tonneaux : eau +15 ; trois jours : eau +40, vivres −3, équipage −1 ; l'_aguada_ de la carte (carte gardée) : eau +40, vivres −2 |

## Détroit (~30 jours)

| Étape                     | Durée | Choix et effets indicatifs                                                                                                |
| ------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------- |
| Gibet de San Julián       | 5     | moral −5 (présage)                                                                                                        |
| Cap des Vierges           | 5     | attendre : +10 jours ; forcer : coque −20                                                                                 |
| Labyrinthe                | 10    | suivre Kerbrat : Vernier −1 ; sonder : +5 jours, moral −5 ; à droite : échouage coque −30, +5 jours, Vernier +1          |
| Glace                     | 0     | laisser : — ; canot, puis fondre au chaudron : eau +20, coque −5 ; dans les tonneaux : eau +10                            |
| Alambic (Vargas)          | 0     | toujours : coque −10, cargaison −5 ; jeter : — ; Vargas aux fers : moral +5, Vernier +1 ; tous : moral +5, Vernier −1 ; garder : moral +10, cargaison −5 |
| Saint-Elme                | 0     | exorcisme : moral +5, humanité −1 ; Lhuillier : moral −10, humanité +1 ; la porter : moral −5, humanité +1, Vernier +1  |
| Feux sur la rive          | 5     | troquer : cargaison −5, vivres +20, humanité +1 ; fuir : moral −5 ; razzier : vivres +30, équipage −2, humanité −3, Vernier +1 |
| Le canot (les amants)     | 0     | soulever la bâche : — ; s'éloigner : — ; la bordée : moral +5, humanité −1, Vernier +1                                    |
| La rafale                 | 3     | personne : équipage −1, moral −15, humanité −2 ; trois hommes : équipage −4, coque −15, moral −15, Vernier +2, ancre perdue ; soi-même : mauvais bord coque −10, puis aviron : équipage −1, moral −5, humanité −3, ou hisser : équipage −1, coque −15, moral +10, humanité +2, ancre perdue |
| Débouché sur le Pacifique | 2     | —                                                                                                                         |

## Côte espagnole (~32 jours par la côte, ~45 au large)

| Étape                | Durée   | Choix et effets indicatifs                                                                           |
| -------------------- | ------- | ---------------------------------------------------------------------------------------------------- |
| La route             | 15 / 30 | côte : mène aux témoins ; large : +15 jours                                                          |
| Scorbut              | 5       | équipage −5 à −8 ; aiguade : équipage −2 sur les survivants, vivres frais +15, risque d'alerte       |
| Témoins              | 2       | laisser partir : risque d'alerte ; retenir : vivres −5 ; tuer : humanité −−−, Vernier +1             |
| Patrouille espagnole | 5       | se cacher : +5 jours ; fuir : coque −10 ; bluffer (Kerbrat) : — ; combattre : coque −25, équipage −5 |
| Dénouement Vernier   | 3       | selon `g.influence_vernier`                                                                          |
| Arrivée au comptoir  | 2       | —                                                                                                    |
