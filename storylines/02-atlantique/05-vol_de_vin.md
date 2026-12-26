---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, jugement suit
  condition: sl.etape == 5 AND g.cuisinier == "piquet"
  weight: 2
actions:
  "Aux fers. Il sera jugé demain, devant tout l'équipage.":
    text: |
      Ballu traîne Hamon jusqu'aux fers, au pied du grand mât. Il chantonne avec nostalgie avant d'enfin s'endormir, la joue contre le pont.
---

Je suis réveillé en pleine nuit par des cris et des pas lourds sur l'échelle.

Ballu remonte de la cale en traînant un homme par le col : Hamon, un jeune matelot de Saint-Malo, de la bordée de quart. Il empeste le vin, sa chemise en est trempée, et il rit tout seul. En bas, à la lueur de la lanterne, je vois le tonneau des hommes, la cannelle arrachée. Le vin a coulé jusque dans le lest.

« Il devait être à la proue, capitaine, dit Ballu. Je l'ai trouvé couché sous le tonneau, la bouche ouverte. »

Piquet arrive en chemise de nuit, les cheveux en bataille.

« Je dormais, capitaine ! Comme un juste ! »

Lhuillier arrive le dernier, tout habillé, comme s'il ne s'était pas couché. Il reste dans l'ombre de l'échelle, et ne dit rien.

{% if sl.vin_sous_cle %}

Pourtant, le tonneau était à l'abri, dans la soute aux vivres, derrière une porte fermée à clé. Ballu l'a trouvée grande ouverte. La serrure n'a pas été forcée. Je regarde Kerbrat. Il porte la main à sa ceinture : la clé y est.

« Elle n'a pas quitté ma ceinture depuis que vous me l'avez confiée », dit-il.

Ballu regarde Kerbrat, puis détourne les yeux.

{% else %}

Tous les regards se tournent vers lui. Piquet lève les bras au ciel.

« Si c'était moi, il n'en resterait plus une goutte ! »

Quelques rires.

{% endif %}

Hamon, entre deux hoquets, proteste :

« C'est pas moi qui l'ai ouvert, le tonneau. Il coulait tout seul… J'allais pas laisser perdre ça… »

Vernier s'est glissé au premier rang, une couverture sur les épaules.

« Un voleur qui s'endort au pied de son larcin, capitaine ? Il faut être bien bête, ou bien innocent. »

Kerbrat ne lui accorde pas un regard.

« Abandon de quart, et vol. Ça se juge, capitaine. »
