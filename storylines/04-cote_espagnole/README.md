# Côte espagnole

Quatrième arc : remonter la côte du Pérou en évitant la marine espagnole et les postes de garde. Commence avec `g.chapitre == "cote_espagnole"`, le passe à `"comptoir"`. Le sort de Vernier s'y règle.

## Étapes

Un secret entre chaque événement de la route : Côme (scorbut), les témoins, Petit-Louis, la patrouille, Lhuillier, puis le tribunal, où tous servent.

1. **La route** (`01-route`). Le long de la côte, 15 jours, avec le vent et le courant, mais sous les vigies espagnoles ; ou au large, 30 jours, sans personne. Pose `sl.route` (`"cote"` ou `"large"`). Si Andrés est à bord, le capitaine peut le prendre pour guide (`sl.guide_andres`). Lhuillier annonce le scorbut.
2. **Le scorbut.** Gencives qui saignent, hommes qui tombent. Lhuillier réclame des vivres frais : aiguade risquée près d'une mission ou d'un poste espagnol. Deux scènes, dans cet ordre :
   - **Les testaments** (un événement) : le scorbut montré par les dernières volontés que les hommes dictent à Vernier, et le flashback de la signature (voir `notes/vernier.md`). Une scène brève, en mosaïque, qui finit sur un éclair.
   - **L'extrême-onction** : les trois reniements de frère Côme, en trois événements (voir `notes/come.md`). S'il avoue, Vernier perd son levier juste avant son tribunal.

   Pour le rythme : deux registres opposés (une mosaïque de voix et un éclair, puis un huis clos lent, réglé sur le souffle du mourant, du soir à l'aube) ; le mourant de Côme a dicté son testament à Vernier dans la première scène, ce qui amène Vernier « à la porte » ; et le flashback, encore frais, prépare l'aveu du capitaine qui ouvre Côme.
3. **Les témoins** (seulement si `sl.route == "cote"`). Une barque de pêcheurs aperçoit le navire. Les laisser partir (risque d'alerte), les retenir, ou les tuer comme le suggère Vernier. Un des choix les plus durs pour `g.humanite`.
4. **Petit-Louis** : la fouille du sac (voir « Fil Petit-Louis » ci-dessous).
5. **La patrouille espagnole.** Se cacher dans une crique, fuir, ou bluffer sous pavillon espagnol grâce à Kerbrat, s'il a gagné la confiance du capitaine (seulement si `NOT s.atlantique.kerbrat_surveille`, voir `atlantique/kerbrat_carte` et `atlantique/releve`). Le choix de l'artificier compte en cas de combat.
6. **La confrontation avec Lhuillier**, après le scorbut : il a jugé le capitaine, et dit son frère ou le maudit (voir `notes/lhuillier.md`). Son verdict devient son témoignage.
7. **Le tribunal de Vernier**, en plusieurs événements : les témoins, selon les secrets obtenus, puis la sentence, jugée contre l'opinion du jury et lue à travers l'humanité du capitaine. Une sentence trop dure peut mener à la mutinerie, une fin où le capitaine est tué ou abandonné, en écho à son propre crime. Détail dans `notes/vernier.md`.
8. **L'arrivée au comptoir**, une crique cachée. Passe `g.chapitre` à `"comptoir"`.

## Andrés

Andrés guide le navire s'il a été recueilli (`s.detroit.espagnol_recueilli`), mais il reste attaché à sa patrie : s'il en a l'occasion, il désertera pour rejoindre les Espagnols. Il a vu la carte de Daubigny, et la croix du comptoir (`route`).

- **La désertion** (seulement si `sl.route == "cote"` et Andrés à bord) : surpris de nuit, au moment de fuir vers la côte. Le capitaine le laisse partir contre la promesse de ne pas parler d'eux, avec le risque de se tromper (pose `sl.andres_parti`, à lire à la patrouille et au `comptoir`) ; ou lui met un fer au pied pour qu'il reste (humanité −).
- À placer et à préciser à l'écriture.

## Fil Petit-Louis

Étape 4, entre les témoins et la patrouille. Le secret s'obtient par une « mauvaise » action : **fouiller le sac du mousse**, contre la promesse faite à Ballu s'il y en a une (`s.detroit.promesse_ballu`, dans `detroit/crise_de_foie`).

- **Le déclencheur** : le capitaine trouve son coffre fouillé (les ordres ?). Seul le mousse, qui le sert, entre dans la chambre. Fouiller le sac ; l'interroger (il ment bien, rien n'est révélé) ; ou laisser passer.
- **Le sac** : une lettre de Daubigny, non scellée, pliée en seize, lue et relue, avec des mots soulignés d'une main d'enfant (ceux qu'il a dû apprendre pour la lire) : ce qu'il doit surveiller (« S'il parle du canot, note à qui ») et la promesse (« Tu sauras qui était ta mère »). Et **son carnet** de rapports, en orthographe phonétique : « Le capitène a regardé la mer toute la nuit. » Le capitaine lit ses propres actes vus par l'enfant (même procédé de liste que les actes vus par Lhuillier, voir `notes/lhuillier.md`). Preuve qu'il sait lire, qu'il écrit, et de ce que Daubigny craint : que le capitaine avoue le naufrage (voir `notes/vernier.md`).
- **La suite directe** : Petit-Louis revient et trouve le capitaine le carnet à la main. Pas de plaidoyer : « Vous allez le dire à maître Ballu ? » Ouvre le secret de Ballu s'il n'a pas encore éclaté. La promesse de Daubigny reste sans réponse (bâtard de l'armateur, ou mensonge : au lecteur d'imaginer) ; le capitaine peut seulement dire à l'enfant que Daubigny n'en sait probablement rien. Ajoute `"petit_louis"` à `g.secrets_decouverts`. Le carnet et la lettre servent au tribunal.
- Sans fouille, le secret reste entier jusqu'au comptoir.

## À reprendre de `detroit`

- **Andrés** (`s.detroit.espagnol_recueilli`) : le survivant de Port-Famine, s'il a été recueilli. Il connaît la côte et les Espagnols ; il doit la vie au capitaine, mais ce sont ses compatriotes. À utiliser aux témoins, à la patrouille (le bluff de Kerbrat), ou au dénouement de Vernier.
- **Le serment du gibet** (`s.detroit.serment_gibet`) et **la promesse à Ballu** (`s.detroit.promesse_ballu`) : voir le README de `detroit`.
- **L'ancre de miséricorde** (`s.detroit.ancre_perdue`) : perdue dans `detroit/rafale`. Dans une tempête ou au mouillage forcé, plus de dernier recours.
- **Jeanne** (`s.detroit.mari_de_jeanne_sera_prevenu`, dans `detroit/haut_mal`) : à lire au `comptoir`, quand le capitaine rencontre son mari.
