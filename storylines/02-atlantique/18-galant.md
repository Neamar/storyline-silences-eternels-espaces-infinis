---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, après vergue ; releve ou grain suit
  condition: sl.etape == 18 AND sl.passageres_rationnees
  weight: 3
actions:
  "[Laisser faire]":
    text: |
      Je recule d'un pas dans l'ombre du mât d'artimon. Vernier redescend l'échelle sans se presser, sa tasse vide à la main. En passant au pied de la dunette, il lève les yeux vers moi, comme s'il avait toujours su que j'étais là, et me salue.
  "Retournez à l'avant, Vernier.":
    text: |
      Vernier se retourne sans hâte, et me salue.

      « Je rendais à madame ce que le capitaine lui a pris. »

      Il redescend l'échelle, sa tasse vide à la main. Solange Ozanne a déjà refermé la porte de sa cabine.
---

La nuit, l'air ne fraîchit pas. Je fais les cent pas sur la dunette pour ne pas m'endormir, la bouche sèche comme tout le monde : depuis que l'eau est comptée, plus personne à bord ne dort vraiment.

Un pas monte l'échelle. C'est Vernier, sa tasse à la main. Il ne m'a pas vu.

Solange Ozanne est à la porte de sa cabine, en cheveux, un châle sur les épaules. Il ne dit rien. Il lui tend la tasse, pleine, sa ration du soir, à laquelle il n'a pas touché.

Elle boit sans le regarder, lentement, jusqu'à la dernière goutte. Puis elle lui rend la tasse, et leurs doigts restent un instant sur le même étain.
