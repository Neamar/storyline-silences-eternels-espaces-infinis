---
trigger:
  # Après le troisième reniement et le chant du coq
  condition: sl.onction == 4
  weight: 204
actions:
  "Ce canot, mon frère. Je m'y suis sauvé, et j'ai laissé mes hommes.":
    operations:
      - APPEND "come" TO g.secrets_decouverts
      - g.humanite += 1
    text: |
      Il retire sa main du plat-bord.

      Je lui dis la tempête, ce navire que j'ai cru perdu, les deux couples de passagers, et la femme qui écope. La main qui s'accroche, et qui lâche. Puis le cabinet de Daubigny, la plume, « fortune de mer ». Ma signature. Je ne l'avais jamais dit à voix haute, pas même à ma femme. C'est plus court que je croyais.

      Côme ne pleure plus. Il m'écoute comme on écoute au confessionnal, les yeux baissés.

      Puis c'est son tour. Un couvent, pendant les guerres. Les huguenots dans la chapelle, qui lui tendent une hostie consacrée : si ce n'est que du pain, prouve-le. Il l'a jetée par terre, et l'a piétinée. Ses frères sont morts en refusant.

      « Je n'ai jamais cessé de croire, capitaine. C'est le pire. L'hostie que {{ sl.mourant }} attendait, son viatique, je ne peux lui donner. Je la sens encore sous mon pied. »

      Nous redescendons ensemble. Côme s'agenouille près du hamac. Il ne dit pas les prières du rituel. Il prie en français, à voix basse, avec ses mots à lui, comme un homme prie pour un autre.

      {{ sl.mourant }} s'éteint à l'aube.
  "[Poser la main sur son épaule]":
    text: |
      Je ne dis rien. Il pleure longtemps. Il ne dit rien de plus, et je ne demande rien.

      Nous redescendons ensemble. Côme s'agenouille près du hamac. Il ne dit pas les prières du rituel. Il prie en français, à voix basse, avec ses mots à lui, comme un homme prie pour un autre.

      {{ sl.mourant }} s'éteint à l'aube.
---

En l'entendant, Côme lève les yeux vers les barrots, comme s'il pouvait voir à travers. Son visage se défait.

Il monte l'échelle en trébuchant. Je le suis.

Sur le tillac, la nuit est froide.{% if sl.route == "cote" %} La côte n'est qu'une masse noire, sans une lumière.{% else %} Autour de nous, rien que la mer.{% endif %} Côme s'est arrêté contre le canot, une main sur le plat-bord. Il pleure, les épaules secouées, sans bruit.

« Je ne suis pas prêtre, capitaine. Je ne l'ai jamais été. »

Il attend que je dise quelque chose. Sa main est toujours posée sur le canot. Il ne sait pas.
