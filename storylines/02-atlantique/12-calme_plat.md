---
trigger:
  condition: sl.etape == 12
on_display:
  - sl.etape = 13
  - r.vivres -= 20
actions:
  "Demi-ration d'eau pour tous. Moi compris.":
    operations:
      - r.eau -= 30
      - r.moral -= 10
    text: |
      Les hommes grondent, mais ils voient Petit-Louis me porter mon gobelet à moitié vide, sur la dunette, devant tous. Je le bois lentement, jusqu'à la dernière goutte.

      À la relève, je vois Ballu verser la moitié de sa propre ration dans le gobelet d'un gabier qui tremble de fièvre. Il ne dit rien, et personne ne se moque de lui.
  "Ration entière. Le vent reviendra.":
    enabled: r.eau >= 45
    operations:
      - r.eau -= 45
      - g.humanite += 1
    text: |
      Les hommes boivent, et quelqu'un remercie le capitaine à voix haute.

      Kerbrat lève les yeux vers les voiles, qui pendent comme du linge.

      « Et s'il ne revient pas ? »

      Je ne réponds pas.
  "Les passagères boiront moins. Elles ne manœuvrent pas.":
    operations:
      - sl.passageres_rationnees = true
      - r.eau -= 25
      - r.moral += 5
      - g.humanite -= 1
    text: |
      Les hommes approuvent bruyamment. Kerbrat hoche la tête, une seule fois.

      Marguerite Lestang accepte sans un mot. Jeanne Rivière regarde son gobelet, déjà pâle de chaleur. Lhuillier vient me trouver dans ma chambre, ce qu'il ne fait jamais.

      « Madame Rivière a besoin de boire, capitaine. Plus qu'une autre. »

      « Pourquoi ? »

      Il hésite.

      « Elle a le sang chaud. »

      Il ressort avant que je puisse lui demander ce qu'il entend par là.
---

Pot-au-Noir.

Douze jours sans vent. Les voiles pendent aux vergues, la mer est lisse et grasse comme de l'huile. Le ciel se couvre chaque après-midi, tonne au loin, et ne donne pas une goutte. Le brai fond dans les coutures du pont et colle aux pieds nus.

On ne parle plus. Toutes les demi-heures, Petit-Louis retourne l'ampoulette et pique la cloche, et c'est le seul bruit à bord. Deux matelots se sont battus ce matin pour un carré d'ombre sous le canot ; Ballu les a séparés sans même se fâcher, trop las pour ça.

Le Guen siffle entre ses dents, le visage tourné vers l'horizon, pour appeler le vent. Frère Côme le lui défend : on n'appelle pas le vent, on le demande à Dieu. Le Guen se tait. Il siffle encore, plus bas, quand le frère a tourné le dos.

La chaleur moite est partout. Jeanne Rivière s'évente sans relâche ; la chemise des matelots leur colle au dos.

{% if g.artificier == "mauduit" %}
Mauduit a poissé ses barils dès le début de notre voyage, pour protéger la poudre de l'air extérieur. Et chaque matin, comme depuis Nantes, il descend à la Sainte-Barbe les retourner d'un quart de tour.

« C'est comme un blessé. Ça se retourne, pour pas pourrir par en dessous. »
{% endif %}

{% if sl.kerbrat_ecarte %}
Kerbrat ne prend plus de quart, mais il compte encore l'eau. Il monte me le dire sans me regarder.
{% else %}
Kerbrat me rejoint sur la dunette.
{% endif %}

« {{ r.eau }} jours d'eau, capitaine. À ration entière. »

Il tourne les yeux vers l'ombre de la dunette, où les passagères se sont abritées.

{% if sl.kerbrat_ecarte %}
« Elles ne manœuvrent pas. Moi non plus, maintenant. »
{% else %}
« Elles ne manœuvrent pas. »
{% endif %}

Sur le tillac, des hommes ont entendu, et hochent la tête.
