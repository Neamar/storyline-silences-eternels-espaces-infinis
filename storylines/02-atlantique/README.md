# Atlantique

Deuxième arc : de la sortie du port à l'approche des côtes patagonnes. Prise en main du navire, installation des personnages, premières crises de ressources. Commence avec `g.chapitre == "atlantique"`.

## Fil conducteur : Vernier

Thibaut Vernier, « l'Avocat » (voir `notes/personnages.md`), est présent dans la plupart des étapes. Il monte peu à peu les hommes contre le capitaine en distillant ce qu'il sait (ou croit savoir) du naufrage passé. L'arc ne règle pas son sort : il reste l'antagoniste de tout le voyage aller, jusqu'à la fin de `cote_espagnole`.

## Étapes

1.  **Les premiers jours.** Au large de Belle-Île, le capitaine ouvre le pli de Daubigny (la position du comptoir, ce qu'on attend de lui). Mal de mer chez les repris de justice (s'ils sont à bord : `s.embarquement.repris_de_justice`), le cuisinier choisi se révèle, frère Côme contre les superstitions des marins. Premier dimanche : il ne dit pas la messe, sous prétexte du roulis (premier indice de son secret, voir `come`). Vernier se fait remarquer.
2.  **Le test d'autorité.** Une bagarre ou un vol de vin. Punir : fouet, cale, ou clémence (`g.humanite`, `r.moral`). Vernier défend le coupable.
    **Le dîner des officiers** (après le test d'autorité, avant le Pot-au-Noir). Le capitaine reçoit à sa table Kerbrat, Lhuillier, frère Côme et les passagères. On y apprend ce qu'elles savent du comptoir (ce que leurs maris leur ont écrit) et la vie de ces hommes. Jeanne demande à Marguerite de lire un passage d'une lettre de son mari : un détail cloche (fait faux, tournure étrangère), et Marguerite se trouble. Graine du secret des lettres (voir `notes/personnages.md`), révélé au comptoir. Au bénédicité, Lhuillier relève une erreur de latin de frère Côme, qui rougit ; le lecteur peut le remarquer, ou non. Le vin aidant, le capitaine livre **forcément** un secret, au choix du lecteur parmi trois (`g.secret_diner`) : - `"naufrage"` : une part du naufrage (« je n'ai pas pu revenir les chercher »). Vernier en fera : « il les a laissés crever, et il recommencera » ; - `"comptoir"` : la nature illégale du comptoir, que les passagères ignorent. Vernier en fera : « on vous mène pendre chez les Espagnols » ; - `"daubigny"` : sa peur pour sa femme et la pression de Daubigny. Vernier en fera : « il nous sacrifiera pour plaire à son beau-père ».

        Vernier n'est pas à table, et pourtant il reprendra ce secret plus tard, devant le capitaine ou devant les hommes : il l'a appris de sa maîtresse (voir les secrets dans `notes/personnages.md`). Le lecteur peut faire le lien, ou non. Pose `g.secret_diner`.

3.  **Le Pot-au-Noir.** Plus de vent pendant des jours, l'eau croupit, les nerfs lâchent : première vraie crise de ressources. Vernier propose de rationner les passagères. **Vernier ressort ici le secret du dîner** (`g.secret_diner`), quand la soif rend les hommes réceptifs : son premier vrai coup, gros gain d'influence si le capitaine répond mal.
4.  **Le passage de la Ligne.** Fête et baptême des novices : soulage le moral, mais dérape facilement (beuverie, passagères à bord). Vernier gagne les hommes. Dans le désordre de la fête, Vernier met la main sur les lettres d'ordination de frère Côme et reconnaît la main d'un faussaire. Il n'en dit rien : il en fera un levier (voir `come`).
    **Kerbrat** (entre deux étapes, de préférence avant le Pot-au-Noir). Le capitaine surprend Kerbrat à parler espagnol, ou trouve dans ses affaires un chapelet ou une lettre en espagnol. Interrogé, il avoue avoir servi sur un navire espagnol (prisonnier ? déserteur ?) et y avoir passé le détroit. Il reste évasif sur le reste. But : semer le doute sur sa loyauté (il fait partie des suspects pour l'agent de Daubigny) et préparer le choix du labyrinthe dans `detroit`. Le traiter en suspect (le mettre aux fers, l'écarter du commandement) dresse Ballu contre le capitaine, qui lui doit la vie. Pose `g.kerbrat_espagnol`.
5.  **Une voile au loin.** Pirate, espagnol, ou navire fantôme ? Fuir, approcher, se cacher. Premier présage fort. Vernier pousse à l'abordage.
6.  **L'approche des côtes patagonnes.** Le froid, une aiguade risquée. Passe `g.chapitre` à `"detroit"`.

## Drapeaux `g.` posés

- `g.chapitre` : passé à `"detroit"` à la fin de l'arc.
- `g.secret_diner` : le secret livré au dîner (`"naufrage"`, `"comptoir"` ou `"daubigny"`), repris plus tard par Vernier.
- `g.kerbrat_espagnol` : le capitaine sait que Kerbrat a servi les Espagnols et passé le détroit.
- `g.influence_vernier` : compteur caché, initialisé à l'embarquement. Monte quand le capitaine paraît faible, injuste ou échoue ; baisse quand il tient tête à Vernier avec justesse. Lu dans tout le voyage aller ; décide du sort de Vernier à la fin de `cote_espagnole`.
