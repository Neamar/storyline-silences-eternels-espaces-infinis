---
trigger:
  condition: sl.etape == 13
on_display:
  - sl.etape = 14
actions:
  "[Faire jeter le tonneau à la mer]":
    operations:
      - r.eau -= 10
    text: |
      Il faut quatre hommes pour le hisser par-dessus le plat-bord. Le tonneau flotte un moment, debout, sa marque tournée vers nous, puis il s'éloigne avec une lenteur exaspérante, faute de vent.

      Les hommes le suivent des yeux jusqu'à ce qu'il ne soit plus qu'un point sur l'eau. Personne ne se signe, mais personne ne parle non plus.
  "Filtrez-la dans un linge. On la boira.":
    operations:
      - r.moral -= 5
      - r.equipage -= 1
      - g.humanite -= 1
    text: |
      Le tonnelier tend une toile sur un baquet et y verse l'eau. Ce qui passe est jaune, et sent encore. Les hommes boivent en se pinçant le nez.

      Trois jours plus tard, un novice de Saint-Nazaire se tord dans son hamac, les entrailles en feu. Lhuillier passe la nuit auprès de lui. Au matin, on le coud dans sa toile, avec un boulet aux pieds.

      Frère Côme dit les prières. Dans les rangs, quelqu'un murmure : « L'eau des morts. »
  "Faites-la bouillir sur le potager.":
    operations:
      - r.eau -= 5
      - r.vivres -= 5
    text: |
      Pendant deux jours, le potager ne cuit plus rien d'autre. L'eau bout dans le chaudron, s'évapore pour un tiers, et ce qui reste a le goût du bois brûlé. Mais elle ne sent plus.

      {% if g.artificier == "mauduit" %}

      Mauduit en boit le premier gobelet devant tous, et le repose sans un mot.

      {% endif %}

      {% if g.cuisinier == "piquet" %}

      Piquet y verse un trait de vin, « pour le goût, capitaine, rien que pour le goût », et les hommes trouvent l'eau moins mauvaise. Le tonneau de vin, lui, baisse encore.

      {% else %}

      Goupil y cuit sa bouillie, faute d'autre eau. « Même l'eau a le goût de sa cuisine, maintenant », soupire un matelot.

      {% endif %}
---

Le tonnelier remonte de la cale, blême, et me fait signe de le suivre.

En bas, l'odeur me prend à la gorge avant même la lanterne. Il a mis en perce un nouveau tonneau d'eau : ce qui coule de la cannelle est vert, épais, et des choses y remuent.

« Celui-là, et peut-être deux autres derrière, capitaine. »

Il approche la lanterne du fond du tonneau. Au fer rouge, dans le bois, une ancre couronnée, et une date que je connais.

« Ce sont les fûts du dernier voyage. Le père Daubigny les a fait remplir à nouveau, par économie. Mal rincés. »

Derrière lui, deux matelots ont vu la marque. Ils ne disent rien. Ce soir, tout l'entrepont saura que nous buvons l'eau des morts.

{% if g.artificier == "mauduit" %}

Mauduit est descendu derrière nous. Il regarde l'eau, sans se boucher le nez.

« À La Rochelle, on la faisait bouillir. Ceux qui l'ont bue comme ça, on les a enterrés. »

{% endif %}
