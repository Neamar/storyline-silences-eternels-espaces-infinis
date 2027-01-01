---
trigger:
  condition: sl.etape == 1
on_display:
  - sl.etape = 2
  - r.equipage = 30
  - CHARACTER "Yves Kerbrat" "Mon second, un Breton de quarante ans avare de mots."
  - CHARACTER "Grégoire Ballu" "Le bosco, colosse à la main lourde que les hommes surnomment « la Bise »."
actions:
  "Gardez vos prisonniers. Je pars avec mes trente hommes.":
    operations:
      - r.moral += 10
    text: |
      Le prévôt hausse les épaules.

      « Comme il vous plaira. Vernier sera au mouillage à la nuit. »

      Kerbrat referme le registre. Ballu, qui n'a pas desserré les dents depuis l'aube, sourit.
  "Envoyez-moi vos quinze hommes.":
    operations:
      - r.equipage += 15
      - r.moral -= 10
      - g.influence_vernier += 2
      - sl.repris_de_justice = true
    text: |
      Les sergents les amènent avant le soir, enchaînés deux par deux. Sur le quai, les marins regardent ceux avec qui ils partageront l'entrepont. Personne ne dit rien.

      Ballu fait sauter les fers un par un, et répète à chacun la même phrase, le nez contre le sien :

      « Maintenant, c'est moi, la prison. »
---

Devant une taverne du quai, Yves Kerbrat a installé une table, un encrier et le rôle d'équipage. Mon second est breton, la quarantaine. Il me tend le registre sans un commentaire : la page est à moitié vide.

Debout derrière lui, maître Grégoire Ballu croise les bras. Mon bosco a la carrure d'une barrique et la main lourde ; les hommes l'appellent « la Bise », parce qu'on a froid dans le dos quand il passe.

« Trois sont revenus rendre leur avance ce matin, capitaine. Ils disent que ce navire mange ses hommes. »

Un homme s'approche de la table, lit le nom du navire en tête du registre, et repart sans un mot.

Kerbrat fait le compte des inscrits.

« Trente. Des bons. Mais si on en perd en route, on manœuvrera mal. »

Une agitation soudaine : le prévôt de Nantes fend la foule, deux sergents sur les talons. Il s'arrête devant nous.

« Capitaine. J'ai quinze hommes dans mes prisons que la ville serait heureuse de voir partir loin. Voleurs, braconniers, mauvaises têtes... Ils tiennent une corde aussi bien que d'autres. Autant que ce soit par la main là-bas que par le cou ici. »

Il laisse passer un temps.

« Et il y en a un seizième, Thibaut Vernier. Clerc de notaire, condamné pour faux : un homme instruit. Une barque vous le portera au mouillage, à la nuit. »

Il jette un œil vers les marchands espagnols, plus loin sur le quai.

« Le registre indique que vous partez pour les Antilles ? Je le crois volontiers. Tant que je le crois, tout le monde le croira. Ne refusez pas Vernier à votre bord. »
