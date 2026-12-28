---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, eau_croupie suit
  condition: sl.etape == 13 AND g.artificier == "vargas"
  weight: 2
actions:
  "Étalez-la, maître Vargas.":
    operations:
      - r.coque -= 10
    text: |
      Vargas fait tendre des toiles sur le tillac et y étale la poudre à la pelle, en couche fine, comme un boulanger sa farine. Tout l'après-midi, il la retourne au râteau, en chantonnant.

      Vers le soir, une brise se lève du sud, la première depuis des jours. Les hommes l'acclament. Une braise s'envole du potager.

      Je ne vois qu'un éclair blanc, puis la fumée. La toile la plus proche a brûlé d'un coup, et le feu a pris dans le bordé du pont. On jette des seaux pendant une demi-heure avant de l'éteindre. Le plat-bord est noir sur trois pas, et le pont est brûlé jusqu'au bois vif.

      Vargas, les sourcils roussis, fait le tour des toiles intactes.

      « Une seule toile a brûlé, capitaine. Le reste de la poudre est sauf. »

      Kerbrat pose son seau et regarde l'artificier :

      « Vous avez mesuré le soleil. Pas le vent. »

      À la nuit, la brise retombe, comme si elle n'était venue que pour ça.
  "Elle restera dans la Sainte-Barbe.":
    operations:
      - r.cargaison -= 10
    text: |
      Vargas s'incline, sans insister.

      « Comme vous voudrez, capitaine. Ce sera un quart de la poudre du comptoir que nous livrerons en grumeaux. Monsieur Lestang en fera des briques. »

      Il redescend, et referme la soute derrière lui. Je l'entends siffler un air florentin.
  "Étalez-la. Et qu'on éteigne le potager jusqu'à ce soir.":
    operations:
      - r.moral -= 5
    text: |
      {% if g.cuisinier == "piquet" %}

      Piquet lève les bras au ciel.

      « Éteindre mon feu ! Autant m'éteindre moi ! »

      Il noie ses braises en gémissant, comme on enterre un ami.

      {% else %}

      Goupil noie ses braises sans un mot, puis sort sa tablette.

      « Pas de bois brûlé aujourd'hui. Ça nous servira plus tard. »

      {% endif %}

      Les hommes mâchent leur biscuit froid dans la chaleur, en regardant la poudre sécher sur les toiles. Au soir, Vargas la remet en barils et en frappe un du plat de la main.

      « Sèche comme un sermon de carême. »
---

Le soleil perce la brume du matin, blanc et lourd. Le pont fume de l'humidité de la nuit.

À midi, Kerbrat monte sur la dunette avec son arbalestrille, comme chaque jour, pour prendre la hauteur du soleil. Il n'est pas seul. À l'autre bout de la dunette, Vargas vise le soleil, lui aussi, l'œil collé à un bâton de Jacob en ébène, plus beau que celui de Kerbrat. Il fait glisser le marteau le long de la flèche, note un chiffre dans un carnet, et le referme.

« Vous faites le point, maître Vargas ? »

« Je mesure le soleil, capitaine. Pour savoir s'il est assez fort pour ma poudre. »

Kerbrat abaisse son arbalestrille.

« Il est à midi. Comme tous les jours. »

Vargas sourit, et range son bâton dans son étui.

« Puisque nous parlons de poudre... »

Il me fait descendre à la Sainte-Barbe. Dans la lueur de la lanterne, il ouvre un baril, puis un autre : la poudre a pris en grumeaux, comme du sucre mouillé.

« L'air de ces parages, capitaine. Il entre partout. Un quart des barils du comptoir sont dans cet état. Si je l'étale au soleil sur le tillac, demain elle sera comme neuve. »

Kerbrat nous a suivis. Il reste en haut de l'échelle.

« Le tillac est à quinze pas du potager. »

Le feu du potager n'est jamais tout à fait éteint.

« Quinze pas, et pas un souffle de vent depuis deux semaines, maître Kerbrat. Je vous laisse calculer le risque. »
