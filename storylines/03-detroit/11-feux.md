---
trigger:
  condition: sl.etape == 10
on_display:
  - sl.etape = 11
  - r.vivres -= 5
  - r.eau -= 5
actions:
  "Proposez-leur un échange.":
    enabled: r.cargaison >= 5
    operations:
      - r.cargaison -= 5
      - r.vivres += 20
      - g.humanite += 1
    text: |
      Ballu monte une caisse du comptoir : des couteaux, des clous, un rouleau de drap rouge. Il déroule le drap au-dessus du plat-bord, lentement, comme on montre un os à un chien qu'on ne connaît pas. Le rouge flamboie dans la neige.

      La première pirogue approche. L'homme debout touche le drap, le frotte entre ses doigts, puis nous tend la viande de phoque. Ballu lui donne le drap, et, par-dessus le marché, un couteau. L'homme le retourne, essaie le fil sur son pouce, et rit.

      Le troc dure tout le jour. Contre les clous et le drap, ils apportent de la viande, des moules par paniers, un poisson fumé qui sent la suie. Une femme se laisse glisser de sa pirogue dans l'eau glacée, nue, et plonge sous la coque. Elle remonte avec des moules plein les mains, et replonge. Sur le tillac, les hommes la regardent sans rire.

      Le soir, les pirogues repartent vers la rive, leurs feux dansant sur l'eau noire. Sur les deux bords du détroit, on en allume d'autres, qui leur répondent.
  "[Lever l'ancre et passer au large]":
    operations:
      - r.moral -= 5
    text: |
      Nous levons l'ancre sans quitter les pirogues des yeux. Elles nous suivent un moment, puis s'arrêtent, et l'homme debout laisse retomber son bras.

      Les nuits suivantes, les feux s'allument sur la rive, à notre hauteur. Chaque soir. Les hommes dorment mal, et ceux de quart ne regardent plus que la terre.
  "Monsieur Vernier a raison. Aux arquebuses.":
    operations:
      - r.vivres += 30
      - r.equipage -= 2
      - g.humanite -= 3
      - g.influence_vernier += 2
    text: |
      {% if g.artificier == "mauduit" %}

      Mauduit distribue les arquebuses, charge la sienne, et tire le premier, sans hâte, comme il a dû le faire à trente sièges.

      {% else %}

      Vargas distribue les arquebuses. Il épaule à son tour, prend son temps pour viser, et tire. Je ne saurais pas dire s'il a manqué exprès.

      {% endif %}

      Les autres tirent à leur tour. L'homme debout tombe dans sa pirogue. Ils crient, rament, se jettent à l'eau. Une pirogue chavire, et son feu s'éteint dans un sifflement.

      Les nôtres descendent dans le canot, et vont prendre la viande dans les pirogues abandonnées. Depuis la rive, on leur lance des harpons d'os. Deux hommes ne remontent pas : l'un a la gorge percée, l'autre tombe à l'eau, et le froid le prend avant qu'on ait pu lui tendre un aviron.

      Le soir, on mange de la viande fraîche, en silence. Vernier s'essuie les doigts, et lève son gobelet vers moi.

      « Je n'aurais pas mieux décidé, capitaine. »

      Cette nuit-là, les feux s'allument par dizaines sur les deux rives.
---

La nuit, des feux s'allument sur la rive. Un, puis trois, puis dix, sur les deux bords du détroit, aussi loin que porte la vue.

{% if s.atlantique.fumees_vues %}

Les hommes se souviennent des fumées, sur les collines, au-dessus de la baie du carénage.

« Ce sont les mêmes. Ils nous suivent depuis la côte. »

Je ne leur dis pas que la côte est à cent lieues.

{% endif %}

Au matin, des pirogues sortent de la brume. Elles sont faites d'écorce cousue, si basses sur l'eau qu'on les croirait à moitié coulées, et au milieu de chacune brûle un petit feu, sur un lit de terre. Des hommes, des femmes, des enfants, presque nus sous la neige, la peau luisante de graisse. Une femme pagaie, un enfant contre elle. À l'avant de la première pirogue, un homme se lève, et nous tend à bout de bras un quartier de viande rouge.

Les pirogues s'arrêtent à un jet de pierre. Elles attendent.

{% if sl.espagnol_recueilli %}

Andrés s'est approché du plat-bord. Il parle à Kerbrat, très bas.

« Il dit qu'ils venaient à la ville, au début. Qu'ils apportaient des moules. Et que les soldats leur ont tiré dessus. »

{% endif %}

{% if r.vivres < 15 %}

Il nous reste quelques jours de biscuit. Les hommes regardent la viande.

{% endif %}

Vernier s'accoude au plat-bord, à côté de moi.

« Ils ont de la viande, capitaine. Nous avons de la poudre. Le calcul est vite fait. »
