# Côte espagnole

Quatrième arc : remonter la côte du Pérou en évitant la marine espagnole et les postes de garde. Commence avec `g.chapitre == "cote_espagnole"`, le passe à `"comptoir"`. Le sort de Vernier s'y règle.

## Structure

Comme `detroit` : un fichier par événement, numéroté dans l'ordre de lecture, enchaînés par `sl.etape`. **Un numéro par scène** : les événements conditionnels et les suites directes d'une scène portent son numéro (`03-onction`, `03-onction_confession`, `03-onction_vernier`), et l'ordre alphabétique suit l'ordre de lecture.

Un secret entre chaque étape de la route : Côme (scorbut), Andrés, Petit-Louis, la patrouille, Lhuillier, puis le tribunal, où tous servent.

**La route décide des scènes.** Le scorbut impose l'aiguade sur les deux routes : au large, il faut revenir à la côte, puis on repart au large. Au large, pas de pêcheurs : moins de scènes, mais un scorbut plus meurtrier. Le saut se fait par une opération conditionnelle sur `sl.etape` (`sl.etape = 7 IF sl.route == "large"`, dans `aiguade`).

Les scènes en plusieurs événements prennent 200 + leur poids habituel pour ne pas être coupées par famine ou soif.

## Étapes

### 1. La route (15 ou 30 jours, dans `route`)

- **`01-route`.** Dans la chambre du capitaine, sur la carte de Daubigny : le long de la côte, 15 jours, avec le vent et le courant, mais sous les vigies espagnoles ; ou au large, 30 jours, sans personne. Pose `sl.route` (`"cote"` ou `"large"`). Si Andrés est à bord, le capitaine peut le prendre pour guide (`sl.guide_andres`). Lhuillier annonce le scorbut : « le mal de terre, parce qu'on ne le guérit qu'à terre ».

### 2. Les testaments (5 jours, dans `testaments`)

- **`02-testaments`.** Le scorbut montré par les dernières volontés que les hommes dictent à Vernier ; le capitaine contresigne celui du mourant, reconnaît l'écriture ronde du rapport de mer, et l'éclair du cabinet de Daubigny le frappe (voir `notes/vernier.md`). Une scène brève, en mosaïque, qui finit sur un éclair. Les morts du scorbut se paient dans `hamacs`. Pose `sl.mourant`, le nom du mourant de Côme, en cascade selon qui a survécu : Le Guen (`s.detroit.le_guen_sauve`), sinon Tanguy s'il vit, sinon Jacquot (avec les repris), sinon un matelot. Choix : reprendre la plume à Vernier (« Désormais, c'est moi qui recevrai les dernières volontés », Vernier −1, `sl.plume_reprise`) ou la lui laisser (Vernier +1). Tout se joue le cinquième soir : les jours suivants sont racontés dans `hamacs`.

### 3. L'extrême-onction (0 jour, du soir à l'aube)

Les trois reniements de frère Côme (voir `notes/come.md`), quatre événements en chaîne (201 et plus, y compris le premier : les testaments finissent le même soir), enchaînés par `sl.onction` (2, 3, puis 4). Par trois fois, Côme affirme « je suis prêtre » sans agir : un murmure, un serment, un cri. `onction` passe `sl.etape` à 4 dès son affichage ; ses suites passent devant `hamacs` par leur poids. Le mourant s'éteint à l'aube dans toutes les branches. Seule la branche des trois reniements entend le coq, avant l'aube, au large comme à la côte : il n'y a plus de coq à bord, petite magie jamais expliquée (Petit-Louis pourrait le remarquer au matin, à décider). Le viatique n'est qu'évoqué, dans l'aveu de Côme (`onction_coq`). Chacun n'est affiché que si le capitaine a choisi d'**ouvrir** au précédent ; **pousser** ou **accuser** clôt la scène, et le `text` de l'action raconte la mort à l'aube. Le mourant a dicté son testament à Vernier dans `testaments`, ce qui amène Vernier « à la porte » ; le flashback, encore frais, prépare l'aveu du capitaine qui ouvre Côme.

- **`03-onction`** : l'huile qui a tourné.
- **`03-onction_confession`** : la confession à un laïc.
- **`03-onction_vernier`** : Vernier descend, « Besoin d'un clerc, mon frère ? ». Pousser : Vernier lit les prières des agonisants. Accuser : le capitaine le renvoie. Ouvrir : le capitaine se tait ; Côme crie « Je suis prêtre ! », Vernier remonte avec ses témoins (« Comme vous voudrez, _mon père_ »), et le coq chante.
- **`03-onction_coq`** : Côme monte pleurer sur le tillac, contre le canot sans le savoir : « Je ne suis pas prêtre. » Le capitaine avoue le premier le canot et « fortune de mer » (humanité +1) ; Côme raconte alors l'hostie piétinée, qui tient lieu du viatique qu'il ne peut pas donner, et ajoute `"come"` à `g.secrets_decouverts` (le secret appris en entier). Ou le capitaine lui pose la main sur l'épaule sans rien dire, et n'apprend rien de plus. Dans les deux cas, Côme prie en français, en homme, sans faux sacrement ; le mourant s'éteint à l'aube.

### 4. Les hamacs (0 jour)

- **`04-hamacs`** (toujours affiché, une seule action). Les jours qui suivent l'extrême-onction, selon la plume : l'« étude de maître Vernier » (le mot est de Ballu), où l'on vient pour mourir, puis pour vivre, et où Vernier ne fait rien payer ; ou les hommes qui dictent au capitaine en regardant le plancher, et le gabier qui redescend sans rien dire, et meurt sans testament. Le compte des morts, mourant compris : « nous en avons cousu six dans leur hamac » ; la perte d'équipage du scorbut se paie ici (−5 par la côte, −8 au large), pour que le chiffre et la ressource concordent. Lhuillier réclame l'aiguade sur les deux routes ; au large, Kerbrat montre la côte, à quatre jours à l'est.

### 5. L'aiguade

- **`05-aiguade`.** Une anse, un ruisseau, et derrière la pointe une mission franciscaine avec son verger (l'hiver austral : des fruits en réserve, pas sur les arbres). Prendre ce que donne l'anse (herbes, coquillages : eau +30, vivres +5, équipage −2) ; envoyer Côme troquer avec les frères (cargaison −10, eau +30, vivres +20, moral +5 : le vieux frère a tout regardé) ; ou piller la resserre de nuit, comme le suggère Vernier (eau +30, vivres +25, moral +5, humanité −2, Vernier +1 : la cloche sonne). Pose `sl.aiguade` (`"anse"`, `"mission"`, `"verger"`) : hors de l'anse, la mission sait qu'un navire étranger est passé, à lire à la patrouille.
- **`05-andres`** (si Andrés est à bord, 201, déclenché par `sl.aiguade` et non par l'étape : la nuit même, sur les deux routes). Petit-Louis, qui ne dormait pas, surprend Andrés à califourchon sur le bastingage, prêt à gagner la mission. Il jure sur la Vierge de ne rien dire ; il a vu la carte de Daubigny, jusqu'à la croix du comptoir (`route`). Le faire conduire à terre (`sl.andres_parti`, humanité +1, Vernier +1 : « Le capitaine a le cœur grand », écho de `port_famine`), à lire à la patrouille et au `comptoir` ; ou lui mettre un fer au pied dans la cale (`sl.andres_aux_fers`, humanité −1).

### 6. Les pêcheurs (2 jours, seulement par la côte)

- **`06-pecheurs`.** Une barque de pêcheurs aperçoit le navire. Les laisser partir (risque d'alerte), les retenir, ou les tuer comme le suggère Vernier. Un des choix les plus durs pour `g.humanite`.

### 7. Petit-Louis (0 jour)

Voir « Fil Petit-Louis » ci-dessous.

- **`07-coffre`** : le coffre fouillé. Fouiller le sac, interroger le mousse, ou laisser passer.
- **`07-coffre_carnet`** (seulement après la fouille, 201) : la lettre, le carnet, « Vous allez le dire à maître Ballu ? »

### 8. La patrouille espagnole (5 jours, dans `patrouille`)

- **`08-patrouille`.** Se cacher dans une crique, fuir, ou bluffer sous pavillon espagnol grâce à Kerbrat, s'il a gagné la confiance du capitaine (seulement si `NOT s.atlantique.kerbrat_surveille`, voir `atlantique/kerbrat_carte` et `atlantique/releve`). Lit `sl.andres_parti` (on cherche déjà un navire français) et Andrés aux fers. Le choix de l'artificier compte en cas de combat, peut-être dans sa propre scène (`08-patrouille_combat`).

### 9. Lhuillier (0 jour)

- **`09-lhuillier`.** La confrontation, juste avant le tribunal : il a jugé le capitaine, et dit son frère ou le maudit (voir `notes/lhuillier.md`). Son verdict devient son témoignage.

### 10. Le tribunal (3 jours)

- **`10-tribunal`**, et ses suites en `10-tribunal_…` : l'accusation, le retournement de Vernier (« Voici l'homme qui a signé mon faux »), les témoins selon les secrets obtenus, puis la sentence, jugée contre l'opinion du jury et lue à travers l'humanité du capitaine. Une sentence trop dure peut mener à la mutinerie, une fin où le capitaine est tué ou abandonné, en écho à son propre crime. Découpage à fixer ; détail dans `notes/vernier.md`.

### 11. L'arrivée (2 jours)

- **`11-arrivee`.** Une crique cachée. Passe `g.chapitre` à `"comptoir"`.

## Fil Petit-Louis

Étape 7, entre les pêcheurs et la patrouille. Le secret s'obtient par une « mauvaise » action : **fouiller le sac du mousse**, contre la promesse faite à Ballu s'il y en a une (`s.detroit.promesse_ballu`, dans `detroit/crise_de_foie`).

- **Le déclencheur** : le capitaine trouve son coffre fouillé (les ordres ?). Seul le mousse, qui le sert, entre dans la chambre. Fouiller le sac ; l'interroger (il ment bien, rien n'est révélé) ; ou laisser passer.
- **Le sac** : une lettre de Daubigny, non scellée, pliée en seize, lue et relue, avec des mots soulignés d'une main d'enfant (ceux qu'il a dû apprendre pour la lire) : ce qu'il doit surveiller (« S'il parle du canot, note à qui ») et la promesse (« Tu sauras qui était ta mère »). Et **son carnet** de rapports, en orthographe phonétique : « Le capitène a regardé la mer toute la nuit. » Le capitaine lit ses propres actes vus par l'enfant (même procédé de liste que les actes vus par Lhuillier, voir `notes/lhuillier.md`). Preuve qu'il sait lire, qu'il écrit, et de ce que Daubigny craint : que le capitaine avoue le naufrage (voir `notes/vernier.md`).
- **La suite directe** : Petit-Louis revient et trouve le capitaine le carnet à la main. Pas de plaidoyer : « Vous allez le dire à maître Ballu ? » Ouvre le secret de Ballu s'il n'a pas encore éclaté. La promesse de Daubigny reste sans réponse (bâtard de l'armateur, ou mensonge : au lecteur d'imaginer) ; le capitaine peut seulement dire à l'enfant que Daubigny n'en sait probablement rien. Ajoute `"petit_louis"` à `g.secrets_decouverts`. Le carnet et la lettre servent au tribunal.
- Sans fouille, le secret reste entier jusqu'au comptoir.

## À reprendre de `detroit`

- **Andrés** (`s.detroit.espagnol_recueilli`) : le survivant de Port-Famine, s'il a été recueilli. Il connaît la côte et les Espagnols ; il doit la vie au capitaine, mais ce sont ses compatriotes. À utiliser aux témoins, à la patrouille (le bluff de Kerbrat), ou au dénouement de Vernier.
- **Le serment du gibet** (`s.detroit.serment_gibet`) et **la promesse à Ballu** (`s.detroit.promesse_ballu`) : voir le README de `detroit`.
- **L'ancre de miséricorde** (`s.detroit.ancre_perdue`) : perdue dans `detroit/rafale`. Dans une tempête ou au mouillage forcé, plus de dernier recours.
- **Jeanne** (`s.detroit.mari_de_jeanne_sera_prevenu`, dans `detroit/haut_mal`) : à lire au `comptoir`, quand le capitaine rencontre son mari.

## Drapeaux `sl.`

- `sl.etape` : l'étape en cours.
- `sl.route` : `"cote"` ou `"large"` (`route`). Décide des scènes de l'arc et des morts du scorbut.
- `sl.guide_andres` : Andrés guide le navire le long de la côte (`route`).
- `sl.plume_reprise` : le capitaine a repris à Vernier la plume des testaments (`testaments`). Lu par `hamacs`.
- `sl.mourant` : le nom du mourant de frère Côme (`testaments`), lu par l'extrême-onction.
- `sl.onction` : l'étape de l'extrême-onction à laquelle le capitaine a choisi d'ouvrir (2, 3, puis 4).
- `sl.aiguade` : `"anse"`, `"mission"` ou `"verger"` (`aiguade`). Hors de l'anse, l'alerte est donnée, à lire à la patrouille.
- `sl.confession_entendue` : le capitaine a entendu la confession du mourant (`onction_confession`), qui a mis sa croix sur la liste de Vernier. À lire au tribunal.
- `sl.andres_aux_fers` : Andrés est enchaîné dans la cale (`andres`), à lire à la patrouille.
- `sl.andres_parti` : le capitaine a laissé déserter Andrés (`andres`). À lire à la patrouille et au `comptoir`.
