---
trigger:
  # Suite directe de rafale, si le capitaine fait mouiller l'ancre
  condition: sl.ancre_mouillee
  weight: 203
actions:
  "[Descendre moi-même dans le canot]":
    operations:
      - sl.capitaine_au_canot = true
  "[Envoyer trois hommes avec le canot]":
    operations:
      - sl.canot_envoye = true
---

On largue l'ancre en catastrophe. Le câble file en fumant contre le bois, puis se tend d'un coup. Le navire tremble, vire, et s'arrête. Toute la coque crie et craque.

L'ancre tient. Pour combien de temps, personne ne le sait.

Ballu a déjà fait déborder le canot, une aussière nouée à l'arrière, qu'on filera depuis le bord.

Le Guen est toujours là, accroché à son espar, à trente brasses. Il nous a vus.
