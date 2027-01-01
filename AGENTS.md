# Writing this story

This is a choose-your-own-adventure story for the [storylines](https://github.com/Neamar/storylines) engine. You help write it: new events, new storylines, edits.

The complete reference is `node_modules/storylines/specs/backend.md` (how a story is written) and `node_modules/storylines/specs/frontend.md` (how the engine picks events). Read them before your first change; this file is the short version, plus what is specific to this story.

## Workflow

After every change:

1. `npx storylines check .`: compiles the story and reports mistakes the compiler can't see: variables read but never set (usually a typo), variables set but never read, unknown resources or storylines, `+=` on a variable never initialised, repeatable events that may loop. Fix every error. Warnings can be legitimate (a flag for content not written yet); say so when you leave one.
2. `npx storylines play . 0 1 0`: plays the story in the terminal, choosing the first action, then the second, then the first. It prints each event's text and, at the end, the choices available. Use it to walk through what you wrote. The same choices always replay the same path. After each choice, it prints what changed in the state (`r.vivres: 190 → 130`, `g.cuisinier: (unset) → "goupil"`), and under an event's title what its `on_display` changed. `--state` prints the whole final state.
   - `--only-last` prints only the last event and the choices available; `--from storyline/event` starts printing at the first display of that event. No need to cut the output by hand.
   - `--set` changes the initial state before playing, to try a variant of an event without replaying the whole path: `npx storylines play . --only-last --set g.chapitre=embarquement --set s.embarquement.etape=5 --set g.cuisinier=goupil --set r.vivres=190 1` plays the loading scene with Goupil aboard, and shows what follows the second choice (set `g.chapitre`, or the first event of the story matches again). Any operation works (`--set 'r.vivres += 10'`); a value that isn't a number, `true`, `false` or `null` is read as text. The variable's storyline must exist.
3. `npx storylines chart . summary.json chart.html` explores every path, and lists the endings reached and the events never reached. It can take minutes on a big story.

Locally, `node_modules/storylines` is an `npm link` to `~/src/storylines`, the engine's repository: after changing the engine, run `npm run build` there. `npm install` replaces the link: run `npm link storylines` again afterwards. `package.json` still pins the published version, which the CI uses.

The author reads the story with `npx storylines local .` (http://localhost:3000/). Every push to the main branch publishes it on GitHub Pages, provided `storylines check .` reports no errors. Every push and pull request also uploads the chart (`chart.html`), linked from the summary page of the "Check and chart" run.

## Files

- `storyline.config.yml`: title, locale, description and resources (the values always shown to the reader; `min` and `max` keep a number within bounds, e.g. health between 0 and 100).
- `storylines/<storyline>/<event>.md`: one file per event, grouped by storyline (a narrative arc). Names are lowercase slugs: `olafur_missing/introduction_2.md`. A prefix like `01-` orders files and folders without being part of the slug: `01-embarquement/02-recrutement.md` is the event `recrutement` of the storyline `embarquement`. Number events in reading order, with leading zeros.
- `storylines/<storyline>/README.md`: notes about a storyline, ignored by the compiler. Any other `.md` file whose name isn't a slug fails the compilation.

## Event format

```markdown
---
trigger:
  condition: sl.scouts_sent AND NOT sl.scouts_back
on_display:
  - sl.scouts_back = true
  - r.population -= 1
actions:
  "[Listen to their story]":
    operations:
      - sl.listened = true
  "We have no time for this.":
    condition: r.happiness > 5
    operations:
      - r.happiness -= 2
    text: The scouts lower their eyes and walk away.
  "[Continue]":
---

The scouts come back at dusk. One of them is missing.

« Captain, there are others in this forest. »
```

- **Trigger**: every event has one. Among the events whose condition is true, the highest `weight` wins (default 1); ties go to the first event in alphabetical storyline/event order. There is no randomness.
- **Events are shown only once**, unless `repeatable: true`.
- **`on_display`** operations run when the event is shown; action **`operations`** run when the action is picked. An action with nothing under it (`"[Continue]":`) just moves on.
- To show what a choice does ("The whip cracks. The men look away."), give the action a **`text`**: it is displayed after the click, before the next event. No need for a follow-up event and a flag, unless the consequence offers new choices.
- **An event without actions ends the story.**
- A trigger without `condition` always matches. The final event is usually `storylines/end/end.md` with `weight: 0` and no condition: it is picked once nothing else matches. If nothing matches at all, the engine stops with "No more events available".
- The text is Markdown. `--` becomes –, `...` becomes …, and for French (`fr_FR`) non-breaking spaces are added before `!?:;»` and after `«`: write plain spaces, never `&nbsp;`.
- To show a value from the state, write `{{ r.gold }}` or `{{ sl.captain_name }}` in the text (only state accesses). To show text under a condition: `{% if sl.met AND r.gold > 10 %}`…`{% elif sl.met %}`…`{% else %}`…`{% endif %}`, with the same conditions as triggers. Prefer this to a near-duplicate event when only a sentence changes.

## Conditions and operations

- Variables: `g.x` (global, shared by all storylines), `sl.x` (the current storyline), `s.other.x` (another storyline), `r.x` (resources, declared in the config).
- Conditions: `sl.a AND (r.gold > 10 OR NOT g.b)`, `"Olrik" IN g.officers`. Comparisons: `== != > < >= <=`, `IN`, `NOT IN`. A variable on its own means `== true`.
- Operations: `sl.a = true`, `r.gold -= 10`, `g.count ||= 0` (set only if missing), `APPEND "Olrik" TO g.officers`, `REMOVE "Olrik" FROM g.officers`.
- Conditional operations: add `IF condition` after any operation to apply it only when the condition holds at that moment: `g.humanite -= 1 IF sl.revele`, `sl.jury += 2 IF "come" IN g.secrets_decouverts`.
- An action's `condition` hides it; its `enabled` condition shows it greyed out, a choice the reader sees but can't make (`enabled: r.vivres >= 10`). Keep at least one visible action enabled, or the story stops with an error.
- Shown to the reader with the resource changes: `NOTE "You hired a bodyguard"` emphasizes a big decision; `CHARACTER "Olrik" "One-eyed mercenary"` adds Olrik to the character index, or updates the description. Keep NOTE for decisions that matter, not for every action. Conditions can't read the index: set `sl.olrik_met` too if an event needs it.
- A variable never set is "missing": `sl.a` is false, `NOT sl.a` is true, and `sl.a == null` is true. To test that a text variable was never set, write `g.chapitre == null`, not `NOT g.chapitre` (a lone variable means `== true`, so `NOT g.chapitre` stays true once it holds a string). `+=` on a missing variable crashes: initialise it with `=` or `||=` first.
- YAML reads the line first: a condition or operation **starting with a quote** must be quoted as a whole: `condition: '"Olrik" IN g.officers'`.

## Conventions

- **Keep weights below 100 almost everywhere**: storyline openings and steps alike, chained by `sl.` flags (`sl.listened`) or a step counter (`sl.step == 3`). Use `weight` to order events that match at the same time. **Use a weight of 100 or more for interrupts**: events that must cut in whatever is going on (famine, thirst, mutiny, shipwreck, the end). **Use 200 + the usual weight for an event that must directly follow the previous one** (a scene in several events: the dinner, the slave ship), so that no interrupt cuts it; the first event of the sequence keeps its usual weight, unless a follower would otherwise overtake it on the same step.
- Use `sl.` for what only matters to the storyline, and `g.` for facts other storylines react to (`g.has_church`). Document the `g.` flags a storyline sets or reads in its `README.md`.
- Name flags after what happened, as booleans: `sl.scouts_sent`, `g.has_fortifications`.
- Actions: **speech is plain text**, written as the character's words (`"We have no time for this."`); **physical actions go between brackets** (`"[Listen to their story]"`).
- Dialogue is a plain paragraph between « », not a blockquote: keep `>` for quoted documents (letters, inscriptions).
- Keep conditions on one line.

## Cette histoire

`README.md` est le pitch de l'histoire. Les notes d'écriture sont dans `notes/` : **lis ce qui peut concerner la question en cours.**

**Commence toute session par lire les notes et les README des arcs, sans exception**, même si la question paraît générale ou sans rapport avec l'histoire : lance cette commande avant toute réponse.

```sh
tail -n +1 notes/*.md storylines/*/README.md
```

La sortie dépasse la limite de l'outil : seul un aperçu s'affiche, et le reste est enregistré dans un fichier (« Output too large… saved to »). **Lis ce fichier en entier avant de répondre** : l'aperçu ne contient que le début de la première note.

- `notes/personnages.md` : le capitaine, l'équipage, l'armateur, les passagères, et les **secrets** à ne pas révéler trop tôt.
- `notes/navire.md` : la _Sainte Bénédicte d'Angers_ et le naufrage passé.
- `notes/monde.md` : la magie, le voyage, le comptoir.
- `notes/style.md` : narration, ton, voix des personnages, format des événements. **À relire avant d'écrire.**
- `notes/equilibrage.md` : durée des étapes, variations de ressources par choix, défaites. **À suivre pour tout chiffre.**
- `notes/come.md`, `notes/lhuillier.md`, `notes/vernier.md` : les fils d'intrigue qui traversent les chapitres (voir plus bas).
- `storylines/<arc>/README.md` : le détail de chaque arc (étapes, personnages propres, drapeaux, points ouverts).

**Tant que les sections ci-dessous et les README des arcs sont incomplets, n'écrivez aucun événement.** Interrogez d'abord l'auteur pour les remplir, une ou deux questions à la fois, en proposant des réponses quand il hésite. Notez les réponses ici ou dans `notes/`.

### Prémisse et ton

- En français, narré à la première personne, au présent : le narrateur est le capitaine de la Pierre Grisse, que le lecteur incarne. Les personnages le vouvoient.
- Grave et sobre : un drame humain, pas de cape et d'épée. L'histoire explore les côtés sombres de l'âme humaine, et la difficulté de survivre en restant humain, intrinsèquement bon.
- La magie est ambiguë, jamais confirmée (voir `notes/monde.md`).

### Personnages

Kerbrat (second), Ballu « la Bise » (bosco), Lhuillier (chirurgien), frère Côme (aumônier), Petit-Louis (mousse), le cuisinier (Piquet ou Goupil), l'artificier (Vargas ou Mauduit), Daubigny (armateur), les passagères Marguerite Lestang, Jeanne Rivière et Solange Ozanne, Vernier « l'Avocat » (repris de justice, antagoniste du voyage aller). Détail et secrets dans `notes/personnages.md`.

### Ressources

Valeurs toujours affichées au lecteur. Les valeurs de départ sont provisoires ; vivres, eau et équipage sont fixés par les choix de l'embarquement. Chaque étape des arcs principaux consomme des jours de vivres et d'eau ; chaque ressource peut mener à une défaite (voir `notes/equilibrage.md`).

- `r.vivres` : jours de nourriture. Baisse chaque semaine, avec les rats, un cuisinier ivrogne. Monte par la pêche, au comptoir, par le pillage.
- `r.eau` : jours d'eau douce. Baisse chaque semaine, avec les tonneaux croupis. Monte par la pluie, une aiguade à terre (risquée).
- `r.moral` (0–100) : humeur de l'équipage. Baisse avec les punitions, la faim, les présages, les injustices. Monte avec les rations de vin, une fermeté juste, la bonne cuisine. **À 0 : mutinerie.**
- `r.coque` (0–100) : état du navire. Baisse avec les tempêtes, les combats, le détroit. Monte avec les réparations, qui coûtent du temps et des hommes. **À 0 : naufrage.**
- `r.cargaison` (0–100) : part de ce que le comptoir attend (poudre, vin, outils, semences). Fixée par le chargement, contre les vivres et l'eau. Baisse quand on y puise contre la famine ou la soif, ou en cas de pillage ; ce qui manque se paiera au comptoir.
- `r.equipage` : nombre d'hommes à bord. Les morts pèsent concrètement ; colons et mutins du comptoir le font varier.

Variable cachée : **`g.humanite`**, jamais affichée (l'afficher en ferait un score à optimiser et tuerait le dilemme). Baisse quand le capitaine abandonne un homme, fouette, ment ; monte quand il épargne, partage. Décide de la tonalité des fins et de la façon dont les remords se manifestent.

Variable cachée : **`g.influence_vernier`**, l'emprise de Vernier sur l'équipage pendant le voyage aller. Monte quand le capitaine paraît faible, injuste ou échoue ; baisse quand il tient tête à Vernier avec justesse. Décide du sort de Vernier à la fin de `cote_espagnole`.

### Storylines

Une ligne par storyline : de quoi elle parle, quand elle commence, quels drapeaux `g.` elle pose.

Arcs principaux, enchaînés par `g.chapitre`, qui vaut le nom de l'arc en cours (`"embarquement"`, `"atlantique"`, `"detroit"`, `"cote_espagnole"`, `"comptoir"`). Le premier événement de `embarquement` le pose à `"embarquement"` ; le dernier événement de chaque arc le passe à l'arc suivant. Les drapeaux `g.` restent réservés aux faits auxquels d'autres arcs réagissent (`g.or_charge`, `g.secret_diner`…).

- `embarquement` : choix du cuisinier, de l'artificier, des vivres, du nombre d'hommes. Commence l'histoire. Pose `g.cuisinier`, `g.artificier` ; initialise `g.chapitre`, `g.humanite`, `g.influence_vernier` et `g.secrets_decouverts` (les secrets que le capitaine a appris en entier, pour les fins).
- `atlantique` : prise en main du navire, premières tensions, montée de Vernier. Pose `g.secret_diner`.
- `detroit` : le passage de Magellan, temps fort dangereux pour la coque et les hommes. Ajoute `"ballu"`, `"jeanne"` et `"solange"` à `g.secrets_decouverts`.
- `cote_espagnole` : remonter la côte en évitant la marine et les postes de garde ; le sort de Vernier s'y règle.
- `comptoir` : dernier arc. L'arrivée, la colonie devenue monstre sous un Espagnol renégat, le secret de Marguerite, l'or, et ce que le capitaine écrit en France, qui décide de l'épilogue. Pose `g.or_charge`. Pas de voyage de retour.
- `crises` : les interruptions répétables, famine et soif, dans n'importe quel chapitre après l'embarquement. Aucun drapeau `g.`.
- `end` : les fins.

Fins prévues : avant le comptoir, les défaites (l'équipage se mutine et le capitaine est tué ; le navire est détruit, équipage et capitaine meurent ; le navire dérive faute d'hommes, navire fantôme). Au comptoir, un épilogue selon ce que le capitaine écrit et l'or : rentrer cales chargées, rentrer sans rien, devenir pirates…

Fils d'intrigue : chacun suit un personnage ou un fil à travers plusieurs chapitres. **Ils n'ont pas de storyline propre** : leurs scènes s'écrivent dans les chapitres, déclenchées par l'étape (`sl.etape`), et par une condition si elles peuvent ne pas se produire (`g.artificier == "vargas"`). Leur état reste en `sl.` dans le chapitre où il naît, lu par les chapitres suivants en `s.<chapitre>.` (`s.atlantique.chantage`) ; pas besoin de `g.`. Chaque fil est décrit de bout en bout dans `notes/<fil>.md`, qui dit dans quel chapitre et à quelle étape s'écrit chaque scène. On écrit d'abord le fil principal, jouable de bout en bout ; les intrigues s'y greffent ensuite.

Les petits événements du quotidien (rats, tonneaux croupis, pluie, pêche, bagarre, maladie, frasques du cuisinier) sont uniques et s'écrivent **dans les chapitres**, intercalés entre les étapes par leur condition et leur `weight`. Seules la famine et la soif sont répétables (voir `notes/equilibrage.md`).

- `notes/come.md` : le secret de frère Côme (pas ordonné), le chantage de Vernier, l'extrême-onction.
- `notes/lhuillier.md` : le chirurgien, Jeanne et son haut mal, son alcool, et son frère mort lors du naufrage passé, jusqu'à la confrontation.
- `notes/vernier.md` : le faux du naufrage (la baraterie de patron), et son tribunal à la fin de `cote_espagnole`.

Le naufrage passé n'est pas un fil à part : ses souvenirs et remords s'écrivent dans les chapitres, comme `atlantique/cauchemar`.
