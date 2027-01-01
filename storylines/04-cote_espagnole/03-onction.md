---
trigger:
  # Suite directe des testaments : ne doit pas être coupée par une interruption
  condition: sl.etape == 3
  weight: 201
on_display:
  - sl.etape = 4
actions:
  "Prenez l'huile de la lampe, mon frère. Dieu y pourvoira.":
    operations:
      - r.moral += 5
    text: |
      Côme me regarde longtemps. Puis il décroche la lampe, y trempe le pouce, et s'agenouille.

      « _Per istam sanctam unctionem…_ »

      Les yeux, les oreilles, les narines, les lèvres, les mains, les pieds. Le latin ne bute pas une seule fois. L'huile de baleine luit sur la peau grise, et sent le poisson brûlé.

      {{ sl.mourant }} ferme les yeux. Il ne s'agite plus. Autour de nous, les hommes se signent, soulagés : il est en règle avec Dieu.

      Il s'éteint à l'aube.
  "Vous n'êtes pas prêtre, mon frère.":
    operations:
      - r.moral -= 10
      - g.influence_vernier += 1
    text: |
      Côme devient blanc. Puis le sang lui monte au visage, et il se redresse de toute sa taille.

      « Qui êtes-vous pour juger de mon sacerdoce ? Dieu jugera lequel de nous deux a trahi son office, capitaine. »

      Il referme sa boîte, et s'en va. Je l'entends prier, à l'avant, toute la nuit, assez fort pour couvrir les râles.

      {{ sl.mourant }} réclame un prêtre jusqu'au bout. Les hommes, dans leurs hamacs, ne dorment pas. Ils écoutent.

      Il s'éteint à l'aube. Tout le navire le sait : le capitaine a chassé le prêtre du chevet d'un mourant. Vernier n'a même pas besoin de le dire.
  "Vous êtes prêtre, mon frère. Cela suffit.":
    operations:
      - sl.onction = 2
    text: |
      « Oui… je suis prêtre… »

      Côme hésite, puis s'assoit sur un tonneau, de l'autre côté du hamac. Il ouvre son bréviaire, et ne le lit pas.
---

{% if sl.route == "cote" %}
Cette nuit-là, nous mouillons dans une anse, tous feux éteints. La terre est si proche qu'on sent l'herbe mouillée, et la fumée d'un feu de bois.
{% endif %}

{{ sl.mourant }} est couché dans son hamac, au fond de l'entrepont, sous une lampe à huile accrochée au barrot. Ses gencives sont noires, et il respire par petits coups, comme un chien.

{% if sl.mourant == "Le Guen" AND s.atlantique.coiffe_jetee %}
Le né coiffé, que la mer n'a pas voulu prendre dans le détroit, meurt à sec. Sa coiffe est au fond de l'Atlantique, là où je l'ai fait jeter. Sa main cherche encore le sachet, à son cou.
{% elif sl.mourant == "Le Guen" %}
Le né coiffé, que la mer n'a pas voulu prendre dans le détroit, meurt à sec. Le sachet de sa coiffe est toujours noué à son cou.
{% elif sl.mourant == "Tanguy" %}
Son nez est resté de travers depuis les poings de Ballu. La langue trop vive ne dit plus rien.
{% elif sl.mourant == "Jacquot" %}
Celui qui avait tenu son premier quart en vomissant, au large de la Bretagne, ne tient plus rien.
{% else %}
Guillou chantait au cabestan, pour donner la cadence. Il n'a plus de voix.
{% endif %}

Je lui relis le testament, et montre ma signature au bas. Il hoche la tête. Puis il me prend le poignet.

« Le prêtre, capitaine. »

Frère Côme arrive, son étole sur l'épaule, une petite boîte de bois sous le bras. Il s'agenouille près du hamac, ouvre la boîte, et en sort une ampoule d'étain. Il la débouche, la sent, et la rebouche aussitôt.

« L'huile a tourné. »

Il me la tend. Je la sens à mon tour : une odeur rance, de noix gâtée.

« L'huile des malades doit être consacrée par un évêque, le Jeudi saint. Celle-ci vient de Nantes. Elle a passé la Ligne, et le détroit. Je ne peux pas oindre un chrétien avec ça. »

Il dit vrai, sans doute. Il le dit un peu trop vite.

{{ sl.mourant }} a entendu. Ses doigts se serrent sur mon poignet.
