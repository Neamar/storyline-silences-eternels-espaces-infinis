# Comptoir

Cinquième et dernier arc : l'arrivée au comptoir, où les derniers secrets tombent, et la fin de l'histoire. Commence avec `g.chapitre == "comptoir"` (posé par la fin de `cote_espagnole`). Pas de voyage de retour : il n'est raconté que par l'épilogue. Pas de combat non plus : l'histoire est presque un huis clos, elle ne se termine pas sur une guerre.

## Le fil : le faux

Tout le voyage, on survit par un papier menteur : le rapport de mer signé par le capitaine (`notes/vernier.md`), les lettres d'ordination de Côme, la particule de Daubigny, le « je ne sais pas lire » de Petit-Louis, et les lettres du mari de Marguerite. L'histoire se termine sur une plume.

## L'état du comptoir

- **La colonie a failli mourir comme Port-Famine** (`detroit/port_famine`) : la faim, les fièvres, Lestang mort avec la moitié des hommes. Si la France l'avait su, plus aucun navire ne serait venu : on ne renfloue pas une affaire morte.
- **Elle a survécu en devenant le monstre** : un pacte avec un **Espagnol renégat**, aujourd'hui à sa tête ; le temple pillé, des Indiens au travail dans la mine, d'où l'or. La colonie a répondu en grand, et mal, aux dilemmes que le capitaine a affrontés en petit (le négrier, les feux, les témoins).
- **C'est l'Espagnol qui écrit les lettres** sous le nom de Lestang, d'où la tournure espagnole (« le trois de mars », `atlantique/diner_lettre`) : le navire est la seule sortie, l'or la seule monnaie.
- Beaucoup de colons veulent s'emparer du navire pour rentrer : une menace, pas une bataille.
- Piste : **le comptoir brûlé**, comme conséquence et non comme hasard, si l'alerte a été donnée (témoins relâchés, patrouille qui a vu le navire). Le « néant à l'égard de l'infini » de Pascal devient une fin méritée, et un vrai dilemme : l'humanité envers les pêcheurs se paie. À décider.

## Marguerite

Pas de choix : un secret automatique, la récompense du lecteur qui arrive jusqu'au comptoir. En voyant l'Espagnol (par exemple en l'entendant parler : la voix des lettres de son mari dans la bouche d'un autre), elle en a la certitude, et révèle qu'**elle le pressentait** depuis la troisième lettre, et qu'elle est venue quand même : en France, son beau-frère l'attendait avec un remariage, et l'inconnu valait mieux que le connu. Ajoute `"marguerite"` à `g.secrets_decouverts`.

## La fin : ce que le capitaine écrit

Le dernier choix : ce que le capitaine rapportera en France. Il définit l'épilogue.

- **La vérité** : le comptoir est abandonné, Daubigny tombe, et la baraterie de patron avec lui : le capitaine se condamne lui-même. **Grisée si l'humanité est trop basse** (`enabled`) : un homme qui a trop à cacher ne peut plus la dire.
- **Un nouveau faux** pour que les navires continuent : les colons vivent, les Indiens restent dans la mine. Le geste du rapport de mer, répété.
- **Avec ou sans l'or** (`g.or_charge`), peut-être maudit, littéralement ou non : la conclusion des présages, jamais tranchée.
- **Vernier peut écrire la fin** : s'il a été gracié au tribunal (le greffier, voir `notes/vernier.md`), il est là, la plume à la main : « Je vous l'écris, capitaine ? »

## L'épilogue

Court, selon ce qui a été écrit, l'or, `g.humanite` (le ton) et `g.secrets_decouverts` (« Vous avez découvert le secret de… »). Il nomme **la femme du capitaine**, qui l'attend en France : écrire la vérité, c'est aussi ruiner son père. Les fins prévues pour le retour (rentrer cales chargées, rentrer sans rien, devenir pirates) y deviennent quelques lignes.

## Les maris

Les notes prévoient « certains morts, d'autres parmi les mutins, d'autres méconnaissables ». Lestang est mort. Restent à définir :

- **le mari de Jeanne**, qu'elle n'a jamais vu (voir « Jeanne » ci-dessous) ;
- **le mari de Solange**, qu'elle retrouve après sa liaison avec Vernier, et peut-être son témoignage au tribunal.

## À reprendre des arcs précédents

- **Lhuillier** reste au comptoir s'il a maudit le capitaine (`cote_espagnole`, voir `notes/lhuillier.md`).
- **Jeanne** : son sort se règle ici, puisque Lhuillier a confié son haut mal au capitaine (`detroit/haut_mal`) : son mari, qu'elle n'a jamais vu, et ce qu'on lui en dit (`s.detroit.mari_de_jeanne_sera_prevenu`).
- **La part promise** (`s.crises.part_promise`, dans `crises/greve`) : les hommes la réclament.
- **Le carnet de Petit-Louis** et la lettre de Daubigny, s'ils ont été trouvés (`cote_espagnole`).
