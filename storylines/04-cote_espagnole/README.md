# Côte espagnole

Quatrième arc : remonter la côte du Pérou en évitant la marine espagnole et les postes de garde. Commence avec `g.chapitre == "cote_espagnole"`, le passe à `"comptoir"`. Le sort de Vernier s'y règle.

## Étapes

1. **La route.** Au large (l'eau et les vivres s'épuisent) ou le long de la côte (les postes de garde).
2. **Le scorbut.** Gencives qui saignent, hommes qui tombent. Lhuillier réclame des vivres frais : aiguade risquée près d'une mission ou d'un poste espagnol. Un mourant réclame l'extrême-onction : frère Côme vient trouver le capitaine, et sa réponse décide s'il avoue n'être pas prêtre (voir `notes/come.md`). S'il avoue, Vernier perd son levier juste avant son dénouement.
3. **Les témoins.** Une barque de pêcheurs aperçoit le navire. Les laisser partir (risque d'alerte), les retenir, ou les tuer comme le suggère Vernier. Un des choix les plus durs pour `g.humanite`.
4. **La patrouille espagnole.** Se cacher dans une crique, fuir, ou bluffer sous pavillon espagnol grâce à Kerbrat, s'il a gagné la confiance du capitaine (seulement si `NOT s.atlantique.kerbrat_surveille`, voir `atlantique/kerbrat_carte` et `atlantique/releve`). Le choix de l'artificier compte en cas de combat.
5. **Le dénouement avec Vernier**, selon `g.influence_vernier` :
   - faible : Vernier est démasqué, le capitaine choisit son sort (pendu, débarqué sur une côte hostile, aux fers jusqu'au comptoir) ;
   - moyenne : tentative de mutinerie, écrasée à un prix à définir ;
   - forte : la mutinerie réussit. **C'est une fin** : le capitaine est tué ou abandonné, en écho à son propre crime.
6. **L'arrivée au comptoir**, une crique cachée. Passe `g.chapitre` à `"comptoir"`.

## Fil Petit-Louis

À placer dans l'arc, avant le dénouement de Vernier (étape à fixer) : une scène où le capitaine peut **prendre Petit-Louis sous son aile**, lui apprendre à faire le point, à tenir le journal de bord, à lire (le mousse « ne sait pas lire », dit-il dans `crises/avertissement_liste`). S'il le fait, l'enfant, choyé par l'homme qu'il espionne pour Daubigny, se sent coupable et **livre son secret** (voir `notes/personnages.md`) : la promesse de Daubigny de lui rendre son nom, les fouilles de nuit, peut-être le vin de `atlantique/vol_de_vin`. Ballu, qui le protège, l'apprend à son tour. S'il ne le fait pas, le secret reste entier jusqu'au comptoir ou au retour. Si le capitaine l'a promis à Ballu (`s.detroit.promesse_ballu`, dans `detroit/crise_de_foie`), la scène le rappelle.

## À reprendre de `detroit`

- **Andrés** (`s.detroit.espagnol_recueilli`) : le survivant de Port-Famine, s'il a été recueilli. Il connaît la côte et les Espagnols ; il doit la vie au capitaine, mais ce sont ses compatriotes. À utiliser aux témoins, à la patrouille (le bluff de Kerbrat), ou au dénouement de Vernier.
- **Le serment du gibet** (`s.detroit.serment_gibet`) et **la promesse à Ballu** (`s.detroit.promesse_ballu`) : voir le README de `detroit`.
- **L'ancre de miséricorde** (`s.detroit.ancre_perdue`) : perdue dans `detroit/rafale`. Dans une tempête ou au mouillage forcé, plus de dernier recours.
- **Jeanne** (`s.detroit.mari_de_jeanne_sera_prevenu`, dans `detroit/haut_mal`) : à lire au `comptoir`, quand le capitaine rencontre son mari.
