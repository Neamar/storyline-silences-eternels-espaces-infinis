---
trigger:
  condition: sl.etape == 11
on_display:
  - sl.etape = 12
actions:
  "[Soulever la bâche]":
    operations:
      - APPEND "solange" TO g.secrets_decouverts
    text: |
      Je glisse la main sous le bord de la toile. La respiration s'arrête net. Je soulève la bâche.

      Vernier est assis au fond du canot, le dos contre le banc, sa veste ouverte. Contre lui, enroulée dans le châle, Solange Ozanne. Elle ne baisse pas les yeux. Elle me regarde, comme elle regarde tout le monde : avec un peu d'ironie, et sans peur.

      Vernier, lui, sourit.

      « Il y a de la place, capitaine. Il y en a toujours eu pour vous, dans un canot. »

      Je laisse retomber la bâche. Quand je retourne à la dunette, mes mains tremblent, et ce n'est pas le froid.
  "[M'éloigner sans bruit]":
    text: |
      Je recule d'un pas, puis d'un autre, et je retourne à la dunette. Je ne me rassois pas près du canot, cette nuit-là.

      Au matin, la bâche est lacée comme Ballu la lace, de l'extérieur, et toutes les passagères sont à leur place.
  "Holà, la bordée ! Une lanterne, au canot !":
    operations:
      - APPEND "solange" TO g.secrets_decouverts
      - r.moral += 5
      - g.humanite -= 1
      - g.influence_vernier += 1
    text: |
      Les deux hommes de quart accourent, la lanterne haute ; derrière eux, l'entrepont se vide. On arrache la bâche.

      Dans la lumière jaune, Vernier se lève sans hâte, et reboutonne sa veste. Solange Ozanne reste assise au fond du canot, le châle serré sur sa chemise, et vingt hommes la regardent.

      Elle se lève à son tour, enjambe le plat-bord du canot, et traverse le tillac jusqu'à sa cabine, sans courir, droite. Personne ne s'écarte pour la laisser passer. Quelqu'un siffle.

      Dès le lendemain, l'équipage ne jase plus sur le capitaine et ses passagères. Il jase sur « l'Avocat », qui a eu la bourgeoise, et on le regarde avec quelque chose qui ressemble à du respect.

      Vernier passe près de moi, et parle sans tourner la tête.

      « Vous venez de vous faire une ennemie, capitaine. Et ce n'est pas moi. »
---

La nuit, au mouillage, je ne dors pas. Je ne dors plus beaucoup depuis l'entrée du détroit.

Je monte sur le tillac, et je vais m'asseoir près du canot, comme souvent. Je vérifie ses saisines, je compte ses avirons. Je connais ses défauts. Je sais combien d'hommes il peut porter ; je l'ai appris une nuit, il y a longtemps.

La bordée de quart somnole à l'avant, roulée dans les voiles. La neige tombe sans bruit.

La bâche du canot est lacée de l'intérieur.

Je m'arrête. Sous la toile, on respire. Deux souffles, l'un plus lent que l'autre. Un chuchotement, puis un rire étouffé, un rire de femme, qu'on arrête d'une main.

{% if s.atlantique.liaison_devinee %}

Je connais ce rire. Je n'ai pas besoin de soulever la toile pour savoir qui est dessous. Je le sais depuis le jour où Vernier a répété devant l'équipage ce que j'avais dit à ma table, et où Solange Ozanne a baissé les yeux.

{% elif s.atlantique.passageres_rationnees %}

Un pan de châle dépasse de la bâche, coincé dans un nœud. Je l'ai déjà vu : la nuit de la tasse d'eau, sur les épaules de Solange Ozanne.

{% else %}

Un pan de châle dépasse de la bâche, coincé dans un nœud. Dans la nuit, je ne saurais dire à qui il appartient.

{% endif %}
