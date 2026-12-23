---
trigger:
  condition: sl.etape == 8
on_display:
  - sl.etape = 9
  - g.chapitre = "atlantique"
actions:
  "Hissez les voiles.":
    text: |
      La misaine tombe, se gonfle, claque. Le navire s'ébranle, lourd de tout ce qu'on lui a confié. Paimbœuf glisse le long du bord, puis la pointe de Saint-Nazaire, puis plus rien que la mer, grise sous le ciel gris.

      {% if sl.vernier_aux_fers %}

      Quand la côte n'est plus qu'un trait, je fais monter Vernier de la cale. Ballu lui ôte ses fers. Vernier se frotte les poignets, et me sourit.

      > « La mer, capitaine. Vous êtes un homme de parole. C'est rare, par les temps qui courent. »

      {% endif %}

      Belle-Île est à un jour de mer. Le pli de Daubigny attend dans mon coffre.
---

Au matin, le vent a tourné à l'est. Un vent de terre, sec et froid, qui pousse vers le large : celui qu'on attendait.

Tout l'équipage est sur le tillac, tête nue. Frère Côme s'avance au pied de la dunette, un rameau de buis à la main, et bénit chaque cordage, chaque tonneau, chaque homme, deux fois plutôt qu'une. Son latin roule, ardent. Les passagères prient à voix basse. Lhuillier regarde ailleurs.

{% if sl.vernier_aux_fers %}

De la cale monte une voix qui donne les répons mieux que personne : celle de Vernier.

{% else %}

Vernier, je le remarque, connaît les répons mieux que personne.

{% endif %}

{% if g.artificier == "vargas" %}

À l'_amen_, Vargas met le feu à la couleuvrine de bâbord. Le coup part à l'instant exact, roule sur l'estuaire et fait rire les mouettes jusqu'à Paimbœuf. Vargas salue, comme au théâtre. Quelques hommes applaudissent.

{% else %}

À l'_amen_, rien. Mauduit devait tirer le coup de partance, mais il n'a pas entendu la fin de la prière. Kerbrat doit traverser le pont pour lui taper sur l'épaule ; le coup part enfin, si tard que tout le monde sursaute. Mauduit, lui, hoche la tête, satisfait de sa poudre.

{% endif %}

Du coin de l'œil, je vois Petit-Louis tirer la manche de Ballu et montrer la poupe du doigt.

> « Elle pleure, la dame ? »

Sur la statue de sainte Bénédicte, repeinte de frais, une longue traînée rouge descend de l'œil jusqu'au menton. Les hommes se signent. Un murmure court d'un bout à l'autre du tillac.

> « C'est la pluie de cette nuit, dit frère Côme d'une voix forte. La pluie, et la peinture fraîche. Rien d'autre. »

Je veux bien le croire. Personne ne l'essuie, pourtant.
