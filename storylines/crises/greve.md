---
trigger:
  # Le moral tombe à 0 une première fois ; la seconde fois, c'est la mutinerie (end/mutinerie, poids plus faible)
  condition: r.moral <= 0 AND g.chapitre != null
  weight: 120
actions:
  "Double ration de vin ce soir. Et repos demain.":
    enabled: r.cargaison >= 5
    operations:
      - r.cargaison -= 5
      - r.moral += 15
      - g.influence_vernier += 1
    text: |
      Un murmure passe sur le tillac, puis les hommes se lèvent, un à un, sans se presser. Ils ne me regardent pas. Ils regardent Vernier.

      Le soir, on boit le vin du comptoir à l'avant, et on chante. Ils ont appris aujourd'hui qu'il suffit de s'asseoir.
  "[Faire fouetter le meneur]":
    operations:
      - r.moral += 10
      - g.humanite -= 2
      - g.influence_vernier += 1
    text: |
      Ballu l'attache lui-même au pied du grand mât. Douze coups. {% if s.embarquement.repris_de_justice %}Jacquot{% else %}Le gabier{% endif %} ne crie qu'au septième.

      Quand c'est fini, les hommes montent dans les vergues sans un mot. Ils obéissent ; pas par choix, mais parce qu'ils ont peur. Ce n'est pas la même chose, et chacun à bord le sait.

      Vernier n'a pas bougé. Il regarde le meneur comme on regarde une pièce perdue au jeu, sans regret : il en a d'autres.
  "Chacun aura sa part de ce que nous rapporterons du comptoir. Je le jure.":
    operations:
      - sl.part_promise = true
      - r.moral += 20
      - g.influence_vernier += 1
    text: |
      Les hommes se regardent. Une part : ils n'en ont jamais eu. Ils se lèvent.

      Kerbrat attend qu'ils soient en haut.

      « Ce que nous rapporterons appartient à monsieur d'Aubigny, capitaine. »

      Je le sais. Vernier aussi le sait : je l'entends rire doucement, en remontant vers l'avant.
  "Maître Vernier, vous avez quelque chose à dire, je crois.":
    operations:
      - r.moral += 20
      - g.influence_vernier += 3
    text: |
      Vernier ne se fait pas prier. Il décroise les bras, avance d'un pas, et se tourne vers les hommes, pas vers moi.

      « Mes amis, le capitaine vous a entendus. Un capitaine qui entend, c'est rare : ne le fâchons pas. Remontez. Et s'il oublie, je me souviendrai pour lui. »

      Les hommes se lèvent, et montent dans les vergues.

      Il me salue, poliment. Les hommes ont repris le travail, mais ce n'est plus moi qu'ils écoutent.
---

La cloche pique le changement de quart. Personne ne bouge.

Les hommes sont assis sur le tillac, le dos aux pavois, les bras sur les genoux. Ils ne crient pas. Ils m'attendent.

{% if s.embarquement.repris_de_justice %}
Jacquot se lève. C'est lui qui parle ; on voit qu'il a répété.
{% else %}
Un gabier se lève. C'est lui qui parle ; on voit qu'il a répété.
{% endif %}

« On ne refuse pas de servir, capitaine. On refuse de crever. »

Derrière lui, un pas en retrait, Vernier a les bras croisés.

Ballu fait tourner la garcette entre ses doigts.

« Un mot, capitaine, et je les fais monter. »

Kerbrat, à côté de moi, ne quitte pas les hommes des yeux.

« Nous sommes trois. Ils sont tous les autres. »
