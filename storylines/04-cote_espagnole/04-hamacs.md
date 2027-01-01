---
trigger:
  condition: sl.etape == 4
on_display:
  - sl.etape = 5
  - r.equipage -= 5 IF sl.route == "cote"
  - r.equipage -= 8 IF sl.route == "large"
actions:
  "Maître Kerbrat, cherchez-nous une aiguade.":
---

{% if sl.plume_reprise %}

Les jours suivants, c'est à moi qu'on vient dicter. Les hommes se tiennent devant ma table, le bonnet à la main, et regardent le plancher. Ils disent peu de chose. On ne se confie pas à celui qui commande comme à un camarade.

Un gabier de misaine monte un matin jusqu'à ma porte. Il reste sur le seuil, longtemps. Puis il redescend sans avoir rien dit. Nous le cousons dans son hamac trois jours plus tard, sans testament.

{% else %}

Les jours suivants, l'écritoire de Vernier ne désemplit pas. Il s'est installé au pied du grand mât, sur un tonneau, et les hommes font la queue. Ballu appelle ça l'étude de maître Vernier, et ça ne le fait pas rire.

On y vient pour mourir, d'abord. Puis pour vivre : une lettre à une mère, une dette à reconnaître, une promesse à mettre au propre. Vernier ne fait rien payer.

{% endif %}

Du scorbut, nous en cousons {% if sl.route == "cote" %}cinq{% else %}huit{% endif %} dans leur hamac, {{ sl.mourant }} compris, un boulet aux pieds. {% if "come" IN g.secrets_decouverts %}Frère Côme dit les prières des morts en français. Personne ne demande pourquoi.{% else %}Frère Côme dit les prières des morts.{% endif %} Chaque fois, il y a un peu moins de monde sur le tillac pour les entendre.

Le soir du dernier, maître Lhuillier vient me trouver. Il a les yeux rouges de veille.

« Il faut du vert, capitaine. Des herbes, des fruits, n'importe quoi qui pousse. Le mal de terre se guérit à terre, et nulle part ailleurs. Sinon je les coudrai tous, et vous avec. »

{% if sl.route == "cote" %}

Kerbrat, derrière lui, regarde la côte.

« Elle est espagnole, capitaine. Chaque anse. »

{% else %}

Kerbrat déplie la carte, et pose le doigt à l'est, sur le trait de la côte.

« Quatre jours, capitaine. Et beaucoup d'espagnols. »

{% endif %}
