---
trigger:
  condition: sl.etape == 18
on_display:
  - sl.etape = 19
  - r.moral += 5
actions:
  "Toute la toile au vent. Sortons de ce trou.":
    operations:
      - r.eau += 10
    text: |
      Les gabiers larguent tout ce que le navire porte de toile. Les voiles se gonflent avec un bruit de tonnerre, la _Sainte Bénédicte_ se couche, puis prend de l'erre, et l'eau se remet à chanter le long de la coque.

      Sur le pont, les hommes recueillent ce qu'ils peuvent : dans les seaux, dans leurs bonnets, dans leurs bouches ouvertes. Petit-Louis court d'un baquet à l'autre, et en renverse la moitié.

      Au soir, le Pot-au-Noir est derrière nous. Kerbrat compte les tonneaux remplis.

      « Pas beaucoup. Mais on avance. »
  "Tendez les toiles. Remplissez tout ce qui tient l'eau.":
    operations:
      - r.eau += 25
      - r.vivres -= 5
    text: |
      On cargue les voiles, et l'on tend des toiles en entonnoir au-dessus des tonneaux ouverts. Tout ce qui tient l'eau est sur le pont : les seaux, les baquets, le chaudron du potager, jusqu'aux gobelets des passagères.

      La pluie tombe une heure entière, si drue qu'on ne voit plus la proue depuis la dunette. Les hommes se lavent, boivent à s'en faire mal au ventre, et rient comme des enfants sous une gouttière.

      {% if g.cuisinier == "goupil" %}
      Goupil compte les tonneaux pleins, efface une ligne sur son ardoise, et en récrit une autre. Pour la première fois depuis le départ, le chiffre est plus grand.
      {% else %}
      Piquet tend son propre gobelet sous la pluie, le regarde se remplir avec méfiance, et le boit quand même.

      « De l'eau. Enfin, il faut de tout pour faire un monde. »
      {% endif %}

      Puis le grain passe, et le calme retombe derrière lui. Il faut encore deux jours avant que le vent revienne pour de bon.
---

{% if sl.kerbrat_ecarte %}
Deux jours après le grain de la nuit, un second se lève, en plein jour.
{% endif %}

À midi, l'horizon se couvre au sud-est. Ce ne sont pas les nuages de chaque après-midi, qui tonnent et ne donnent rien : c'est une barre noire, basse, qui avance sur la mer en la hérissant.

Les premières gouttes tombent, larges comme des écus. Puis c'est un mur. Les hommes renversent la tête, ouvrent la bouche, tendent les mains. Sur la dunette, Jeanne Rivière rit, le visage levé vers le ciel ; Marguerite Lestang a glissé son paquet de lettres sous sa cape.

Frère Côme s'agenouille au milieu du tillac et remercie Dieu à voix haute d'avoir répondu à ses prières. Le Guen, à côté de lui, ne dit rien et sourit ; il lève les yeux vers les voiles : trois semaines qu'il siffle pour appeler le vent.

Celui-ci arrive avec la pluie. Les voiles, qui pendaient depuis des jours, claquent et se gonflent.

Kerbrat est à la barre{% if sl.kerbrat_surveille %}, Ballu à deux pas derrière lui{% endif %}. Ses yeux vont de la toile aux tonneaux vides sur le pont.

« Toile au vent, ou toile à l'eau, capitaine. Partir, ou remplir. »
