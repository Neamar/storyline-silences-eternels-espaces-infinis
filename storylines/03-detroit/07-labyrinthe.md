---
trigger:
  condition: sl.etape == 7
on_display:
  - sl.etape = 8
  - r.vivres -= 10
  - r.eau -= 10
actions:
  "Maître Kerbrat, menez-nous.":
    operations:
      - g.influence_vernier -= 1
    text: |
      Kerbrat lève la main, et la _Sainte Bénédicte_ s'engage dans la passe de gauche. Les vergues frôlent la roche ; à bâbord, les hommes repoussent la falaise à la gaffe. Personne ne parle.

      Deux heures plus tard, le brouillard se déchire derrière nous. À l'entrée du chenal de droite, là où l'eau semblait si calme, la mer brise en blanc sur une ligne de récifs à fleur d'eau.

      Kerbrat la regarde un moment. Puis il se tourne vers moi, et incline la tête, à peine, avant de reprendre sa place à l'avant.
  "[Faire sonder devant nous, depuis le canot]":
    operations:
      - r.vivres -= 5
      - r.eau -= 5
      - r.moral -= 5
    text: |
      On met le canot à l'eau. Ballu se tient à l'avant, la ligne de sonde à la main, et six hommes rament devant le navire, sous une pluie qui gèle sur les avirons. Toutes les dix brasses, Ballu crie la profondeur, et la _Sainte Bénédicte_ avance d'autant.

      Au chenal de droite, le plomb touche la roche à deux brasses : un récif, sous l'eau calme. Nous prenons à gauche, au pas d'un homme qui marche.

      Il nous faut cinq jours de plus pour sortir du labyrinthe. Les hommes reviennent du canot les mains blanches et sans force ; Lhuillier en frictionne deux à la neige, et un gabier y laisse deux doigts.

      Kerbrat regarde remonter le canot, le dernier soir.

      « C'était plus sûr ainsi, capitaine. »

      Je ne sais pas s'il se moque.
  "Nous prendrons à droite.":
    operations:
      - r.coque -= 30
      - r.vivres -= 5
      - r.eau -= 5
      - g.influence_vernier += 1
    text: |
      Kerbrat ne discute pas. Il donne les ordres, ni plus fort ni moins fort que d'habitude, et la _Sainte Bénédicte_ entre dans le chenal de droite.

      À midi, un choc remonte de la quille jusque dans mes dents. Le navire s'arrête, gîte, et ne se redresse pas. Une roche, à fleur d'eau, que rien ne signalait.

      Il nous faut cinq jours pour le dégager. Nous déchargeons les canons sur un îlot ; le canot porte une ancre au large, et l'équipage vire au cabestan jour et nuit, jusqu'à ce que la coque glisse en gémissant hors de la roche. Les pompes ne s'arrêtent plus.

      Au cabestan, Vernier pousse sa barre avec les autres. Il a du souffle de reste.

      « Le Breton avait raison, il faut le reconnaître. Mais c'est le capitaine qui commande. »
---

Cap Froward.

La terre s'arrête. C'est la pointe du continent : une falaise noire sous la neige, et derrière, plus rien que la mer et le pôle. Le détroit y tourne au nord-ouest, et devient un labyrinthe.

Des chenaux partout, qui se ressemblent tous. De l'eau noire entre des falaises, des glaciers bleus au fond des vallées, des cascades qui tombent de si haut que le vent les disperse avant qu'elles touchent la mer. De l'eau douce partout, mais nous n'en tirons pas une pinte : les torrents se jettent au pied de falaises où aucun canot ne peut accoster. Le brouillard monte chaque matin, et ne se lève qu'à midi, quand il se lève. On ne navigue pas de nuit : chaque soir, nous mouillons dans une anse, et les hommes dorment tout habillés, serrés les uns contre les autres.

Kerbrat se tient à l'avant du lever au coucher du jour.

{% if sl.ballu_fouette %}

Ses ordres passent par moi : depuis la garcette, il ne parle plus à Ballu, et Ballu ne lui répond pas. Dans les passes étroites, on perd à chaque fois le temps de deux phrases.

{% else %}

Il dit un mot, Ballu le répète en hurlant, et le navire obéit.

{% endif %}

Le troisième jour, deux chenaux s'ouvrent devant nous. Celui de droite est large, l'eau y est calme. Celui de gauche n'est qu'une passe entre deux murs de roche, où le courant tourne en remous.

{% if s.atlantique.carte_confisquee %}

Je déplie le routier espagnol sur la lisse. Au bord du chenal de droite, un seul mot : _seguro_. Sûr.

Kerbrat jette un coup d'œil à la carte, puis au chenal.

« À gauche, capitaine. »

« La carte dit à droite. »

« Je sais ce qu'elle dit. »

{% else %}

Kerbrat a le routier sous sa chemise. Il ne le sort pas.

« À gauche, capitaine. »

Je me souviens de ce qu'il m'a dit, le jour de la carte : le deuxième chenal après la ville. Je ne sais plus si c'est celui-ci. Nous en avons tant passé.

{% endif %}

Près du grand mât, Vernier parle juste assez fort.

« Un Breton qui a servi le roi d'Espagne nous mène, les yeux fermés, vers les côtes du roi d'Espagne. Je ne doute pas, je m'étonne seulement que personne ne s'en étonne. »

{% if s.atlantique.kerbrat_ecarte %}

Kerbrat ne se retourne pas. Il a déjà entendu ce soupçon, et dans ma bouche, le jour où je lui ai pris ses quarts.

{% endif %}
