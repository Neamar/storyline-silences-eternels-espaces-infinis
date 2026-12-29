# Détroit

Troisième arc : le passage du détroit de Magellan, temps fort dangereux pour la coque et les hommes. Commence avec `g.chapitre == "detroit"`, le passe à `"cote_espagnole"`.

Chenaux en labyrinthe, rafales tombant des montagnes, froid, feux sur les rives (la « Terre de Feu »).

## Étapes

1. **Le gibet de San Julián.** En longeant la côte patagonne, avant l'entrée du détroit (San Julián est par 49° sud, le cap des Vierges par 52°) : escale dans la baie où Magellan a pendu ses mutins ; une potence pourrie s'y dresse encore. Présage ambigu : avertissement aux mutins, ou au capitaine ? Vernier le commente. Frère Côme, qui parlait jusque-là contre les superstitions, prêche devant la potence une lecture qui sert Vernier : un châtiment pour les chefs qui trahissent. C'est le chantage qui parle (voir `notes/come.md`), mais le lecteur ne le sait pas encore.
2. **L'entrée, au cap des Vierges.** Attendre un vent favorable (vivres) ou forcer (coque).
3. **Le labyrinthe.** Brouillard, choix du chenal : se fier à Kerbrat, qui a déjà passé le détroit sur un navire espagnol (voir `atlantique`, étape « Kerbrat »), ou à son propre instinct. Risque d'échouage. Kerbrat est loyal : se fier à lui est le bon choix, mais le lecteur a des raisons d'en douter.
4. **Les feux sur la rive.** Rencontre avec les habitants : troquer eau et viande, fuir, ou les razzier comme le réclame Vernier. Pèse lourd sur `g.humanite`.
5. **La rafale.** Un homme à la mer : Le Guen, le vieux gabier né coiffé (voir `atlantique/superstitions`). Si sa coiffe a été jetée à la mer (`s.atlantique.coiffe_jetee`), l'équipage y voit la cause de sa chute, et le capitaine en porte la faute ; sinon, on s'étonne que la coiffe ne l'ait pas protégé. Jamais tranché. Le récupérer impose de mettre à l'eau l'unique canot, en écho direct au naufrage passé. Risquer des hommes pour un seul ? Y aller soi-même ? Un des grands moments de l'histoire.
6. **Le débouché sur le Pacifique.** Une mer « pacifique », d'un calme ironique. Passe `g.chapitre` à `"cote_espagnole"`.

## À reprendre de `atlantique`

- **Le flacon brun** (voir `notes/lhuillier.md`) : montrer Jeanne Rivière avec le flacon de laudanum que Lhuillier garde pour elle dans `atlantique/vergue`.
