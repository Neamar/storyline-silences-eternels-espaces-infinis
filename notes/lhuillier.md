# Lhuillier

Fil d'intrigue : maître Ambroise Lhuillier, le chirurgien-barbier, sur tout le voyage. Voir sa fiche dans `notes/personnages.md`. Ses scènes s'écrivent dans les chapitres (voir `AGENTS.md`).

## Première apparition

Il monte à bord au mouillage, dans la barque des passagères, et surveille son coffre : quelque chose y tinte (« Doucement, c'est la pharmacie »). À la bénédiction du départ, il regarde ailleurs.

## Jeanne et le haut mal

Jeanne Rivière a le haut mal (l'épilepsie). Elle l'a caché : un mari épousé par procuration pourrait la répudier en l'apprenant. Les crises reviennent en mer ; Lhuillier la soigne au laudanum et garde son secret. Premier signe dès l'embarquement : en montant à bord, son regard se vide un instant au milieu d'une phrase (événement des passagères).

- On le voit souvent entrer chez les passagères, et l'équipage jase.
- Frère Côme y voit une possession et veut l'exorciser (voir `notes/come.md`) ; l'équipage, un présage : une femme prise de convulsions sur un navire maudit, de préférence une nuit de signe, comme le feu Saint-Elme. Le capitaine arbitre. **Jamais tranché** : maladie ou démon, le texte ne le dit pas.
- À force de fréquenter les passagères, Lhuillier devine la liaison de Solange avec Vernier. Il peut se taire ou s'en servir.

## L'alcool

Lhuillier boit en secret. Où il trouve son alcool dépend de l'embarquement :

- **Piquet** est à bord (`g.cuisinier`) : ils boivent ensemble, et les vivres fondent plus vite ;
- **Vargas** est à bord (`g.artificier`) : ils distillent en cachette, avec un alambic dans la cale, trop près de la poudre, et Piquet en est s'il est à bord. Un début d'incendie révèle l'affaire (`detroit/alambic`) ;
- sinon : il boit sa propre pharmacie, l'eau-de-vie des blessures, et ne peut plus soigner personne quand viennent les blessés. Le laudanum de Jeanne, il s'interdit d'y toucher depuis le rationnement (voir le flacon brun ci-dessous), et n'y touchera jamais.

**Le flacon brun.** Dans `atlantique/vergue`, le capitaine découvre le manque : Lhuillier, tiré du sommeil pour amputer Hamon, a les mains qui tremblent et réclame à boire, alors qu'un flacon brun, plein, dort au fond de sa trousse. Il n'y touche pas : c'est le laudanum de Jeanne, qu'il garde pour elle depuis que l'eau est comptée (« Madame Rivière a besoin de boire, capitaine. Plus qu'une autre », dans `calme_plat`). Jamais dit. **À reprendre dans `detroit`** : montrer Jeanne avec ce flacon brun (elle le serre contre elle, en boit une gorgée après un malaise, ou le cache à l'approche de frère Côme), pour que le lecteur fasse le lien.

## Son frère

Le frère de Lhuillier faisait partie de l'équipage abandonné lors du naufrage passé ; le capitaine l'ignore. **C'est la main sur le plat-bord du canot**, le visage entrevu dans l'éclair du cauchemar (`atlantique/cauchemar`) : l'homme que le capitaine a repoussé de la rame. Lhuillier sait tout de ce naufrage, plus que Vernier, qui n'en connaît que le papier (voir `notes/vernier.md`) : il a retrouvé les survivants du canot, les deux couples de passagers, et l'un d'eux a parlé.

## La confrontation

Dans `cote_espagnole`, après le scorbut (il s'épuise à soigner) et **juste avant le tribunal de Vernier** : son verdict devient son témoignage. Il a observé le capitaine pendant tout le voyage, et le juge sur ce qu'il a vu, qu'il cite : la vergue (le vin pour Hamon), le plaidoyer pour le négrier, le silence sur Jeanne, surtout la rafale (« Lhuillier a tout vu »). Le verdict suit `g.humanite` ; le texte énumère les actes (voir « Les actes vus » ci-dessous).

- `g.humanite >= 0` (seuil provisoire, l'équilibrage viendra plus tard) : il dit son frère, son secret entier, et pardonne. Témoin à décharge au tribunal : la vérité du canot, « il ne pouvait pas en prendre un de plus ». Ajoute `"lhuillier"` à `g.secrets_decouverts`.
- Sinon : il maudit le capitaine sans dire son secret, par sous-entendus, et annonce qu'il restera au comptoir : quels que soient les monstres qu'il y trouvera, ce ne sera pas pire que ce que le capitaine a montré pendant la traversée. Il confirme Vernier au tribunal.

**La femme voilée de noir** du quai de Nantes (`embarquement/introduction`) était la veuve de son frère : « Elle venait chaque jour. Vous ne l'avez jamais regardée. »

Donner au capitaine une réplique dans la scène, pour qu'il ne subisse pas seulement le verdict : avouer le coup de rame, ou se taire.

## Les actes vus

Une liste `g.actes_vus` (ou deux, bons et mauvais actes), remplie par `APPEND` à chaque acte dont Lhuillier est témoin, affichée par le moteur en français (« a, b et c ») : « Je vous ai vu, capitaine. Vous avez {{ g.actes_vus }}. » Demande une évolution du moteur (jointure selon la locale). Attention aux accords des libellés. Le carnet de Petit-Louis (voir `storylines/04-cote_espagnole/README.md`) peut servir du même procédé.

## Points ouverts

- Où placer la première crise de Jeanne (candidat retenu : la nuit du feu Saint-Elme ; elle tremble déjà au baptême de `atlantique/derapage`). La découverte de l'alcool a lieu dans `atlantique/vergue`.

## Drapeaux

État en `sl.` dans le chapitre où il naît, lu par les suivants en `s.<chapitre>.` ; aucun drapeau `g.` prévu.
