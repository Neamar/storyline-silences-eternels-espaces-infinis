# Atlantique

Deuxième arc : de la sortie du port à l'approche des côtes patagonnes. Prise en main du navire, installation des personnages, premières crises de ressources. Commence avec `g.chapitre == "atlantique"`.

## Fil conducteur : Vernier

Thibaut Vernier, « l'Avocat » (voir `notes/personnages.md`), est présent dans la plupart des étapes. Il monte peu à peu les hommes contre le capitaine en distillant ce qu'il sait (ou croit savoir) du naufrage passé. L'arc ne règle pas son sort : il reste l'antagoniste de tout le voyage aller, jusqu'à la fin de `cote_espagnole`.

## Structure

Un fichier par événement, numéroté dans l'ordre de lecture, enchaînés par `sl.etape` comme dans `embarquement` : chaque événement toujours affiché se déclenche sur `sl.etape == N` et passe l'étape à N+1.

Un événement **conditionnel** (`mal_de_mer`, `canaries`, `galant`, `derapage`…) porte le numéro de l'événement qu'il précède : même étape, plus sa propre condition, `weight: 2`, et il **ne touche pas à `sl.etape`**. Affiché une seule fois, il laisse ensuite la place à l'événement normal de l'étape.

Les scènes en plusieurs événements ne doivent pas être coupées par une interruption (famine, soif…, poids ≥ 100) : leurs suites prennent 200 + leur poids habituel. Le jugement (`jugement` : 201, après `vol_de_vin` ou `bagarre`), le dîner et son cauchemar (`diner_lettre`, `diner_secret`, `cauchemar` : 201), la fête (`derapage` : 202), le négrier (`plaidoyer` 203, `negrier` 202), le carénage (`carenage` : 202, on est à terre).

Chaque étape consomme ses jours de vivres et d'eau (voir `notes/equilibrage.md`) dans l'`on_display` de son premier événement toujours affiché, indiqué ci-dessous.

Les scènes des fils d'intrigue (`notes/come.md`, `notes/lhuillier.md`) s'écrivent ici, à l'étape indiquée par leur note.

## Étapes

### 1. Les premiers jours (10 jours, dans `belle_ile`)

- **`01-belle_ile`.** Au large de Belle-Île, le capitaine ouvre le pli de Daubigny : la position du comptoir, ce qu'on attend de lui. Choix : révéler aux hommes la vraie destination (le Pérou, par le détroit) ou garder le mensonge des Antilles. Vernier s'en servira dans les deux cas : « il vous mène chez les Espagnols » ou « il vous ment ». Pose `sl.destination_revelee`.
- **`02-mal_de_mer`** (seulement si `s.embarquement.repris_de_justice`). Les hommes du prévôt vomissent par-dessus bord ; Ballu sans pitié. Vernier, lui, n'est pas malade, et parle. Première apparition du More, un Morisque de Grenade parmi les repris : il prie à mi-voix dans une langue inconnue ; « Il dit qu'il est chrétien. » Rappelé dans `derapage` (ses lèvres remuent quand on le plonge dans le baquet).
- **`02-premiere_soupe`.** Le cuisinier se révèle : Piquet fait des merveilles et le vin baisse ; Goupil sert une bouillie que les hommes grognent d'avaler.
- **`03-superstitions`.** Frère Côme veut jeter à la mer la coiffe de Le Guen, un vieux gabier né coiffé (« un homme né coiffé ne se noie pas »). Le capitaine tranche : la laisser, la jeter, ou la faire bénir. Le Guen sera l'homme à la mer de la rafale, dans `detroit`.
- **`04-exercice`** (toujours affiché). L'artificier forme les hommes au service des pièces : la vie à bord, et l'artificier choisi enfin à l'écran. Vargas en fait un spectacle (il donne aux couleuvrines des noms de Florentines, cite Tartaglia) ; Mauduit fait répéter les gestes cent fois, et n'entend pas un « Feu ! » crié à sa droite. Sans les repris, trente hommes ne suffisent pas à servir les pièces et tenir la manœuvre. Petit choix : tirer pour de bon (un peu de poudre, du moral) ou rester à vide.
- **`05-premier_dimanche`.** Côme ne dit pas la messe, sous prétexte du roulis (premier indice de son secret, voir `notes/come.md`). Vernier se fait remarquer : il propose de lire l'office lui-même, puisqu'il connaît les répons.

### 2. Le test d'autorité (10 jours, dans `jugement`)

- **`06-vol_de_vin`** (seulement si `g.cuisinier == "piquet"` ; sinon `bagarre`, l'un des deux est toujours affiché). Le vin des hommes disparaît ; Piquet fait un suspect tout trouvé. Si Kerbrat garde la clé du vin (`sl.vin_sous_cle`, posé par `premiere_soupe`), le vin disparaît quand même : ce n'est pas Piquet, et le soupçon retombe sur celui qui tient la clé, juste avant `kerbrat_carte`. Jamais dit : c'est Petit-Louis, dans tous les cas. L'agent de Daubigny fouille méthodiquement tout le navire, la nuit, comme Daubigny le lui a demandé ; ce soir-là, c'est le tour de la soute : dans le noir, il arrache la cannelle du tonneau et s'enfuit. Si la soute est fermée, il a subtilisé la clé de Kerbrat et l'a remise en place (ses doigts habiles sont montrés dans `premiere_soupe`, au jeu des gobelets). Les suspects visibles : Piquet, Kerbrat s'il tient la clé, Lhuillier (monté tout habillé). Hamon dit vrai, le tonneau « coulait tout seul » : il n'a fait que profiter du vin répandu ; il est l'accusé du `jugement`, comme dans `bagarre`.
- **`06-bagarre`** (seulement si `g.cuisinier == "goupil"`). La cuisine est infecte, les rations comptées : deux hommes se battent pour un biscuit.
- **`07-jugement`.** Punir : fouet, cale, ou clémence (`g.humanite`, `r.moral`). Vernier défend le coupable, et mérite enfin son surnom.

### Les Canaries (0 jour, seulement si le capitaine a menti)

- **`08-canaries`** (seulement si `NOT sl.destination_revelee`). Jusqu'aux Canaries, la route des Antilles et celle du détroit sont les mêmes ; là, les navires des Antilles tournent vers l'ouest avec les vents. La _Sainte Bénédicte_ continue vers le sud, et les hommes comprennent. Vernier, qui savait, porte son coup : « il vous ment, et il vous mentira encore ». Gros coût en moral et en influence de Vernier, selon la réponse du capitaine. Les passagères, qui savent où sont leurs maris, ont pu parler avant. Si Goupil est à bord, il a fait ses comptes pour les Antilles (`premiere_soupe`) : il doit réduire les rations sur-le-champ, et les hommes en veulent d'autant plus au capitaine.

### Le dîner des officiers (0 jour)

Le capitaine reçoit à sa table Kerbrat, Lhuillier, frère Côme et les passagères. On y apprend ce qu'elles savent du comptoir (ce que leurs maris leur ont écrit) et la vie de ces hommes.

- **`08-diner_benedicite`.** L'arrivée à table, les questions de Jeanne. Au bénédicité, Lhuillier relève une erreur de latin de frère Côme, qui rougit ; le lecteur peut le remarquer, ou non.
- **`09-diner_lettre`.** Petit-Louis, qui sert à table, laisse échapper qu'il a vu les lettres de Marguerite dans sa cabine : une gaffe d'espion, puisqu'il fouille tout le navire pour Daubigny (jamais dit). Le capitaine, qui ne sait rien du comptoir, lui demande d'en lire une : un détail cloche (fait faux, tournure étrangère), et Marguerite se trouble. Graine du secret des lettres (voir `notes/personnages.md`), révélé au comptoir.
- **`10-diner_secret`.** Le vin aidant, le capitaine livre **forcément** un secret, au choix du lecteur parmi trois (`g.secret_diner`) :
  - `"naufrage"` : une part du naufrage (« je n'ai pas pu revenir les chercher »). Vernier en fera : « il les a laissés crever, et il recommencera » ;
  - `"comptoir"` : la nature illégale du comptoir, que les passagères ignorent. Vernier en fera : « on vous mène pendre chez les Espagnols » ;
  - `"daubigny"` : sa peur pour sa femme et la pression de Daubigny. Vernier en fera : « il nous sacrifiera pour plaire à son beau-père ».

  Vernier n'est pas à table, et pourtant il reprendra ce secret plus tard : il l'a appris de sa maîtresse (voir les secrets dans `notes/personnages.md`). Le lecteur peut faire le lien, ou non.

### Le cauchemar (0 jour)

- **`11-cauchemar`.** La nuit du dîner, ivre et encore remué de s'être livré, le capitaine rêve du naufrage passé : des fragments, sans récit suivi. La tempête, le canot qu'on met à l'eau, la femme enceinte qui s'agrippe à lui, des mains sur le plat-bord du canot, une voix qui crie « Capitaine ! », un visage entrevu dans un éclair qui ressemble à quelqu'un sans qu'il sache à qui (le frère de Lhuillier : graine de la confrontation), et le navire vide qui dérive. Dans le canot surchargé, une main s'accroche au plat-bord, le canot embarque, et il lève la rame : la scène coupe avant le coup. Un lecteur attentif doit comprendre que c'est la survie, pas la cruauté : le canot ne peut pas prendre un homme de plus. Il se réveille avec le goût du sel dans la bouche, et les mains douloureuses comme s'il avait ramé toute la nuit. Plus net si `g.secret_diner == "naufrage"`. Premier souvenir du naufrage passé ; les suivants s'écriront de même, dans les chapitres.

### Kerbrat (0 jour)

- **`12-kerbrat_carte`.** Petit-Louis apporte au capitaine un papier « tombé du coffre du second » : un routier espagnol du détroit, dessiné à la main, annoté en castillan (sondes, noms des chenaux). Anodin sur le moment ; le lecteur qui apprendra que Petit-Louis est l'agent de Daubigny comprendra qu'il fouillait les coffres. Interrogé, Kerbrat avoue avoir servi sur un navire espagnol (prisonnier ? déserteur ?) et y avoir passé le détroit ; il reste évasif sur le reste. But : semer le doute sur sa loyauté (il fait partie des suspects pour l'agent de Daubigny) et préparer le labyrinthe dans `detroit`. Le traiter en suspect (lui retirer ses quarts, jusqu'à `18-releve`) dresse Ballu contre le capitaine, qui lui doit la vie. Pose `sl.carte_confisquee` et `sl.kerbrat_ecarte`.

### Les poissons volants (0 jour)

- **`13-poissons_volants`.** Juste avant le Pot-au-Noir, une éclaircie. La nuit, attirés par les fanaux, des poissons volants s'abattent sur le pont, certains par les sabords ; au matin, les hommes les ramassent en riant, et y voient un présage heureux. Derrière eux, un banc de bonites, trop profond pour les lignes. L'artificier propose d'y employer la poudre du comptoir :
  - **Mauduit** : une charge lestée, jetée au milieu du banc ; l'explosion sourde fait remonter le poisson assommé. « Trois livres de poudre. Deux cents livres de poisson. »
  - **Vargas** : des feux d'artifice tirés au ras de l'eau, pour rabattre le banc vers les filets. Plus beau, les passagères applaudissent ; il cite Biringuccio, et Kerbrat grince.

  Puiser dans la cargaison pour l'ordinaire du bord, ou se contenter des poissons volants : le dilemme de la cargaison en petit, sans la pression de la famine. Deux actions, selon l'artificier : Mauduit est économe (cargaison −3), Vargas coûte plus cher mais remonte davantage le moral (cargaison −8). Donne enfin un rôle à l'artificier.

### 3. Le Pot-au-Noir (20 jours, dans `calme_plat`)

- **`14-calme_plat`.** Plus de vent pendant des jours, la chaleur, les nerfs qui lâchent : première vraie crise de ressources. Rationner. Kerbrat, qui compte l'eau, suggère de rationner les passagères (amer s'il a été écarté par `kerbrat_carte`) ; pour une fois, Vernier n'y est pour rien.
- **`15-poudre_humide`** (seulement si `g.artificier == "vargas"`). L'humidité du Pot-au-Noir a gâté une partie de la poudre. Vargas veut l'étaler au soleil, sur le pont, à quinze pas du foyer du cuisinier. Le laisser faire (une étincelle prend : coque), l'interdire (la poudre est perdue : cargaison), ou le laisser faire en éteignant le foyer (pas de repas chaud : moral). Mauduit, lui, retourne ses barils depuis Nantes : sa poudre est saine, ce que `calme_plat` peut rappeler d'une phrase.
- **`15-eau_croupie`.** Le tonnelier ouvre un tonneau gâté : un fût du voyage du naufrage, marqué au fer, que Daubigny a fait remplir à nouveau par économie, mal rincé. Les hommes parlent de « l'eau des morts ». Le jeter (eau), le filtrer et le boire (un novice meurt du flux), ou le faire bouillir, comme le conseille Mauduit s'il est à bord (eau et vivres, le potager ne cuit plus rien d'autre). La marque est l'ancre couronnée du cachet de Daubigny (`belle_ile`), sans que personne le dise.
- **`16-vernier_parle`.** **Vernier ressort le secret du dîner** (`g.secret_diner`), quand la soif rend les hommes réceptifs : son premier vrai coup, gros gain d'influence si le capitaine répond mal. Il cite mot pour mot la phrase du capitaine : c'est ce qui fait comprendre au capitaine que la fuite vient de la table.
  - **Les réponses parlées**, communes aux trois secrets (le texte varie selon `g.secret_diner`) : avouer, nier (« un faussaire »), ou mettre Vernier aux fers, qui en fait un martyr.
  - **La remontée possible.** Parmi les réponses du capitaine, des actions muettes : **[Regarder Solange Ozanne]** et **[Regarder Lhuillier]**, les deux seuls présents quand le capitaine a parlé (Lhuillier somnolait dans son fauteuil : fausse piste), et **[Regarder Kerbrat]** s'il a été écarté (`sl.kerbrat_ecarte`) : il était à la barre, au-dessus de la chambre. Même procédé que **[Regarder Kerbrat]** au `diner_lettre`.
  - **Solange** : sur la dunette, elle baisse les yeux, et Vernier le voit. Il comprend que le capitaine sait, perd le fil, finit plus vite qu'il ne voulait ; les hommes sentent qu'il a reculé. Grosse baisse d'influence (−2). Rien n'est dit : seuls le capitaine, Vernier et le lecteur comprennent. Récompense le lecteur qui a relevé les indices (le regard de Solange au premier dimanche et aux Canaries, son pas qui dépasse sa cabine). Pose `sl.liaison_devinee`, lu au dénouement de Vernier dans `cote_espagnole`.
  - **Lhuillier** : il lève son gobelet, surpris. Vernier suit le regard du capitaine, et sourit : « C'est le chirurgien que vous soupçonnez, capitaine ? Il dormait. » Rires, influence +1 : le capitaine est ridiculisé. Si le secret est `"naufrage"`, Lhuillier l'a vraiment entendu : il ne rit pas, et son regard laisse deviner qu'il en sait plus (graine de la confrontation sur son frère, voir `notes/lhuillier.md`).
  - **Kerbrat** (seulement si `sl.kerbrat_ecarte`) : « J'étais à la barre, capitaine. » Vernier enfonce le clou, Ballu va se placer à côté de Kerbrat. Influence +2, moral −5.
- **`17-vergue`** (toujours affiché). Au premier souffle après le calme, une drisse cuite par le soleil casse : la grand-vergue tombe, fend le plat-bord (coque −5) et broie la jambe de Hamon (l'accusé du `jugement`). Il faut amputer ; tiré du sommeil, Lhuillier a les mains qui tremblent du manque, et le capitaine le voit : découverte de l'alcool (voir `notes/lhuillier.md`). Lui donner le vin du comptoir (cargaison −1 ; Hamon vit, et n'a rien bu, lui ; si `sl.punition_hamon == "cale"`, Lhuillier lui a rendu son souffle pour la deuxième fois) ou le faire opérer à jeun (Hamon meurt : moral −10, équipage −1).
- **`18-galant`** (seulement si `sl.passageres_rationnees`, `weight: 3`). De nuit, le capitaine voit Vernier porter sa ration d'eau, intacte, à Solange Ozanne, qui boit sans le regarder ; leurs doigts restent un instant sur la tasse. Narratif seulement, sans chiffres : laisser faire, ou renvoyer Vernier à l'avant (« Je rendais à madame ce que le capitaine lui a pris »). Placé après `vernier_parle` pour ne pas lui souffler la réponse, et avant la pluie de `grain`, pour que le geste coûte.
- **`18-releve`** (seulement si `sl.kerbrat_ecarte`). Le premier grain frappe de nuit ; le capitaine, qui tient la route seul depuis la carte, est épuisé. Kerbrat est à la barre avant qu'on l'appelle, donne les bons ordres, Ballu les répète, le navire tient. Au matin, tout l'équipage a vu qui l'a sauvé : le capitaine doit le rétablir, il ne choisit que la manière.
  - « Reprenez votre quart, maître Kerbrat. » : sans condition ; Kerbrat répond comme si rien ne s'était passé, Ballu se détend. Petit gain de moral, petite baisse de l'influence de Vernier.
  - « Reprenez votre quart. Ballu sera à vos côtés. » : la surveillance double ; Ballu fait le geôlier de l'homme qui lui a sauvé la vie, et tous deux le vivent comme une insulte. Petite perte de moral ; pose `sl.kerbrat_surveille`.

  Ensuite, Kerbrat commande toujours : les arcs suivants ne lisent plus que `sl.carte_confisquee` (qui a la carte au labyrinthe), `sl.kerbrat_ecarte` (le souvenir de l'humiliation) et `sl.kerbrat_surveille` (le bluff de `cote_espagnole` demande une confiance qui n'a pas été donnée).
- **`18-grain`.** La pluie, enfin : de l'eau recueillie dans les voiles, et le vent revient.

### 4. Le passage de la Ligne (10 jours, dans `ligne`)

- **`19-ligne`.** Fête et baptême des novices : l'autoriser soulage le moral, l'interdire profite à Vernier.
- **`20-derapage`** (seulement si la fête a lieu). Beuverie, passagères à bord. Vernier gagne les hommes. Dans le désordre, il met la main sur les lettres d'ordination de frère Côme et reconnaît la main d'un faussaire (si la fête est interdite, il les trouve la nuit de la Ligne, sans indice dans `ligne` : il le dit lui-même dans `chantage`).
- **`20-chantage`.** Vernier fait chanter Côme plutôt que de le dénoncer (voir `notes/come.md`). Toujours affiché : le chantage a lieu dans toutes les parties, sans drapeau.

### 5. Une voile au loin (15 jours, dans `voile`)

- **`21-sauterie`** (seulement si `g.cuisinier == "piquet"`). Le prix du bon cuisinier : pour la Saint-Anselme, sa fête, qu'il célèbre « à l'envers » puisqu'on a passé la Ligne, Piquet fait rôtir sans permission le dernier cochon, gardé pour le détroit (vivres −10). Le capitaine le découvre dans l'assiette que lui apporte Petit-Louis. Lhuillier trinque avec Piquet (voir `notes/lhuillier.md`). Piquet nie le vol du vin : « Le vin, jamais ! », ce qui protège le secret de Petit-Louis. Juste avant le négrier, où ces vivres manqueront. Trinquer (moral +5, vivres −5, eau −5), retenir sur sa part (moral −5, la phrase de Daubigny), ou aux fers pour la nuit en faisant saler le reste (moral −5, vivres +5, humanité −1, Vernier +1).
- **`21-voile`.** Une voile, puis l'odeur, sous le vent : un négrier portugais venu de Guinée (depuis 1580, le roi d'Espagne est aussi roi de Portugal) qui dérive, voiles en lambeaux, personne à la barre. Le lecteur pense d'abord au navire fantôme. Le navire est clairement en perdition : passer au large, c'est abandonner des hommes à une mort lente. Approcher pose `sl.negrier_aborde` ; passer au large mène à `plaidoyer`.
- **`22-plaidoyer`** (seulement si l'on est passé au large). Lhuillier et Jeanne montent à la dunette plaider pour le négrier, encore en vue. Jeanne pense au mari qui l'attend ; Lhuillier glisse « Quelque part, des gens attendent ces hommes… Ne pas savoir », pierre d'attente pour son frère. Virer de bord pose `sl.negrier_aborde` et mène à `negrier` ; garder le cap coûte encore 1 d'humanité (2 en tout, comme passer au large d'emblée).
- **`22-negrier`** (seulement si `sl.negrier_aborde`). Les captifs ont tué leurs geôliers et pris le navire, mais ne savent pas naviguer, n'ont presque plus d'eau, et ne laissent monter personne. L'un d'eux parle un peu portugais : Kerbrat traduit. Beaucoup sont musulmans (Mandingues, Peuls) : si les repris sont à bord, le More leur parle en arabe, et c'est la foi partagée qui fonde la confiance ; baptisé de force lui aussi, il est l'un des deux volontaires, avec un anonyme. Le capitaine ne lui demande pas son nom. Vernier : « Ils ont égorgé leur équipage. Ils égorgeront le nôtre. » Les abandonner, piller leurs maigres réserves, ou leur donner vivres, eau et une route vers le Brésil, pour un résultat incertain mais porteur d'espoir. Avec les repris de justice, deux volontaires partent mener le navire (équipage −2) : guides ou traîtres, on ne le saura jamais.

### 6. L'approche des côtes patagonnes (20 jours, dans `froid`)

- **`22-froid`.** Le froid tombe en une nuit. Les tarets des mers chaudes ont mangé le doublage (coque −15), l'herbe traîne sous la carène, les pompes ne s'arrêtent plus. Kerbrat connaît une baie, sans nom, pour caréner (dix jours de vivres et d'eau en plus) ; Ballu objecte l'hiver qui vient. Caréner pose `sl.carenage`.
- **`23-carenage`** (seulement si `sl.carenage`). Coque +15. Dix jours à terre, la _Sainte Bénédicte_ couchée sur le flanc. Le Guen voit des troupeaux, et la trace d'un pied nu deux fois long comme le sien (les géants de Pigafetta, jamais confirmés). Repartir aussitôt, ou envoyer chasser : vivres +10, mais les chasseurs reviennent les tonneaux vides, après avoir vu trois fumées sur les collines (`sl.fumees_vues`).
- **`23-aiguade`.** La côte patagonne est aride (historique) : l'aiguade ne remet pas l'eau au plein, et plus on en prend, plus on risque les hommes, si bien que les choix passés pèsent encore. Synthèse des fils secondaires de l'arc : les fumées (`sl.fumees_vues`), les tonneaux partis avec le négrier (`sl.tonneaux_donnes`, posé par l'aide dans `negrier`), les passagères qui boivent enfin leur soûl (`sl.passageres_rationnees`), et la carte de Kerbrat s'il l'a gardée (`NOT sl.carte_confisquee`) : une _aguada_ espagnole, sûre, au pied d'une croix et de trois tombes. Quelques tonneaux (eau +15) ; trois jours pour tout remplir (eau +40, un novice disparaît vers les dunes) ; l'_aguada_ de la carte (eau +40, deux jours de plus). Passe `g.chapitre` à `"detroit"`.

## Drapeaux `g.` posés

- `g.chapitre` : passé à `"detroit"` à la fin de l'arc.
- `g.secret_diner` : le secret livré au dîner (`"naufrage"`, `"comptoir"` ou `"daubigny"`), repris plus tard par Vernier.
- `g.influence_vernier` : compteur caché, initialisé à l'embarquement. Monte quand le capitaine paraît faible, injuste ou échoue ; baisse quand il tient tête à Vernier avec justesse. Lu dans tout le voyage aller ; décide du sort de Vernier à la fin de `cote_espagnole`.

## Drapeaux `sl.`

- `sl.etape` : l'étape en cours, qui enchaîne les événements de l'arc.
- `sl.destination_revelee` : le capitaine a dit aux hommes où l'on va vraiment. Sinon, ils le découvrent aux Canaries (`canaries`).
- `sl.coiffe_jetee` : le capitaine a jeté à la mer la coiffe de Le Guen (`superstitions`). Lu par `detroit` à la rafale, où Le Guen tombe à la mer.
- `sl.vin_sous_cle` : Kerbrat garde la clé du vin (`premiere_soupe`, avec Piquet). Lu par `vol_de_vin`.
- `sl.lard_jeudi` : le capitaine a accordé du lard le jeudi (`premiere_soupe`, avec Goupil). Lu par `bagarre`.
- `sl.punition_hamon` : la punition choisie au `jugement` : `"fouet"`, `"cale"`, `"clemence"` ou `"main"` (main clouée au mât, avec Goupil seulement). Lu par `diner_benedicite`.
- `sl.liaison_devinee` : le capitaine a compris, d'un regard, que Solange renseigne Vernier (`vernier_parle`). Lu au dénouement de Vernier (`s.atlantique.liaison_devinee`).
- `sl.kerbrat_soupconne` : le capitaine a regardé Kerbrat comme le traître, devant l'équipage (`vernier_parle`). Lu par `releve`.
- `sl.carte_confisquee` : le capitaine a gardé le routier espagnol de Kerbrat (`kerbrat_carte`). À lire au labyrinthe dans `detroit`.
- `sl.kerbrat_ecarte` : le capitaine a retiré à Kerbrat ses quarts (`kerbrat_carte`), jusqu'à `releve` ; Ballu lui en veut. À lire dans `detroit` et `cote_espagnole` (`s.atlantique.kerbrat_ecarte`).
- `sl.kerbrat_surveille` : rétabli sous la surveillance de Ballu (`releve`). Lu par `cote_espagnole` pour le bluff.
- `sl.passageres_rationnees` : le capitaine a rationné l'eau des passagères, sur la suggestion de Kerbrat (`calme_plat`). Lhuillier a protesté pour Jeanne : de quoi déclencher sa première crise.
- `sl.fete_ligne` : le capitaine a autorisé le baptême de la Ligne (`ligne`). Déclenche `derapage`.
- `sl.negrier_aborde` : le capitaine s'est approché du négrier, d'emblée (`voile`) ou après le plaidoyer (`plaidoyer`). Déclenche `negrier`.
- `sl.tonneaux_donnes` : le capitaine a donné eau et vivres au négrier (`negrier`). Lu par `aiguade` : il manque des tonneaux.
- `sl.carenage` : le capitaine a fait caréner dans la baie de Kerbrat (`froid`). Déclenche `carenage`, lu par `aiguade`.
- `sl.fumees_vues` : les chasseurs du carénage ont vu trois fumées sur les collines (`carenage`). Lu par `aiguade` ; à lire aux feux sur la rive dans `detroit` (`s.atlantique.fumees_vues`).
- `sl.lettre_montree` : le capitaine a montré la lettre de Daubigny aux hommes, et Vernier l'a lue (`canaries`). Lu par `chantage` (fausse piste sur les lettres).
