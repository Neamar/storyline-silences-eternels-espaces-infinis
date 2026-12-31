---
trigger:
  condition: sl.etape == 2
on_display:
  - sl.etape = 3
  - r.vivres -= 5
  - r.eau -= 5
actions:
  "Nous attendrons le vent d'est.":
    operations:
      - r.vivres -= 10
      - r.eau -= 10
    text: |
      Nous mouillons à l'abri du cap, sur deux ancres. Le vent d'ouest souffle douze jours sans faiblir. La neige tombe, fond sur le pont, retombe. Les hommes ne quittent plus l'entrepont que pour leur quart, et {% if g.cuisinier == "piquet" %}Piquet{% else %}Goupil{% endif %} ne fait plus qu'une soupe par jour, pour économiser le bois.

      Chaque soir, Kerbrat monte sur la dunette, mouille son doigt, et redescend sans un mot.

      Le treizième matin, je suis réveillé par le silence. Plus un sifflement dans les haubans. Puis le vent revient, doux, de l'est, de la mer.

      Nous passons les deux goulets dans la journée, portés par la marée, sans toucher un seul banc.
  "Nous forcerons le passage.":
    operations:
      - r.coque -= 20
    text: |
      Nous entrons dans le premier goulet avec la marée montante, contre le vent, en tirant des bords d'une rive à l'autre. Il faut virer toutes les dix minutes ; les hommes ont les mains en sang sur les écoutes gelées.

      Au milieu du goulet, la marée tourne. Le courant nous prend par le travers, et nous jette sur un banc de galets. La quille racle, et n'en finit pas de racler. Le navire gîte, se redresse, repart. En bas, le charpentier crie qu'on fait eau.

      Nous passons le second goulet de nuit, à la sonde, en pompant. Au matin, le détroit s'ouvre devant nous, large et calme, comme si de rien n'était.

      Le charpentier me montre le bordé fendu sous la ligne de flottaison. Il ne dit rien. Il n'a pas besoin.
  "Vargas, calculez-nous votre marée.":
    condition: g.artificier == "vargas"
    operations:
      - r.vivres -= 2
      - r.eau -= 2
      - r.coque -= 10
    text: |
      Vargas passe deux nuits sur la dunette, à observer la lune et à couvrir de chiffres le dos d'une lettre. Au matin du troisième jour, il vient me trouver.

      « Dans deux heures, capitaine. Pas une minute avant. »

      À l'heure dite, la marée nous happe. Le navire file dans le premier goulet comme un bouchon dans une rigole, le vent dans le nez, sans qu'on ait besoin de virer. Au second goulet, le courant faiblit trop tôt : nous raclons un banc, et le charpentier descend avec son étoupe. Mais nous passons.

      Kerbrat regarde Vargas ranger sa lettre dans son pourpoint.

      « Il y a des Espagnols qui ont mis vingt ans à apprendre ça. »

      « Ils n'avaient pas lu Pline, maître Kerbrat. »
---

Cap des Vierges.

Une falaise blanche, très haute, et au pied une longue pointe de sable qui s'avance dans la mer. Derrière, la côte s'ouvre sur une baie grise. Au fond de la baie, il y a la porte.

Le détroit commence par deux goulets, deux passages étroits entre des rives basses. La marée y monte presque aussi haut qu'à Saint-Malo, mais ici la mer n'a pour passer qu'un couloir d'une demi-lieue : deux fois par jour, elle s'y engouffre comme la Loire en crue.

Et le vent d'ouest souffle de l'intérieur, droit dans le goulet, sans jamais faiblir.

Kerbrat regarde la pointe de sable.

« Les Espagnols attendent le vent d'est. Des semaines, parfois. »

« Et s'il ne vient pas ? »

« On force. Et on prie. »

{% if g.artificier == "vargas" %}
Vargas, lui, ne regarde pas le vent. Il regarde la lune, déjà levée en plein jour au-dessus de la côte.

« La mer obéit à la lune, capitaine, pas au vent. Pline l'avait compris il y a quinze siècles. Il suffit de savoir quand elle tire. »
{% else %}
Je demande son avis à Mauduit. Il hoche la tête, et me répond que la poudre est au sec.
{% endif %}
