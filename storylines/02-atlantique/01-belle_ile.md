---
trigger:
  condition: g.chapitre == "atlantique" AND sl.etape == null
on_display:
  - sl.etape = 2
  - r.vivres -= 10
  - r.eau -= 10
actions:
  "Faites monter tout le monde. Ils ont le droit de savoir.":
    operations:
      - sl.destination_revelee = true
      - r.moral -= 10
      - g.humanite += 1
      - g.influence_vernier += 1
    text: |
      Les hommes se rassemblent au pied de la dunette, tête nue sous la pluie. Je leur dis tout : le Pérou, le détroit, le comptoir. Je ne leur dis pas ce qu'on doit m'y remettre, puisque je l'ignore aussi.

      Un silence, puis un murmure qui enfle. Quelqu'un crache par-dessus bord :

      « Le détroit. Autant dire la mort. »

      Ballu le fait taire d'une bourrade. Mais il me regarde, lui aussi, comme il ne m'avait encore jamais regardé. J'ajoute, trop vite :

      « Je l'apprends à l'instant... tout comme vous. »

      Au fond, adossé au grand mât, Vernier n'a pas l'air surpris. Il se penche vers ses voisins, assez fort pour que j'entende :

      « Le capitaine découvre la route en même temps que le mousse... voilà qui ne présage rien de bon. »
  "Pour les hommes, nous allons aux Antilles. Jusqu'au détroit.":
    operations:
      - g.humanite -= 1
    text: |
      Kerbrat replie la lettre et me la rend.

      « Les Antilles. Bien, capitaine. »

      Il sort sans un mot de plus.

      Le soir, en passant près de l'écoutille de l'entrepont, j'entends la voix de Vernier, et des rires :

      « … les Antilles, mes amis. Le capitaine l'a dit. Pourquoi nous mentirait-il ? »
---

Belle-Île.

L'île n'est plus qu'une ombre à tribord, noyée de pluie fine. La terre de France s'efface avec elle.

Dans ma chambre, sous la dunette, je brise le cachet de Daubigny, une ancre sommée d'une couronne. La cire rouge s'émiette sur la table. Le pli contient une lettre, et une carte tracée à la main : une côte, des noms espagnols, et une croix à l'encre.

> Mon gendre,
>
> Le comptoir se trouve sur la côte du Pérou, par les quinze degrés de latitude australe, dans une anse que la carte jointe vous montrera et que les Espagnols ignorent. Vous y passerez par le détroit de Magellan, puisqu'il n'est pas d'autre chemin.
>
> Vous remettrez à monsieur Lestang la cargaison entière. Ce qui manquera sera retenu sur votre part. Il vous confiera en retour un chargement que vous me rapporterez sans l'ouvrir.
>
> Les hommes n'ont pas à savoir où ils vont avant d'avoir passé le détroit. Ensuite, il sera trop tard pour qu'ils s'en inquiètent.
>
> Ma fille se porte bien. Elle ignore tout ceci ; je compte sur vous pour qu'elle n'ait jamais à l'apprendre.
>
> J. d'Aubigny

Le paraphe occupe à lui seul le tiers de la page.

{% if r.cargaison < 100 %}
« Ce qui manquera sera retenu sur votre part. » Je repense aux lignes que le commis a rayées sur sa liste, à Paimbœuf, et à ce qu'il écrivait dans la marge.
{% endif %}

Je fais appeler Kerbrat. Il lit la lettre debout, puis se penche sur la carte. Il ne cherche pas l'endroit : son doigt s'y pose tout de suite, et ses yeux voient au-delà de la carte.

« Le détroit. »

Il laisse passer un temps, et relève la tête pour me dévisager :

« Et les hommes, capitaine ? »

Sur le rôle d'équipage, à Nantes, il a écrit « les Antilles » de sa main. Les hommes ont signé pour soleil et sucre, pas pour la Terre de Feu. Ce n'est pas deux mois de mer qui les attendent, mais six, peut-être plus ; le détroit, que peu de navires ont passé ; et au bout, les Espagnols, qui pendent comme pirates les étrangers pris dans leurs mers.

Jusqu'aux Canaries, la route est la même. C'est là que les navires des Antilles tournent vers l'ouest, avec les vents. Quand nous ne tournerons pas, les hommes comprendront sans doute... mais il sera alors trop tard pour faire demi-tour.
