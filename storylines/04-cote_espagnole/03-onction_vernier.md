---
trigger:
  # Troisième reniement, si le capitaine a demandé à Côme « Pourquoi pas vous ? »
  condition: sl.onction == 3
  weight: 203
actions:
  "Lisez les prières, Vernier.":
    operations:
      - g.influence_vernier += 2
    text: |
      Vernier pose son écritoire sur un tonneau, et s'agenouille près du hamac, d'un seul mouvement, comme s'il l'avait fait toute sa vie.

      « _Proficiscere, anima christiana, de hoc mundo…_ »

      Il a une belle voix, grave, qui porte sans qu'il l'élève. Son latin ne bute sur aucun mot. Dans les hamacs, des hommes se signent.

      Frère Côme n'a pas bougé. Son chapelet est toujours serré dans son poing.

      Quand Vernier se relève, il époussette ses genoux.

      {{ sl.mourant }} s'éteint à l'aube.
  "Remontez, Vernier. On n'a pas besoin de vous ici.":
    operations:
      - g.influence_vernier += 1
    text: |
      « Comme vous voudrez, capitaine. »

      Il remonte l'échelle lentement, une marche après l'autre. Tout l'entrepont le regarde partir.

      Côme laisse échapper son souffle. Il rouvre son bréviaire, et cette fois il lit : vite, à voix basse, des mots que le mourant ne peut pas entendre. Il a échappé à la question. Il ne me regarde plus.

      {{ sl.mourant }} s'éteint à l'aube. Au matin, l'entrepont répète que le capitaine a renvoyé le seul qui voulait prier.
  "[Me taire, et regarder Côme]":
    operations:
      - sl.onction = 4
    text: |
      Je ne dis rien. Je regarde Côme. Vernier suit mon regard, et attend, lui aussi.

      On n'entend plus que le souffle de {{ sl.mourant }}.

      Côme se lève d'un coup.

      « Je suis prêtre ! Je n'ai pas besoin d'un faussaire pour faire mon office ! »

      Le cri court d'un bout à l'autre de l'entrepont. Dans les hamacs, des têtes se lèvent.

      Vernier ne répond pas tout de suite. Puis il s'incline.

      « Comme vous voudrez, _mon père_. »

      Il remonte. Côme reste debout, les mains vides. Il ne fait pas un pas vers le mourant.

      Il n'est pas encore l'aube. Quelque part dans la nuit, un coq chante.
---

Vernier descend l'échelle sans bruit, son écritoire sous le bras. Il s'arrête au pied du hamac, et regarde tour à tour le mourant, puis Côme, et le chapelet serré dans son poing.

« Je viens voir mon client. »

Il a un regard pour le testament, glissé sous la couverture. Puis il se tourne vers Côme.

« Le frère a l'air las. Besoin d'un clerc, mon frère ? Je sais les prières des agonisants. On les entend souvent, dans les cachots, la veille des pendaisons. »

Côme ne répond pas. Il ne me regarde pas non plus.
