---
trigger:
  # Suite directe de glace, si le capitaine a envoyé le canot
  condition: sl.glace_ramenee
  weight: 201
actions:
  "Faites-la fondre au chaudron. Brûlez ce qu'il faut.":
    operations:
      - r.eau += 20
      - r.coque -= 5
      - sl.glace_fondue = true
    text: |
      Le chaudron bout trois jours sur le potager. On y brûle une échelle de l'entrepont et le panneau d'une écoutille qu'on remplace par une toile. L'eau qui en sort est trouble et a le goût de la fumée ; les hommes la boivent chaude, en se brûlant les doigts sur leur gobelet, et c'est le seul moment de la journée où ils n'ont pas froid.

      {% if g.cuisinier == "piquet" %}

      Piquet raconte à qui veut l'entendre qu'il a fait de la soupe avec un glacier, et qu'à La Rochelle personne ne le croira.

      {% else %}

      Goupil compte chaque bûche qui entre dans le feu, et chaque pinte qui sort du chaudron. Il trouve que le compte n'est pas bon.

      {% endif %}

      {% if g.artificier == "vargas" %}

      Vargas regarde la vapeur perler sous le couvercle, y passe un doigt, et le goûte.

      « Avec du vin, capitaine, on ferait mieux que de l'eau. »

      Il rit, et Lhuillier aussi. Je ne relève pas.

      {% endif %}
  "Mettez-la dans les tonneaux. Elle fondra bien un jour.":
    operations:
      - r.eau += 10
    text: |
      On entasse les blocs dans les tonneaux vides, à fond de cale. Elle fond si lentement qu'on n'en tire que quelques pintes par jour, mais elle fond.

      En attendant, les hommes en sucent des éclats pendant leur quart. Ça leur vrille le front, et ils rient en se tenant la tête.
---

Ballu et six hommes y vont avec le canot, la hache à la main, en se tenant à distance de la pointe qui plonge. Ils reviennent à la nuit, le canot chargé à ras bord d'éclats gros comme la tête. On les monte à bord dans des paniers.

Mais il gèle sur le pont, et la glace ne fond pas.
