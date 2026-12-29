---
trigger:
  condition: sl.etape == 2
on_display:
  - sl.etape = 3
actions:
  "[Engager Goupil]":
    operations:
      - CHARACTER "Noël Goupil" "Le cuisinier, maigre et propre."
      - g.cuisinier = "goupil"
      - r.moral -= 10
      - r.vivres += 5
    text: |
      Goupil s'incline, essuie sa cuillère et la range dans sa poche. Kerbrat inscrit son nom avec, me semble-t-il, un certain soulagement.

      Ballu, lui, vide la marmite de Piquet jusqu'à la dernière goutte avant de la rendre.
  "[Engager Piquet]":
    operations:
      - CHARACTER "Anselme Piquet" "Le cuisinier, génie de la marmite."
      - g.cuisinier = "piquet"
      - r.moral += 15
      - r.vivres -= 5
    text: |
      Piquet lève sa gourde à ma santé, et boit. Puis à la santé du navire. Et à la santé de sainte Bénédicte. Kerbrat inscrit son nom sans un mot.

      Le soir, la nouvelle a fait le tour du quai : à bord de la _Sainte Bénédicte_, on mangera bien.
---

Il faut un cuisinier pour l'expédition. Deux hommes se sont présentés ; Kerbrat les a fait venir à la taverne.

Le premier est arrivé en avance. Noël Goupil est maigre, propre, le tablier plié sous le bras. Il a fait trois campagnes aux Terres-Neuves, et il récite ses rations comme un comptable : tant de biscuit par homme et par jour, tant de lard le dimanche, les fèves comptées.

« Pas un homme n'est mort de faim sur mes navires, capitaine. »

Il nous a préparé un brouet de fèves et de lard. Ballu y goûte, repose sa cuillère et grommelle :

« Ni de plaisir, j'imagine. »

L'autre arrive en retard, une marmite dans les bras, et l'haleine de quelqu'un qui commence la journée au vin. Anselme Piquet pose sa marmite sur la table et soulève le couvercle. L'odeur fait taire la taverne : poisson, oignon, beurre, une herbe aromatique que je ne reconnais pas. Le ventre de Ballu émet un gargouillis sonore. Kerbrat se penche presque malgré lui et renifle.

Piquet sourit.

« Une cotriade ! Avec du poisson d'hier et trois sous d'oignons, capitaine. Donnez-moi votre cale, et vos hommes vous suivront en enfer. »

Pendant que Piquet sert la taverne, Kerbrat me glisse à voix basse :

« On l'a débarqué à La Rochelle, l'an passé. Le vin des hommes disparaissait. »
