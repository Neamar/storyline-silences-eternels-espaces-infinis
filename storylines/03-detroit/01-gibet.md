---
trigger:
  condition: g.chapitre == "detroit" AND sl.etape == null
on_display:
  - sl.etape = 2
  - r.vivres -= 5
  - r.eau -= 5
  - r.moral -= 5
actions:
  "[Laisser frère Côme finir]":
    operations:
      - g.influence_vernier += 1
    text: |
      Frère Côme bénit les hommes d'un geste large, sans me regarder, et dit l'_amen_ trop vite.

      Sur la plage, en attendant le canot, un matelot crache vers l'îlot. Un autre se signe, les yeux sur moi.

      Vernier aide frère Côme à embarquer, une main sous son coude, plein d'égards.

      « Un beau sermon, mon frère. Ézéchiel. On ne le lit pas assez. »
  "Frère Côme a raison. Si je vous trahis, vous me pendrez ici, à ce bois.":
    operations:
      - r.moral += 5
      - g.influence_vernier -= 1
      - sl.serment_gibet = true
    text: |
      Je fais trois pas jusqu'au pied du gibet, et je pose la main sur le bois. Il est froid, gras de sel.

      Le vent emporte ma voix, mais ils ont entendu. Ballu grogne, et hoche la tête. Frère Côme referme son bréviaire.

      Kerbrat me regarde longtemps, et ne dit rien.

      Vernier, lui, a l'air content.

      « San Julián est loin du comptoir, capitaine. Mais il y a des vergues sur tous les navires. »
  "Ballu, abattez-moi ce bois. Il nous chauffera mieux que ces pauvres diables.":
    operations:
      - r.moral -= 5
      - g.influence_vernier -= 1
    text: |
      Ballu me regarde, puis le gibet. Il crache dans ses mains, et prend la hache.

      Personne ne l'aide. Les hommes ont reculé jusqu'à l'eau. Le poteau tombe au troisième coup, plus pourri qu'il n'en avait l'air ; la chaîne, Ballu la jette dans la lagune.

      Le soir, sur la plage, nous sommes deux à nous chauffer à ce feu-là : Ballu et moi. Le bois flambe haut et clair, et sent la résine. Les autres se serrent autour d'un feu de varech qui fume et ne chauffe pas.

      Frère Côme prie seul, à l'écart, tourné vers la mer.

      « Le capitaine fait disparaître les potences, dit Vernier, assez haut pour que tous l'entendent. C'est prudent. »
---

Un coup de vent du sud nous pousse à l'abri de la seule baie de cette côte : un goulet étroit, une lagune grise, des falaises blanches où rien ne pousse. Nous y mouillons en attendant que le vent tombe.

{% if s.atlantique.carte_confisquee %}
Sur le routier espagnol que j'ai gardé, la baie porte un nom, à l'encre brune : _San Julián_. Kerbrat le lit à l'envers, par-dessus mon épaule, et n'ajoute rien.
{% else %}
« San Julián », dit Kerbrat, le doigt sur sa carte. Il n'ajoute rien.
{% endif %}

Au matin, Ballu mène une corvée à terre ramasser des moules sur les rochers. Les hommes reviennent avant midi, les seaux à moitié vides, et ils ne parlent que d'une chose. Sur l'îlot, au milieu de la baie, il y a un gibet. Un poteau, une traverse, gris et fendus par le vent, mais debout. Une chaîne rouillée pend encore, et se balance avec le vent.

{% if s.atlantique.carenage %}
Le Guen, lui, n'a pas regardé le gibet. Il a passé la matinée à fouiller le sable des yeux, à la recherche d'un pied nu deux fois long comme le sien.
{% endif %}

Le soir, à la soupe, c'est Vernier qui raconte. Je ne sais pas s'il invente, mais les hommes boivent ses paroles après ces semaines sans nouveauté.

« Magellan a hiverné ici, il y a soixante-dix ans. Ses capitaines se sont mutinés : ils ne voulaient pas mourir de froid au bout du monde. Il en a fait poignarder un, décapiter un autre, et il a pendu leurs corps, coupés en quartiers, à ce bois-là. Le troisième, et un prêtre avec lui, il les a laissés sur cette plage quand il est reparti, avec un peu de pain et de vin. On ne les a jamais revus. »

Il souffle sur sa cuillère.

« Un capitaine qui laisse des hommes derrière lui. L'histoire ne dit pas s'il dormait bien. »

Le dimanche, frère Côme demande à dire la prière à terre, au pied du gibet. Je m'attends à ce qu'il le fasse abattre, comme {% if s.atlantique.coiffe_jetee %}il a obtenu que la coiffe de Le Guen finisse à la mer{% else %}il voulait jeter à la mer la coiffe de Le Guen{% endif %}. Il n'en fait rien.

Les hommes se tiennent en demi-cercle sur les galets, le dos au vent. Frère Côme a le bréviaire ouvert, mais il ne le lit pas.

« Les présages sont des fables de vieilles femmes. Ce gibet n'en est pas un ; c'est plutôt une leçon. Un avertissement. »

Il lève la main vers la traverse.

« Malheur aux pasteurs qui se paissent eux-mêmes ! Ne doivent-ils pas paître le troupeau ? Voici, j'en veux à ces pasteurs, dit le Seigneur, et je redemanderai mes brebis de leur main. »

Sa voix monte et gagne en ardeur.

« Dieu ne demande pas compte aux brebis. Il le demande au berger. Celui qui commande, et qui trahit ; celui qui abandonne le troupeau qu'on lui a confié, sans faire pénitence. »
