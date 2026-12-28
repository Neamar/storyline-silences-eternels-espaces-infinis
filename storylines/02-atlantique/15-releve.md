---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, grain suit
  condition: sl.etape == 15 AND sl.kerbrat_ecarte
  weight: 2
actions:
  "Reprenez votre quart, maître Kerbrat.":
    operations:
      - r.moral += 5
      - g.influence_vernier -= 1
    text: |
      « Bien, capitaine. »

      Il le dit comme il l'aurait dit à Belle-Île, sans rien de plus. Il monte à la barre, relève le timonier, et donne le cap.

      Ballu le regarde faire, puis se tourne vers moi. Il ne dit rien, mais porte la main à son bonnet.

      Je descends dans ma chambre, et je dors jusqu'au soir.
  "Reprenez votre quart. Ballu sera à vos côtés.":
    operations:
      - sl.kerbrat_surveille = true
      - r.moral -= 5
    text: |
      Kerbrat regarde Ballu. Ballu regarde le pont.

      « Bien, capitaine. »

      Désormais, à chaque quart du second, le bosco se tient à deux pas de la barre. Ils ne se parlent pas. Les hommes les regardent, et baissent la voix quand ils passent.

      À la relève, Ballu s'arrête devant moi.

      « Vous me faites garder l'homme qui m'a tiré de l'eau, capitaine. Je le ferai, mais ne me demandez pas d'aimer ça. »
---

Depuis que j'ai retiré ses quarts à Kerbrat, je prends les siens et les miens. Je dors tout habillé, par morceaux, entre deux coups de cloche.

Cette nuit, l'air est si lourd qu'on le boirait. Je m'assieds contre la lisse de la dunette, rien qu'un instant, le temps d'une ampoulette.

Un claquement de toile me réveille. Le ciel du sud a disparu derrière un mur noir, et la mer, sous le mur, est blanche d'écume. Le vent nous frappe avant que je sois debout. Le navire se couche ; la mer embarque par-dessus le plat-bord.

Kerbrat est déjà à la barre, en chemise, pieds nus. Personne ne l'a appelé.

« Carguez la grand-voile ! La barre au vent ! »

Ballu répète chaque ordre, d'une voix qui couvre la tempête. Les gabiers sont dans la mâture avant qu'il ait fini. La toile tombe, le navire se redresse, et file devant le grain.

Je suis debout, enfin, ruisselant. Je n'ai pas eu un mot à dire.

Un quart d'heure plus tard, le vent tombe aussi vite qu'il est venu. Quelques gouttes lourdes, et c'est tout. Kerbrat rend la barre au timonier, et redescend sans me regarder.

Au matin, tout le navire le sait. À l'avant, Vernier parle assez fort pour être entendu :

« Deux capitaines à bord, mes amis. Heureusement, l'un des deux ne dormait pas. »

Personne ne rit, mais personne ne le contredit non plus.

Je sais que la fatigue me ressaisira.

Je fais appeler Kerbrat. Il se tient devant moi, les mains dans le dos, et attend. Il ne demandera rien.
{% if sl.kerbrat_soupconne %}

Il y a trois jours, devant la file de l'eau, je l'ai regardé comme on regarde un traître. Cette nuit, il a sauvé mon navire.

{% endif %}
