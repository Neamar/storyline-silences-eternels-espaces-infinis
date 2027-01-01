---
trigger:
  condition: sl.etape == 5
on_display:
  - sl.etape = 6
  # Au large, pas de pêcheurs : droit au coffre de Petit-Louis
  - sl.etape = 7 IF sl.route == "large"
actions:
  "Nous prendrons ce que donne l'anse, et rien de plus.":
    operations:
      - sl.aiguade = "anse"
      - r.eau += 30
      - r.vivres += 5
      - r.equipage -= 2
    text: |
      Trois jours durant, le canot fait la navette. Les hommes arrachent toutes les herbes du ruisseau, raclent les coquillages sur les rochers, et Lhuillier leur fait tout avaler, cru, en jurant comme un charretier.

      Le mal recule, mais lentement. Nous en cousons encore deux dans leur hamac avant que les gencives ne cessent de saigner.

      Chaque matin, la cloche de la mission sonne de l'autre côté de la pointe. Les hommes s'arrêtent pour l'écouter, puis se remettent à mâcher.
  "Frère Côme, vous irez les trouver. Avec de quoi payer.":
    enabled: r.cargaison > 10
    operations:
      - sl.aiguade = "mission"
      - r.cargaison -= 10
      - r.eau += 30
      - r.vivres += 20
      - r.moral += 5
    text: |
      Côme brosse son habit, et part à pied par la plage, avec Kerbrat pour parler l'espagnol et deux hommes pour porter les outils du comptoir.

      Ils reviennent avant le soir, chargés de paniers : des coings, des pommes ridées de l'hiver, des oignons, et une chèvre qui ne veut pas avancer. Côme a parlé latin avec les frères ; ils ont prié ensemble dans la chapelle.

      {% if sl.onction == 4 %}

      Kerbrat me dit que le vieux frère a voulu lui faire bénir les paniers. Côme a refusé, et c'est le vieux qui l'a fait.

      {% else %}

      Avant qu'on les monte à bord, Côme bénit les paniers, deux fois plutôt qu'une.

      {% endif %}

      Kerbrat reste sur le pont quand les autres descendent manger.

      « Ils n'ont rien demandé, capitaine. Ni d'où nous venons, ni où nous allons. Le vieux a tout regardé : nos visages, nos outils, la coupe de nos habits. »
  "[Faire passer le mot : cette nuit, le verger]":
    operations:
      - sl.aiguade = "verger"
      - r.eau += 30
      - r.vivres += 25
      - r.moral += 5
      - g.humanite -= 2
      - g.influence_vernier += 1
    text: |
      Ils passent le mur de terre après minuit, une douzaine, avec des sacs. Un chien aboie, puis se tait. Je ne demande pas pourquoi.

      Ils forcent la resserre, raflent les coings, les pommes de l'hiver, les oignons, tout ce qui se mange. Une lumière s'allume dans la chapelle. La cloche se met à sonner, à toute volée, et ils courent jusqu'au canot en riant comme des enfants.

      Au matin, les hommes mangent des pommes ridées sur le tillac. Vernier m'en tend une.
---

{% if sl.route == "large" %}

Quatre jours à louvoyer contre le vent, et la côte reparaît, celle que nous avions fuie.

{% endif %}

Kerbrat trouve l'eau le {% if sl.route == "cote" %}surlendemain{% else %}cinquième jour{% endif %} : une anse étroite, une plage de galets, un ruisseau qui descend entre des arbres. Des arbres, enfin. Le vent de terre sent l'humus et l'herbe mouillée. Les malades se traînent jusqu'au bastingage pour le respirer.

Le canot revient du premier voyage avec l'eau, et une brassée d'herbes que Lhuillier a arrachées au bord du ruisseau. Personne ne sait leur nom. Il en mâche une lui-même, avant d'en donner aux autres.

Petit-Louis est monté sur la pointe avec les gabiers. Il redescend en courant.

« Capitaine ! Il y a une église, de l'autre côté ! »

Derrière la pointe, une chapelle de terre blanchie, un clocher, quelques cabanes, des chèvres. Et un verger, clos d'un mur de terre. Les arbres sont nus. Deux frères en habit gris bêchent au pied.

« Qui a un verger a des fruits en réserve, capitaine, dit Lhuillier. Avec des fruits, je vous les rends debout en huit jours. Avec mes herbes, j'en sauve la moitié. »

Vernier regarde le clocher, les mains dans le dos.

« Deux moines, capitaine. Ça ne se défend pas, un moine. La nuit, personne ne saura qui est passé. »

Kerbrat secoue la tête.

« Ils le sauront, capitaine. Un verger vidé, ça se voit. »
