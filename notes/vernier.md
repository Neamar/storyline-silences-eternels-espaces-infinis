# Vernier

Fil d'intrigue : Thibaut Vernier, « l'Avocat », de l'embarquement à son tribunal à la fin de `cote_espagnole`. Voir sa fiche dans `notes/personnages.md`. Ses scènes s'écrivent dans les chapitres (voir `AGENTS.md`).

## Le faux du naufrage

Vers 1590, l'assurance maritime existe (le _Guidon de la mer_, à Rouen). Elle couvre la « fortune de mer », pas la faute du capitaine : la **baraterie de patron** (terme à placer dans le texte). Un navire abandonné par son capitaine n'est pas remboursé.

- Après le naufrage passé, Daubigny a fait rédiger un faux rapport de mer : le navire perdu corps et biens, par fortune de mer, sans faute de personne. **Vernier**, alors clerc de notaire, l'a écrit ; **le capitaine l'a signé**. Ils ne se sont jamais rencontrés : le clerc écrit, le capitaine signe ce que Daubigny lui tend. C'est ce qui lie le capitaine à Daubigny, et la vraie raison pour laquelle l'armateur lui a rendu le commandement.
- Puis le navire a été retrouvé **vide, mais à flot**, ce qui contredit le rapport. Les assureurs ont porté plainte, on est remonté jusqu'au faussaire : Vernier a été condamné pour faux, et s'est tu sur Daubigny.
- Le prévôt l'impose au départ, officiellement comme prix de son silence sur la destination ; en réalité, peut-être à la demande de Daubigny, pour éloigner le faussaire qui sait tout, sur le navire maudit.

Ce que cela explique : Vernier « connaît » le naufrage parce qu'il a lu la vraie déposition pour écrire la fausse, mais n'en connaît que le papier (Lhuillier en sait plus) ; il reconnaît la signature du capitaine, et voit tout de suite la fausse particule de Daubigny. La cause du naufrage n'a pas besoin d'être définie.

Daubigny craint surtout que le capitaine avoue l'abandon : la baraterie éclaterait, et lui avec. C'est ce que Petit-Louis surveille pour lui (voir `storylines/04-cote_espagnole/README.md`).

## La graine : les testaments du scorbut

Le narrateur sait qu'il a signé : le lecteur doit l'apprendre avant le tribunal, sinon le narrateur triche. Au scorbut (`cote_espagnole`), les mourants dictent leurs dernières volontés ; c'est au capitaine de les recevoir, mais « l'Avocat » propose sa plume, et les hommes préfèrent lui dicter. Le capitaine contresigne un testament et reconnaît la main : l'écriture ronde du rapport de mer. Flashback : le cabinet de Daubigny, la plume tendue, « Signez, mon gendre. Fortune de mer. » Le contreseing met la plume dans la main du capitaine : c'est le geste qui déclenche la mémoire. Si le lecteur a vu la liste de `crises/avertissement_liste` : « Je connais cette écriture. Je l'ai vue deux fois. La première, j'ai signé dessous. »

Le flashback ne dit pas tout : le mot **baraterie** reste pour le tribunal, dans la bouche de Vernier.

## Le tribunal

L'apothéose du voyage aller, en plusieurs événements, à la fin de `cote_espagnole`. L'équipage juge Vernier ; Vernier retourne l'accusation : « Je suis un faussaire, oui. Voici l'homme qui a signé mon faux. » Un double procès. Il invoque le serment du gibet (`s.detroit.serment_gibet`) s'il a été prêté.

### Les témoins

Chaque secret obtenu sert ici :

| Témoin      | Secret obtenu                                                                      | Sinon                                                        |
| ----------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Côme        | il a avoué (extrême-onction) : Vernier perd son levier                             | il témoigne pour Vernier, comme au gibet de San Julián       |
| Solange     | la liaison est connue (`liaison_devinee`, `canot`) : la source de Vernier démasquée | la rumeur reste sur le capitaine                             |
| Lhuillier   | il a pardonné : la vérité du canot (« il ne pouvait pas en prendre un de plus »)   | il confirme Vernier                                          |
| Petit-Louis | son carnet et la lettre de Daubigny                                                | —                                                            |
| Ballu       | « choisir qui vit » : il comprend le capitaine                                     | il suit Kerbrat                                              |

### La sentence

Elle se juge contre l'opinion du jury, et l'humanité du capitaine change la façon dont l'équipage la lit : un capitaine humain qui pend, c'est une justice grave ; un capitaine cruel qui pend, « il recommence » ; une grâce d'un capitaine cruel, de la faiblesse.

- `sl.jury` : part de `−g.influence_vernier`, ajusté de ±1 ou 2 par chaque témoin ; avant la sentence, +1 si `g.humanite >= 0`, −1 si elle est très basse (seuils à régler).
- `sl.peine`, posé par l'action : grâce 0, fers jusqu'au comptoir 1, débarquer sur une côte hostile 2, pendre 3.
- Rien n'est grisé ; la suite se choisit par condition :
  - `sl.peine > sl.jury` : trop dur. L'équipage refuse d'exécuter, Vernier est libéré ; selon l'écart, mutinerie (une fin) ou perte d'autorité ;
  - `sl.peine` très en dessous de `sl.jury` : trop doux. Les hommes font justice eux-mêmes (Ballu, Tanguy), le capitaine a laissé lyncher un homme (humanité −) ;
  - sinon, la sentence tient.
- Humanité haute : une option de plus, l'emmener au comptoir comme greffier (un faussaire pour écrire les lettres des morts, lien avec le secret de Marguerite).
- **Le lecteur doit lire la salle avant de choisir** : les murmures, et Kerbrat (« Ils ne vous suivront pas jusque-là. » / « Ils veulent la corde, capitaine. »).

Le moteur accepte une variable à droite (`sl.jury -= g.influence_vernier`) et les opérations conditionnelles : `sl.jury += 2 IF "come" IN g.secrets_decouverts`, tout le calcul dans un même `on_display`.

## Drapeaux

État en `sl.` dans `cote_espagnole` (`sl.jury`, `sl.peine`). Aucun drapeau `g.` prévu.
