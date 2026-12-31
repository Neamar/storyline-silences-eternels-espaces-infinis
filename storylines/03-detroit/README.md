# Détroit

Troisième arc : de la côte patagonne au débouché sur la mer du Sud, par le détroit de Magellan. Temps fort dangereux pour la coque et les hommes. Commence avec `g.chapitre == "detroit"` (posé par `atlantique/aiguade`), le passe à `"cote_espagnole"`.

Chenaux en labyrinthe, marées violentes à l'est, rafales tombant des montagnes à l'ouest, froid, neige, feux sur les rives (la « Terre de Feu »). L'hiver austral arrive.

## Structure

Comme `atlantique` : un fichier par événement, numéroté dans l'ordre de lecture, enchaînés par `sl.etape`. Chaque événement toujours affiché se déclenche sur `sl.etape == N` et passe l'étape à N+1. Un événement **conditionnel** porte le numéro de l'événement qu'il précède, `weight: 2`, et ne touche pas à `sl.etape`.

Chaque étape consomme ses jours de vivres et d'eau dans l'`on_display` de son premier événement toujours affiché, indiqué ci-dessous (~30 jours en tout, 40 si l'on attend au cap des Vierges).

Les scènes en plusieurs événements prennent 200 + leur poids habituel pour ne pas être coupées par famine ou soif : à préciser étape par étape.

**Les vivres.** La simulation de `atlantique` donne une médiane de 8 jours de vivres à l'entrée du détroit : la famine sera l'ordinaire de l'arc. Les sources de nourriture propres au détroit (manchots, moules, troc avec les habitants) doivent donc compter, et se payer.

## Étapes

### 1. San Julián (5 jours, dans `gibet`)

- **`01-gibet`.** En longeant la côte patagonne, avant l'entrée du détroit (San Julián par 49° sud, le cap des Vierges par 52°) : escale dans la baie où Magellan a fait exécuter ses mutins en 1520, et où il a abandonné à terre un capitaine et un prêtre. Une potence pourrie s'y dresse encore. Présage ambigu : avertissement aux mutins, ou au capitaine ? Vernier le commente. Frère Côme, qui parlait jusque-là contre les superstitions, prêche devant la potence une lecture qui sert Vernier : un châtiment pour les chefs qui trahissent. C'est le chantage qui parle (voir `notes/come.md`), mais le lecteur ne le sait pas encore.

### 2. L'entrée (5 jours, ou 15, dans `vierges`)

- **`02-vierges`.** Le cap des Vierges, puis les deux goulets, où la marée entre et sort comme un fleuve. Attendre un vent favorable (+10 jours de vivres et d'eau) ou forcer à contre-courant (coque −20). L'artificier peut compter : Mauduit se tait, Vargas a une théorie.
- **`03-manchots`** (toujours affiché, 0 jour). L'île aux oiseaux du premier bassin : des milliers de manchots, qui ne fuient pas l'homme. Les hommes les assomment au bâton. Vivres frais, beaucoup ; scène de massacre absurde et joyeuse, que le capitaine peut arrêter ou laisser aller. Petit-Louis en adopte un ? Maître Moustache s'en régale (si `NOT s.crises.chat_mange`) ? Le capitaine choisit : saler tout pour le détroit (vivres +40, moral −5) ou un festin le soir même (vivres +20, moral +10). Le cuisinier réagit à sa façon : Piquet proteste contre le sel puis sale en goûtant tout, ou festoie et laisse pourrir la moitié ; Goupil sale sans perdre un grain, ou fait bouillir les oiseaux à l'eau de mer. Dans les deux cas, Ballu se goinfre, ce qui prépare la scène suivante.
- **`04-crise_de_foie`** (toujours affiché, `weight: 201` : suite directe des manchots). Après des mois de biscuit, Ballu s'est goinfré de graisse de manchot, et se tord dans son hamac : il croit mourir. Il fait appeler le capitaine et lui fait promettre de veiller sur Petit-Louis. Dans la fièvre, il en dit plus qu'il ne voudrait : un petit frère, mousse comme lui, une disette en mer, mort de faim (voir son secret dans `notes/personnages.md`). Il s'arrête avant l'essentiel, qu'il a mangé sa part, mais avec un sous-entendu qu'on relira autrement une fois le secret connu (par exemple, son regard sur l'os de manchot qu'il tient encore : « C'est la faim qui l'a pris. La faim, ou… »). La fin de l'aveu peut venir dans `goinfre`, si le capitaine sait l'écouter. Lhuillier le soigne, à jeun ou non, et Ballu s'en remet ; au matin, il ne parle plus de rien. Promettre, ou non, pose `sl.promesse_ballu`, lu par `cote_espagnole` pour la tutelle de Petit-Louis. Une touche de comédie dans le drame : ce n'est qu'une indigestion.

### 3. Port-Famine (0 jour, dans `port_famine`)

- **`05-port_famine`.** Les ruines d'une colonie espagnole fondée pour fermer le détroit, que les marins appellent Port-Famine : jamais ravitaillée, elle n'est plus que des maisons pleines de morts, et un gibet sur la place. On garde le nom (Rey Don Felipe, Sarmiento) sans en faire un récit historique : le monde est légèrement parallèle. Les hommes y voient leur avenir ; le lecteur attentif y voit **le comptoir** : une colonie oubliée par ceux qui l'ont envoyée. Le capitaine fouille, ou passe : de vieux canons, une église vide, peut-être un survivant à recueillir (une bouche de plus, et un Espagnol à bord avant la côte espagnole). **Marguerite Lestang** descend à terre, ou regarde depuis le plat-bord : une colonie qu'on a cessé de ravitailler, des lettres qui ont cessé d'arriver. Elle se trouble, serre ses lettres nouées d'un ruban, pose une question de trop sur le temps que tiennent des hommes sans nouvelles de France (son secret, voir `notes/personnages.md`).

- **`06-goinfre`** (toujours affiché, `weight: 201` : le soir même). Au retour de la ville morte de faim, Tanguy, le gabier de Paimpol qui a trouvé le surnom (`crise_de_foie`), lance : « Le Goinfre, il aurait tenu plus longtemps que les Espagnols. » Ballu le frappe, et continue quand l'homme est à terre ; il faut trois hommes pour l'arracher. Personne ne comprend : Ballu frappe d'abord, mais jamais sans raison, jamais un homme à terre. Kerbrat vient voir le capitaine : « Il y a des choses qu'on ne dit pas à Ballu. » Le lecteur se demande s'il sait. Trois choix :
  - **le faire monter dans la chambre**, sans punition : Ballu avoue enfin, il a mangé la part du petit, et ajoute « Vous, vous savez ce que c'est, capitaine. Choisir qui vit. », miroir du naufrage passé. L'équipage voit le bosco impuni (moral −5, Vernier +1). Ajoute `"ballu"` à `g.secrets_decouverts` ;
  - **le priver de ration** trois jours : juste aux yeux des hommes (moral +5, Vernier −1). La nuit, Petit-Louis lui apporte son biscuit en cachette ; Ballu le force à le manger devant lui. Incompréhensible sur le moment, déchirant une fois le secret connu ;
  - **la garcette devant l'équipage** : personne n'ose tenir le fouet, Kerbrat le prend. Ballu ne crie pas (humanité −1, Vernier −1). Les deux hommes ne se parlent plus. Pose `sl.ballu_fouette`.

  Si le secret est livré ici, la découverte de l'espion (Petit-Louis) frappe un Ballu qui s'est confié au capitaine ; sinon, c'est elle qui fera éclater le secret.

### 4. Le labyrinthe (10 jours, dans `labyrinthe`)

- **`07-labyrinthe`.** Après le cap Froward, la pointe sud du continent, le détroit tourne au nord-ouest : brouillard, chenaux qui se ressemblent tous, falaises noires et glaciers. Se fier à Kerbrat, qui a déjà passé le détroit sur un navire espagnol (`atlantique/kerbrat_carte`), ou à son propre instinct (échouage : coque −30, +5 jours). Kerbrat est loyal : se fier à lui est le bon choix, mais le lecteur a des raisons d'en douter. Selon `s.atlantique.carte_confisquee`, c'est le capitaine qui a la carte, annotée dans une langue qu'il lit mal, et Kerbrat qui a la mémoire ; selon `s.atlantique.kerbrat_ecarte`, Kerbrat se souvient de l'humiliation. On ne navigue pas de nuit dans le chenal : chaque soir, on mouille dans une anse. Au troisième jour, deux chenaux : le large et calme, que le routier dit _seguro_ (un récif à fleur d'eau, le « deuxième chenal après la ville » de `kerbrat_carte`), et l'étroit, que Kerbrat désigne. Vernier glisse le soupçon : un Breton qui a servi l'Espagne nous mène vers l'Espagne. Trois choix : suivre Kerbrat (Vernier −1), faire sonder depuis le canot (+5 jours, moral −5 : on ne lui fait pas confiance, mais on ne risque rien), ou prendre à droite (coque −30, +5 jours, Vernier +1). Si `sl.ballu_fouette`, les ordres de Kerbrat passent par le capitaine.
- **`08-glace`** (toujours affiché, 0 jour). De l'eau douce partout, et pas une pinte à boire (`labyrinthe`). Un bloc détaché d'un glacier dérive dans l'anse du mouillage. Ballu y voit de l'eau douce, Kerbrat un danger : « Ça se retourne, ces choses-là. » Envoyer le canot (pose `sl.glace_ramenee`), ou laisser la glace partir : le risque n'existe pas, mais le lecteur ne le sait pas.
- **`08-glace_a_bord`** (seulement si `sl.glace_ramenee`, `weight: 201`). Ballu casse le bloc à la hache depuis le canot. Mais il gèle sur le pont, et la glace ne fond pas. La fondre au chaudron en brûlant du bois du navire (eau +20, coque −5), ou la laisser fondre dans les tonneaux (eau +10). Si Vargas est à bord, la vapeur sous le couvercle lui fait dire qu'avec du vin, on ferait mieux : graine de l'alambic.
- **`09-alambic`** (seulement si `g.artificier == "vargas"`, `weight: 2`). Le froid donne une raison de boire : Vargas et Lhuillier distillent en cachette, avec un alambic monté dans la cale, trop près de la poudre (voir `notes/lhuillier.md`) ; Piquet en est, s'il est à bord (`g.cuisinier == "piquet"`), et fournit le vin du comptoir. Un début d'incendie révèle l'affaire : fumée dans l'entrepont, la chaîne des seaux, la Sainte-Barbe à quelques pas. Coque et cargaison selon la vitesse de la réponse ; ensuite, le capitaine tranche : briser l'alambic, punir (et qui : l'artificier, le chirurgien, le cuisinier, dont il a besoin tous les trois ?), ou le garder sous surveillance pour réchauffer les hommes. Juste avant le Saint-Elme : Lhuillier, s'il a bu, devra soigner Jeanne. Écrit : le feu, des flammes bleues (écho au Saint-Elme), contre la cloison de la Sainte-Barbe; Vargas l'éteint au sable du lest. Toujours : coque −10, cargaison −5. Jeter l'alambic ; Vargas seul aux fers (moral +5, Vernier +1 : deux justices) ; tous aux fers (moral +5, Vernier −1, plus de chirurgien : `sl.lhuillier_aux_fers`) ; ou le garder sur le tillac pour réchauffer les hommes (moral +10, cargaison −5, `sl.alambic_garde` : Lhuillier boit). Rappelle la plaisanterie de Vargas devant le chaudron si `sl.glace_fondue`.
- **`09-saint_elme`** (toujours affiché). Une nuit de tempête, des flammes bleues aux mâts : le feu Saint-Elme. Les hommes y voient un présage, Côme la protection du saint. Cette nuit-là, **première crise de Jeanne Rivière**, en public (voir `notes/lhuillier.md`) : Côme y voit une possession et veut l'exorciser, Lhuillier y voit une maladie et sort son laudanum ; l'équipage, une femme maudite sur un navire maudit, une punition divine, presque une sorcière : vers 1590, c'est le cœur de la chasse aux sorcières (Bodin, _De la démonomanie des sorciers_, 1580). Le capitaine arbitre. Le **flacon brun** de `atlantique/vergue` passe de la trousse de Lhuillier aux mains de Jeanne, qui le serre contre elle : le lecteur fait le lien. Jamais tranché. Plus dur si `s.atlantique.passageres_rationnees`. Écrit : la tempête au mouillage, les flammes bleues ; Côme y voit saint Elme, un vieux gabier « ceux de l'autre voyage », qui reviennent chercher leur navire (le naufrage passé). Jeanne sort les regarder, et tombe au milieu d'une question. « Une sorcière… En Lorraine, on les brûle pour moins que ça. » Lhuillier s'interpose, mains tremblantes, ou ivre et les mains sûres (`sl.alambic_garde`), ou crie depuis la cale (`sl.lhuillier_aux_fers`). La crise cesse d'elle-même quel que soit le choix, et les flammes s'éteignent au même moment. Laisser Côme l'exorciser (moral +5, humanité −1 ; son latin hésite ; les hommes s'écartent ensuite de Jeanne) ; laisser faire Lhuillier (moral −10, humanité +1 ; grisé, donc impossible, s'il est aux fers : la décision de l'alambic se paie ici ; mène à `haut_mal`) ; la porter soi-même dans sa cabine (moral −5, humanité +1, Vernier +1 : la rumeur). Le flacon brun passe à Jeanne, sauf si Lhuillier reste aux fers.

- **`10-haut_mal`** (seulement si `sl.lhuillier_a_soigne_jeanne`, `weight: 201`). Au petit jour, Lhuillier vient expliquer au capitaine : le haut mal, le « mal des comices » des Romains, Hippocrate qui le disait pas plus sacré qu'un autre ; Jeanne l'a caché à son mari, qui pourrait la renvoyer ou la faire enfermer ; le flacon brun est son laudanum, auquel il ne touche pas. Il demande le silence, jusque devant le mari. Ajoute `"jeanne"` à `g.secrets_decouverts`. Se taire (« Vous savez garder un secret, capitaine. Je le sais depuis longtemps. » : graine de son frère) ; ou « Son mari a le droit de savoir » (humanité −1, pose `sl.mari_de_jeanne_sera_prevenu`, à lire au `comptoir`).

### 5. Les feux sur la rive (5 jours, dans `feux`)

- **`11-feux`.** Des feux la nuit, puis des pirogues d'écorce, un foyer allumé au milieu de chacune. Rencontre avec les habitants : troquer eau et viande, fuir, ou les razzier comme le réclame Vernier. Pèse lourd sur `g.humanite`. Si `s.atlantique.fumees_vues`, les hommes croient qu'on les suit depuis la baie du carénage. Écrit : des pirogues d'écorce, un feu au milieu de chacune ; un homme tend un quartier de viande. Andrés, s'il est à bord, raconte que les soldats de Port-Famine leur ont tiré dessus. Vernier : « Ils ont de la viande, capitaine. Nous avons de la poudre. » Troquer les couteaux du comptoir (cargaison −5, vivres +20, humanité +1 ; une femme plonge pour les moules dans l'eau glacée) ; passer au large (moral −5 : les feux suivent le navire chaque nuit) ; ou les arquebuses (vivres +30, équipage −2, humanité −3, Vernier +1 ; Vernier : « Je n'aurais pas mieux décidé, capitaine. »).

### Les amants (0 jour)

- **`12-canot`.** La liaison de Solange Ozanne et de Vernier, dans son propre événement (voir les secrets dans `notes/personnages.md`). Sur un navire où l'on dort à quarante dans l'entrepont, où les cabines des passagères touchent la chambre du capitaine, il ne reste qu'un endroit où être seuls : **l'unique canot**, sur le tillac, sous sa bâche, une nuit de mouillage, quand la bordée de quart se réduit à deux hommes qui somnolent à l'avant. Le capitaine, qui ne dort pas, vient comme souvent s'asseoir près du canot (le naufrage passé) : la bâche est lacée de l'intérieur, et l'on y respire. Une voix étouffée, un rire de femme, ou le châle de Solange qui dépasse. **Rien n'est dit explicitement** : le lecteur comprend, le texte ne nomme pas. Soulever la bâche (Vernier, une phrase mordante ; Solange ne baisse pas les yeux), s'en aller sans bruit, ou appeler la bordée (le scandale : Solange humiliée devant l'équipage, qui cesse de jaser sur le capitaine ; humanité). Plus amer si `s.atlantique.liaison_devinee`, ou si le capitaine a vu le geste de `atlantique/galant` (`s.atlantique.passageres_rationnees`). Le canot servira dans la scène suivante. Écrit : le capitaine vérifie le canot chaque nuit (« Je sais combien d'hommes il peut porter ; je l'ai appris une nuit »). Le rire est reconnu si `liaison_devinee`, le châle de la tasse d'eau si `passageres_rationnees`, sinon un châle anonyme. Soulever la bâche (ajoute `"solange"` à `g.secrets_decouverts` ; Vernier : « Il y a de la place, capitaine. Il y en a toujours eu pour vous, dans un canot. ») ; s'éloigner ; ou appeler la bordée (`"solange"` aussi ; moral +5, humanité −1, Vernier +1 : l'équipage jase sur « l'Avocat », qui a eu la bourgeoise ; Vernier : « Vous venez de vous faire une ennemie, capitaine. Et ce n'est pas moi. »).

### 6. La rafale (3 jours, dans `rafale`)

- **`13-rafale`.** Une rafale tombée des montagnes couche le navire. Un homme à la mer : Le Guen, le vieux gabier né coiffé (`atlantique/superstitions`). Si sa coiffe a été jetée (`s.atlantique.coiffe_jetee`), l'équipage y voit la cause de sa chute, et le capitaine en porte la faute ; sinon, on s'étonne que la coiffe ne l'ait pas protégé. Jamais tranché. Le récupérer impose de mettre à l'eau l'unique canot, en écho direct au naufrage passé. Risquer des hommes pour un seul ? Y aller soi-même ? Un des grands moments de l'histoire. Lhuillier regarde le capitaine devant le canot (graine de la confrontation sur son frère). On peut mentionner l'ancre de miséricorde, la grande ancre du bateau ; l'ancre est l'emblème chrétien de l'espérance, et Côme pourrait apparaître en filigrane.

  Écrit en quatre événements. **`13-rafale`** (3 jours) : Lhuillier est aux poulaines (sous garde s'il est aux fers) ; Kerbrat propose l'ancre de miséricorde : la mouiller, ou « Laissez-le. » (équipage −1, moral −15, humanité −2).
  - **`13-rafale_ancre`** (`sl.ancre_mouillee`, 203) : l'ancre tient, « Toute la coque crie et craque » ; le canot tient au navire par une aussière nouée à l'arrière. Descendre soi-même dans le canot, ou envoyer trois hommes. C'est **le canot du naufrage**, qui tire sur bâbord (`atlantique/cauchemar`, `notes/navire.md`).
  - **`13-rafale_envoi`** (`sl.canot_envoye`, 201, sans choix) : Tanguy et deux novices, que le capitaine n'a pas prévenus ; le canot tourne, chavire en hissant Le Guen ; Kerbrat coupe le câble. Équipage −4, coque −15, moral −15, Vernier +2, `sl.ancre_perdue`.
  - **`13-rafale_canot`** (`sl.capitaine_au_canot`, 202) : le lecteur doit se souvenir, sans indice. « Plus fort à bâbord ! » (juste) ou « Plus fort à tribord ! » (coque −10, `sl.mauvais_bord`).
  - **`13-rafale_le_guen`** (`sl.capitaine_au_canot`, 201, après `rafale_canot`) : s'il monte, on chavire. Lever l'aviron, le geste du cauchemar (équipage −1, moral −5, humanité −3 ; Lhuillier a tout vu) ; ou le hisser : le canot se retourne, Tanguy se noie, Kerbrat coupe le câble (équipage −1, coque −15, moral +10, humanité +2, `sl.ancre_perdue`). Côme finit devant le câble tranché : « une ancre de l'âme, sûre et ferme ».

### 7. La mer du Sud (2 jours, dans `pacifique`)

- **`14-pacifique`.** Le cap Pilier, puis une mer « pacifique », d'un calme ironique. Passe `g.chapitre` à `"cote_espagnole"`. Écrit : une seule action, « Cap au nord. C'est là-bas que se terminera notre voyage. » Le Guen crie la mer libre (`sl.le_guen_sauve`), sinon un novice à sa place ; la place vide de l'ancre (`sl.ancre_perdue`) ; on libère les hommes aux fers, comme promis « pour le détroit » (`sl.lhuillier_aux_fers`, `sl.vargas_aux_fers`) ; Andrés regarde vers le nord (`sl.espagnol_recueilli`).

## Drapeaux `sl.`

- `sl.etape` : l'étape en cours.
- `sl.espagnol_recueilli` : le capitaine a pris à bord Andrés, survivant espagnol de Port-Famine (`port_famine`). À lire dans `cote_espagnole` (`s.detroit.espagnol_recueilli`) : un Espagnol à bord, guide ou traître, sur la côte de ses compatriotes.
- `sl.serment_gibet` : le capitaine a juré devant le gibet de San Julián que les hommes pourraient le pendre s'il les trahissait (`gibet`). À lire au dénouement de Vernier dans `cote_espagnole` (`s.detroit.serment_gibet`).
- `sl.ballu_fouette` : Ballu a reçu la garcette des mains de Kerbrat (`goinfre`) ; les deux vieux compagnons ne se parlent plus. Lu par `labyrinthe`.
- `sl.glace_ramenee` : le capitaine a envoyé le canot chercher la glace (`glace`), dont la suite est `glace_a_bord`.
- `sl.glace_fondue` : la glace a été fondue au chaudron (`glace_a_bord`) ; rappelé dans `alambic`.
- `sl.lhuillier_aux_fers` : Lhuillier est aux fers depuis l'alambic, avec Vargas (et Piquet) ; à lire dans `saint_elme`, quand Jeanne a besoin de lui.
- `sl.alambic_garde` : l'alambic distille sur le tillac (`alambic`) ; Lhuillier boit. À lire dans `saint_elme`.
- `sl.lhuillier_a_soigne_jeanne` : le capitaine a laissé Lhuillier soigner Jeanne au Saint-Elme ; mène à `haut_mal`.
- `sl.mari_de_jeanne_sera_prevenu` : le capitaine a dit à Lhuillier que le mari de Jeanne saurait (`haut_mal`). À lire au `comptoir`.
- `sl.ancre_mouillee`, `sl.capitaine_au_canot`, `sl.canot_envoye`, `sl.mauvais_bord` : l'enchaînement de la rafale.
- `sl.ancre_perdue` : l'ancre de miséricorde est restée au fond du détroit (`rafale_envoi`, `rafale_le_guen`). À lire dans les arcs suivants : plus de dernier recours dans la tempête.
- `sl.vargas_aux_fers` : Vargas seul aux fers depuis l'alambic ; libéré dans `pacifique`.
- `sl.le_guen_sauve` : le capitaine a hissé Le Guen dans le canot (`rafale_le_guen`) ; lu dans `pacifique`.
- `sl.promesse_ballu` : le capitaine a promis à Ballu de veiller sur Petit-Louis (`crise_de_foie`). Lu par `cote_espagnole` (`s.detroit.promesse_ballu`).

## Drapeaux `g.`

- `g.secrets_decouverts` : `goinfre` y ajoute `"ballu"` si Ballu avoue au capitaine avoir mangé la part de son petit frère. `haut_mal` y ajoute `"jeanne"`, `canot` y ajoute `"solange"`.

## Lu depuis les arcs précédents

- `s.embarquement.repris_de_justice` : le More, Jacquot.
- `s.atlantique.coiffe_jetee` : la rafale.
- `s.atlantique.carte_confisquee`, `s.atlantique.kerbrat_ecarte` : le labyrinthe.
- `s.atlantique.fumees_vues` : les feux.
- `s.atlantique.passageres_rationnees` : Jeanne au Saint-Elme.
- `s.atlantique.liaison_devinee` : les amants.
- `s.crises.chat_mange` : Maître Moustache.

## Points ouverts

- **Les présages** : d'autres scènes à placer dans l'arc ? Petit-Louis n'a pas de scène ici (voir `cote_espagnole`).
- **Les durées** : 30 jours avec 8 jours de vivres. Les manchots suffisent-ils, ou faut-il raccourcir ?

## À reprendre de `atlantique`

- **Le flacon brun** (voir `notes/lhuillier.md`) : montrer Jeanne Rivière avec le flacon de laudanum que Lhuillier garde pour elle dans `atlantique/vergue`. Proposé dans `saint_elme`.
