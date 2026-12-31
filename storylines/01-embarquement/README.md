# Embarquement

Premier arc : du quai de la Fosse, à Nantes, au départ depuis l'estuaire de la Loire. Il fixe les ressources de départ et pose les choix qui auront un écho plus tard (cuisinier, artificier, chargement).

## Lieux

Un galion chargé à plein passe mal les bancs de la Loire : on le charge à moitié à Nantes, on finit au mouillage dans l'estuaire (vers Le Pellerin ou Paimbœuf). Nantes compte une colonie de marchands espagnols : la pire ville pour cacher un départ vers le Pérou. Ce qui trahirait la destination se charge donc de nuit, loin des quais.

- **Le quai de la Fosse, à Nantes** (étapes 1 à 4) : en ville, sous les yeux de tous.
- **La descente de la Loire** avec la marée, entre les étapes 4 et 5 : un événement de transition à choix unique (`descente`), qui présente Petit-Louis et frère Côme, et où le capitaine donne son premier ordre depuis le naufrage.
- **Le mouillage dans l'estuaire, de nuit** (étapes 5 à 8) : des barques apportent le reste du chargement, les passagères, et Vernier.

## Personnages propres à l'arc

- **Maître Josse Daubigny**, l'armateur et beau-père du capitaine. Il remet les ordres et laisse entendre qu'il a un agent à bord (voir `notes/personnages.md`).
- **Les passagères** : quelques femmes qui partent rejoindre leurs maris au comptoir (voir `notes/personnages.md`).

## Étapes

1. **Le quai de la Fosse, à l'aube.** Daubigny remet les ordres scellés, signés « d'Aubigny » (position du comptoir, attentes) et sous-entend qu'il a un agent à bord. Premier rappel du passé : le navire « maudit », les regards en coin.
2. **Le recrutement.** La réputation du navire fait fuir les bons marins : peu d'hommes compétents, ou compléter avec la lie du port (repris de justice cédés par le prévôt). Fixe `r.equipage`, pèse sur `r.moral`. Quoi qu'il décide, le prévôt impose Thibaut Vernier, prix de son silence ; il sera livré au mouillage, par une barque, à la nuit.
3. **Le cuisinier** : Piquet ou Goupil.
4. **L'artificier** : Vargas ou Mauduit.
5. **Le chargement, au mouillage, de nuit.** Des barques apportent ce qu'on ne charge pas devant tout Nantes : la poudre, le vin et les outils du comptoir. Cale limitée : vivres de l'équipage contre cargaison du comptoir (poudre, vin, outils, semences). Daubigny a envoyé plus que la cale ne peut contenir : renvoyer des vivres (chargés au quai, dans l'introduction) ou de la cargaison. Fixe `r.cargaison`, réduit `r.vivres` et `r.eau`. Seul choix hors du récit de l'histoire : les trois actions portent un niveau de difficulté ([DIFFICILE], [MOYEN], [FACILE]). Le dilemme reviendra : puiser dans la cargaison quand la faim ou la soif viendra ?
6. **Vernier**, livré par la dernière barque, aux fers. Premier contact avec l'antagoniste : il voit tout de suite la fausse particule de Daubigny, et laisse entendre qu'il sait des choses sur le navire. Le capitaine lui fait ôter ses fers ou les lui laisse.
7. **Les passagères.** Elles arrivent par une barque et montent à bord : Marguerite Lestang, digne, épouse du chef du comptoir ; Jeanne Rivière, jeune, mariée par procuration ; Solange Ozanne, veuve remariée, ironique. Le capitaine les installe près de sa chambre ; l'équipage jase déjà.
8. **Le départ**, le lendemain, avec le vent. Frère Côme bénit le navire ; l'artificier choisi tire le coup de partance ; premier présage ambigu : la sainte repeinte « pleure » une traînée rouge. Si Vernier a gardé ses fers, on les lui ôte en mer. Passe `g.chapitre` à `"atlantique"`.

## Drapeaux `g.` posés

- `g.cuisinier`, `g.artificier` : le candidat choisi.
- `g.chapitre` : posé à `"embarquement"` au premier événement, passé à `"atlantique"` au départ.
- `g.humanite`, `g.influence_vernier` : initialisées ici.
- `g.secrets_decouverts` : initialisée ici (liste vide). Chaque fois que le capitaine apprend en entier le secret d'un personnage, son nom y est ajouté (`"ballu" APPEND TO g.secrets_decouverts`), pour que les fins puissent dire « Vous avez découvert le secret de… ». Un nom par personnage : `"ballu"`, `"come"`, `"petit_louis"`, `"marguerite"`, `"jeanne"`, `"lhuillier"`, `"solange"`. Seulement les aveux entiers : une demi-révélation reste un drapeau `sl.`.

## Drapeaux `sl.`

- `sl.etape` : l'étape en cours (1 à 9), qui enchaîne les événements de l'arc.
- `sl.repris_de_justice` : le capitaine a pris les quinze hommes du prévôt. À lire dans `atlantique` (`s.embarquement.repris_de_justice`) pour leur mal de mer.
- `sl.vernier_aux_fers` : Vernier a gardé ses fers jusqu'à la mer.
