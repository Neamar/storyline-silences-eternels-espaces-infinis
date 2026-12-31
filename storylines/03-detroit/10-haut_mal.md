---
trigger:
  # Suite directe du Saint-Elme, si le capitaine a laissé faire Lhuillier
  condition: sl.lhuillier_a_soigne_jeanne
  weight: 201
on_display:
  - APPEND "jeanne" TO g.secrets_decouverts
actions:
  "Son secret sera le mien.":
    text: |
      Lhuillier hoche la tête, lentement. Il se lève, et s'arrête à la porte.

      « Vous savez garder un secret, capitaine. Je le sais depuis longtemps. »

      Il sort avant que j'aie pu lui demander ce qu'il veut dire.
  "Son mari a le droit de savoir ce qu'on lui envoie.":
    operations:
      - sl.mari_de_jeanne_sera_prevenu = true
      - g.humanite -= 1
    text: |
      Lhuillier me regarde longtemps, comme on regarde un malade dont on vient de comprendre le mal.

      « Le droit. Oui. Les maris ont tous les droits. »

      Il reprend sa trousse, et sort sans me saluer.
---

Au petit jour, Lhuillier frappe à ma porte. Il n'a pas dormi ; il a encore les mains sales de la nuit.

Il s'assied sans que je l'y invite, ce qu'il ne fait jamais.

« Ce n'est pas le diable, capitaine. C'est le haut mal. Les Romains l'appelaient le mal des comices : quand un homme tombait ainsi au forum, on renvoyait l'assemblée, de peur d'un mauvais présage. Hippocrate a écrit, il y a deux mille ans, que cette maladie n'était pas plus sacrée qu'une autre. Personne ne l'a cru. Personne ne le croit encore. »

Il se tait un moment.

« Elle l'a depuis l'enfance. Les crises reviennent quand elle a peur, quand elle a soif, quand elle ne dort pas. Elle l'a caché à tout le monde, et d'abord à son mari. Un mari épousé par procuration, qui ne l'a jamais vue. S'il l'apprend, il peut la renvoyer en France. Ou la faire enfermer. »

Il regarde ses mains. Elles tremblent un peu.

« Le flacon brun, c'est du laudanum. Le sien. Je n'y touche pas. »

Il relève les yeux vers moi.

« Je vous demande de vous taire, capitaine. Devant l'équipage, devant frère Côme, et devant son mari, quand nous serons arrivés. »
