---
trigger:
  condition: sl.etape == 8
on_display:
  - sl.etape = 9
actions:
  "[Envoyer le canot]":
    operations:
      - sl.glace_ramenee = true
  "Laissez-la. Je ne risquerai pas la vie de mes hommes pour de la glace.":
    operations:
      - g.humanite += 1
    text: |
      Personne ne discute. Le bloc tourne lentement sur lui-même, sort de l'anse avec le reflux, et s'éloigne dans le chenal.

      Les hommes le regardent partir jusqu'à ce que le brouillard le prenne.
---

Un matin, au mouillage, un bloc de glace dérive dans l'anse : détaché d'un glacier, au fond du chenal, il est vert et bleu, gros comme une chaloupe, et le reste est sous l'eau.

Les hommes se pressent au plat-bord. Depuis dix jours, nous naviguons entre des montagnes de glace et des cascades, et les tonneaux sonnent de plus en plus creux.

« De l'eau douce, capitaine, dit Ballu. Plus qu'on n'en boira jamais. »

Kerbrat le regarde dériver.

« Ça se retourne, ces choses-là. »
