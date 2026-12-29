# Crises

Les interruptions qui ne terminent pas l'histoire : famine et soif, répétables (voir `notes/equilibrage.md`), et la grève, une seule fois. Elles peuvent survenir dans n'importe quel chapitre après l'embarquement : la condition exige `g.chapitre != null`, car `r.vivres` et `r.eau` valent 0 avant l'introduction.

Poids 100 à 199 : elles coupent le chapitre en cours, jamais une scène en plusieurs événements (poids 200+). Chaque action redonne des vivres ou de l'eau, ce qui fait sortir de l'événement ; il revient à l'étape suivante si cela ne suffit pas. Le texte doit donc supporter d'être relu.

Le moral à 0 est pardonné une fois : c'est la grève (`greve`, poids 120). La seconde fois, c'est la mutinerie, une fin : `end/mutinerie`, même condition, poids 100, qui ne peut passer qu'une fois la grève affichée.

## Événements

- **`chat`** (`r.vivres <= 0`, poids 101, une seule fois, juste avant la première famine). Maître Moustache, le chat du bord, a disparu : Petit-Louis l'appelle dans la cale, une odeur de viande grillée à l'avant alors que le potager est éteint, Ballu regarde la mer. Quelqu'un l'a mangé, on ne saura pas qui. Le chat est présenté dans `embarquement/chargement` et rappelé dans `atlantique/premiere_soupe`, `poissons_volants` et `sauterie` (ces deux derniers seulement si `NOT s.crises.chat_mange`).
- **`famine`** (`r.vivres <= 0`, poids 100). Le cuisinier vient annoncer qu'il n'y a plus rien ; Ballu expose les deux issues, et en dit trop sur sa propre disette de mousse (voir son secret dans `notes/personnages.md`). Ouvrir les caisses du comptoir (le blé de semence) ou manger le cuir et les rats.
- **`greve`** (`r.moral <= 0`, poids 120, une seule fois). Les hommes s'assoient sur le tillac et refusent la manœuvre ; Jacquot (ou un gabier, sans les repris de justice) parle, Vernier se tient un pas en retrait. Chaque action fait remonter le moral, et Vernier gagne de l'influence dans tous les cas : céder (vin du comptoir, repos), fouetter le meneur, promettre une part du retour (`sl.part_promise`), ou laisser parler Vernier, qui calme les hommes devant tous.
- **`soif`** (`r.eau <= 0`, poids 110, plus urgente que la faim). Boisseau, le tonnelier (présenté dans `atlantique/eau_croupie`), a sondé les tonneaux : tous sonnent creux. Kerbrat compte les issues sur ses doigts. Le vin du comptoir (l'ivresse, et Vernier qui parle), l'eau de mer distillée par l'artificier dans le chaudron du cuisinier, en brûlant le bois du navire (Vargas cite della Porta, _Magia naturalis_, 1589), ou l'eau de mer bue telle quelle (un novice voit une côte qui n'existe pas).

## La fin : `end/mutinerie`

De nuit, le capitaine est jeté à la cale ; Ballu a résisté, Kerbrat non. Petit-Louis lui descend une tasse d'eau par la grille si `g.humanite > -3` (seuil à régler). Au matin, Vernier le met seul dans le canot (« Vous connaissez le chemin, capitaine »), Solange Ozanne à son bras ; Kerbrat reste à la barre, pour la vie de Ballu. Écho inversé du naufrage passé : cette fois, c'est le capitaine qui regarde partir le navire.

## Drapeaux `sl.`

- `sl.chat_mange` : Maître Moustache a disparu, à la première famine (`chat`). Lu par les chapitres qui mentionnent le chat (`s.crises.chat_mange`).
- `sl.part_promise` : le capitaine a juré aux hommes une part de ce que le navire rapportera du comptoir (`greve`). À réclamer dans `comptoir` ou `retour`.

## Points ouverts

- **La mutinerie après Vernier.** Son sort se règle à la fin de `cote_espagnole`. Si le moral tombe à 0 ensuite (`comptoir`, `retour`), `greve` et `end/mutinerie` le mettent encore en scène : à réécrire pour la suite du voyage (les mutins du comptoir ?).
