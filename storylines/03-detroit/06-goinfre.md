---
trigger:
  # Le soir même de Port-Famine : ne doit pas être coupé par une interruption
  condition: sl.etape == 6
  weight: 201
on_display:
  - sl.etape = 7
  - CHARACTER "Tanguy" "Gabier de Paimpol, la langue trop vive. Ballu lui a cassé le nez."
actions:
  "[Faire monter Ballu dans ma chambre]":
    operations:
      - APPEND "ballu" TO g.secrets_decouverts
      - r.moral -= 5
      - g.influence_vernier += 1
    text: |
      Il entre en baissant la tête sous les barrots, et s'assoit sur le tabouret que je lui montre, trop petit pour lui. Ses mains sont encore rouges. Je lui sers un gobelet de vin. Il ne le touche pas.

      D'abord, il ne dit rien. Puis il parle, les yeux sur ses mains.

      « Il avait huit ans. Moi, onze. Au retour des Terres-Neuves, le biscuit a manqué. On nous donnait un biscuit pour deux, le soir, et c'est moi qui le tenais, parce que j'étais l'aîné. »

      Il se tait.

      « Les premiers jours, j'ai partagé. Après, j'avais trop faim. Je lui disais qu'il avait déjà eu sa part. Il était trop faible pour s'en souvenir. Je pense qu'il me croyait. »

      Sa voix se brise. Dehors, la cloche pique le quart. Ballu attend qu'elle se taise.

      « On l'a jeté à la mer un matin, cousu dans son hamac. Il pesait moins que la toile. Moi, j'ai tenu. »

      Il lève enfin les yeux vers moi.

      « Vous, vous savez ce que c'est, capitaine. Choisir qui vit. »

      Je ne réponds pas. Il vide le gobelet d'un trait, se lève, et sort.

      Sur le tillac, les hommes l'ont vu entrer chez moi et ressortir sans un coup de garcette. Vernier parle à mi-voix ; le lendemain, tout le navire répète ses mots.

      « Le capitaine a ses favoris. Frappez un homme à terre, vous, et vous verrez s'il vous sert son vin. »
  "Pas de ration pour vous pendant trois jours, maître Ballu.":
    operations:
      - r.moral += 5
      - g.influence_vernier -= 1
    text: |
      Ballu baisse la tête, et ne dit rien. Les hommes approuvent : c'est juste.

      La deuxième nuit, je fais ma ronde dans l'entrepont. Une petite ombre se glisse entre les hamacs jusqu'à celui du bosco : Petit-Louis, un biscuit à la main, qu'il a gardé de sa ration.

      Ballu se dresse d'un coup, et l'enfant recule. Puis le bosco le prend par l'épaule, sans douceur, et le fait asseoir à côté de lui.

      « Mange-le. »

      « Mais c'est pour vous, maître Ballu… »

      « Mange-le. Devant moi. Tout. »

      Petit-Louis mange, en reniflant. Ballu le regarde jusqu'à la dernière miette. Puis il se recouche, le dos tourné.
  "[La garcette, devant tout l'équipage]":
    operations:
      - g.humanite -= 1
      - sl.ballu_fouette = true
    text: |
      Ballu ôte sa chemise sans qu'on le lui demande, et se met lui-même au pied du grand mât. Il a le dos couvert de vieilles marques.

      Personne ne s'avance pour prendre la garcette. D'habitude, c'est le bosco qui la tient.

      C'est Kerbrat qui finit par la prendre. Il frappe douze fois, sans hâte, sans colère, et compte à voix haute. Ballu ne crie pas. Au dernier coup, il remet sa chemise sans une grimace ; la toile se tache aussitôt. Il retourne à son poste, droit, d'un pas lent.

      Kerbrat roule la garcette, me la tend, et s'en va à l'avant sans un mot.

      Les jours suivants, le second et le bosco ne se parlent plus. Les ordres passent par moi.
---

Le soir, à la soupe, les matelots parlent de tout, sauf de la ville.

Tanguy, le gabier de Paimpol, lève sa gamelle vers le bosco.

« Le Goinfre, au moins, il aurait tenu plus longtemps que les Espagnols ! »

Quelques rires. Ballu pose sa gamelle.

Il traverse le gaillard en trois pas, et frappe. Tanguy tombe. Ballu se jette sur lui, et frappe encore, à deux poings, sans un mot. Il faut trois hommes pour l'arracher, et il en envoie un rouler contre le cabestan.

Quand on le lâche, il reste debout au milieu du gaillard, les bras ballants, à regarder ses mains, comme si elles appartenaient à un autre.

Lhuillier s'agenouille près de Tanguy : le nez cassé, deux dents en moins, un œil qui ne s'ouvre plus. Il vivra.

Les hommes se regardent. Ballu frappe d'abord, tout le monde le sait. Mais jamais sans raison, et jamais un homme à terre.

Kerbrat me rejoint à la dunette.

« Il y a des choses qu'on ne dit pas à Ballu, capitaine. »

Il n'en dit pas plus. Il attend ma décision, comme tout le monde.
