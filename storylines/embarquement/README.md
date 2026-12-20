# Embarquement

Premier arc : des quais au départ. Il fixe les ressources de départ et pose les choix qui auront un écho plus tard (cuisinier, artificier, chargement).

## Personnages propres à l'arc

- **Maître Josse Daubigny**, l'armateur et beau-père du capitaine. Il remet les ordres et laisse entendre qu'il a un agent à bord (voir `notes/personnages.md`).
- **Les passagères** : quelques femmes qui partent rejoindre leurs maris au comptoir (voir `notes/personnages.md`).

## Étapes

1. **Les quais, à l'aube.** Daubigny remet les ordres scellés (position du comptoir, attentes) et sous-entend qu'il a un agent à bord. Premier rappel du passé : le navire « maudit », les regards en coin.
2. **Le recrutement.** La réputation du navire fait fuir les bons marins : peu d'hommes compétents, ou compléter avec la lie du port (repris de justice cédés par le prévôt). Fixe `r.equipage`, pèse sur `r.moral`. Quoi qu'il décide, le prévôt impose Thibaut Vernier, prix de son silence.
3. **Le cuisinier** : Piquet ou Goupil.
4. **L'artificier** : Vargas ou Mauduit.
5. **Le chargement.** Cale limitée : vivres de l'équipage contre cargaison du comptoir (poudre, vin, outils, semences). Fixe `r.vivres`, `r.eau` et `r.cargaison`. Le dilemme reviendra : puiser dans la cargaison quand la faim ou la soif viendra ?
6. **Les passagères.** Elles montent à bord : Marguerite Lestang, digne, épouse du chef du comptoir ; Jeanne Rivière, jeune, mariée par procuration ; Solange Ozanne, veuve remariée, ironique. Le capitaine les installe près de sa chambre ; l'équipage jase déjà.
7. **Le départ.** Frère Côme bénit le navire ; premier présage ambigu. Passe `g.chapitre` à `"atlantique"`.

## Drapeaux `g.` posés

- `g.cuisinier`, `g.artificier` : le candidat choisi.
- `g.chapitre` : posé à `"embarquement"` au premier événement, passé à `"atlantique"` au départ.
- `g.humanite`, `g.influence_vernier` : initialisées ici.
