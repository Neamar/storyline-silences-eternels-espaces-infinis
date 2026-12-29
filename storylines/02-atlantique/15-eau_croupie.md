---
trigger:
  condition: sl.etape == 15
on_display:
  - sl.etape = 16
  - CHARACTER "Mathurin Boisseau" "Le tonnelier, gardien de l'eau du bord."
actions:
  "[Faire jeter les tonneaux à la mer]":
    operations:
      - r.eau -= 25
    text: |
      Il faut quatre hommes pour hisser chaque tonneau par-dessus le plat-bord. Ceux-ci flottent un moment, debout, leurs marques tournées vers nous, puis ils s'éloignent avec une lenteur exaspérante, faute de vent.

      Les hommes les suivent des yeux jusqu'à ce qu'ils ne soient plus que des points sur l'eau.
  "Filtrez-la dans un linge. On la boira.":
    operations:
      - r.moral -= 5
      - r.equipage -= 1
      - g.humanite -= 2
    text: |
      Le tonnelier tend une toile sur un baquet et y verse l'eau. Ce qui passe est jaune, et sent encore. Les hommes boivent en se pinçant le nez.

      Trois jours plus tard, un novice de Saint-Nazaire se tord dans son hamac, les entrailles en feu. Lhuillier passe la nuit auprès de lui. Au matin, on le coud dans sa toile, avec un boulet aux pieds.

      Frère Côme dit les prières. Dans les rangs, quelqu'un murmure : « L'eau des morts. »
  "Faites-la bouillir sur le potager.":
    operations:
      - r.eau -= 10
      - r.vivres -= 10
      - r.moral -= 5
      - r.coque -= 5
    text: |
      Pendant deux jours, le potager ne cuit plus rien d'autre. Le bois de chauffe n'y suffit pas : Ballu fait scier les espars de rechange. L'eau bout dans le chaudron, s'évapore pour un tiers, et ce qui reste a le goût du bois brûlé. Mais elle ne sent plus.

      {% if g.artificier == "mauduit" %}
      Mauduit en boit le premier gobelet devant tous, et le repose sans un mot.
      {% endif %}

      {% if g.cuisinier == "piquet" %}
      Piquet y verse un trait de vin, « pour le goût, capitaine, rien que pour le goût », et les hommes trouvent l'eau moins mauvaise. Le tonneau de vin, lui, baisse encore.
      {% else %}
      Goupil y cuit sa bouillie, faute d'autre eau. « Même l'eau a le goût de sa cuisine, maintenant », soupire un matelot.
      {% endif %}
---

Boisseau, le tonnelier, remonte de la cale, blême, et me fait signe de le suivre.

En bas, l'odeur me prend à la gorge avant même la lanterne. Il a mis en perce un nouveau tonneau d'eau : ce qui coule de la cannelle est vert, épais, et des choses y remuent.

« Celui-là, et peut-être deux autres derrière, capitaine. »

Il approche la lanterne du fond du tonneau. Au fer rouge, dans le bois, une ancre couronnée, et une date que je connais.

« Ce sont les fûts du dernier voyage. Le père Daubigny les a fait remplir à nouveau, par économie. Mal rincés. »

Derrière lui, deux matelots ont vu la marque. Ils ne disent rien. Ce soir, tout l'entrepont saura que nous buvons l'eau des morts.

{% if g.artificier == "mauduit" %}
Mauduit est descendu derrière nous. Il regarde l'eau, sans se boucher le nez.

« À La Rochelle, on la faisait bouillir. Ceux qui l'ont bue comme ça, on les a enterrés. »
{% endif %}
