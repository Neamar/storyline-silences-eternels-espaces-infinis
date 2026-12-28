---
trigger:
  condition: sl.etape == 9
on_display:
  - sl.etape = 10
actions:
  "Gardez la carte, maître Kerbrat. Au détroit, nous en aurons besoin. Soyez discret.":
    text: |
      Kerbrat reprend la carte, la plie en quatre, et la glisse sous sa chemise. À la porte, il s'arrête.

      « Le deuxième chenal, après la ville. Ils ont écrit qu'il était sûr. Il ne l'est pas. »

      Je ne crois pas l'avoir entendu dire une phrase aussi longue depuis Nantes.
  "[Ranger la carte dans mon coffre]":
    operations:
      - sl.carte_confisquee = true
    text: |
      Je replie la carte et la range avec les ordres de Daubigny. Je tourne la clé devant lui.

      Kerbrat regarde la clé.

      « Mon coffre aussi fermait à clé, capitaine. »

      Il remonte prendre son quart. Au changement de bordée, je l'entends donner ses ordres, ni plus fort ni moins fort que d'habitude.
  "Vous ne prendrez plus de quart, maître Kerbrat. Je tiendrai la route moi-même.":
    operations:
      - sl.carte_confisquee = true
      - sl.kerbrat_ecarte = true
      - r.moral -= 10
      - g.humanite -= 1
      - g.influence_vernier += 2
    text: |
      Kerbrat ne discute pas. Il pose la carte sur la table, salue, et sort.

      À midi, tout le navire sait que le second ne commande plus. Je prends le quart, à la barre, sous les regards. Ballu fait exécuter mes ordres sans un mot de trop, et sans me regarder.

      À la relève, il s'arrête pourtant devant moi.

      « Il m'a sorti de l'eau, une fois. Et vous, capitaine, vous seriez revenu me chercher ? »

      À l'avant, Vernier n'a même pas besoin de parler.
---

Ma tête est encore lourde du vin de la veille quand Petit-Louis frappe à ma porte. Il pose l'eau et le biscuit sur la table, puis un papier plié en quatre.

« C'est tombé du coffre de maître Kerbrat, capitaine, pendant que je balayais. C'est le pays où on va ? »

Je déplie le papier. Une carte, tracée à la main : une côte qui se resserre, se tord, se divise en chenaux comme les doigts d'une main. Des chiffres partout, et des mots que je déchiffre mal : _brazas_, _arena_, _piedra_. À l'entrée, _Cabo de las Vírgenes_. Plus loin, au bord d'une anse, une croix et une ligne d'écriture serrée : _Ciudad del Rey Don Felipe_.

Un routier espagnol du détroit de Magellan : à la pointe des Amériques, la seule porte entre notre océan et la mer du Sud.

« Va me chercher maître Kerbrat. »

Je savais qu'il avait passé le détroit, mais je ne lui avais jamais demandé sur quel navire. Daubigny m'a informé qu'il avait un homme à bord ; il ne m'a pas dit lequel. Ni, à la réflexion, pour qui cet homme travaillait.

Kerbrat entre, voit la carte sur la table, et s'arrête. {% if sl.vin_sous_cle %}Sa main va à sa ceinture, comme la nuit du vin.{% else %}Il ne s'assied pas.{% endif %}

« Mon coffre ferme à clé, capitaine. »

Je cherche Petit-Louis des yeux. Il est déjà reparti.

« Vous avez servi les Espagnols, maître Kerbrat. »

« Oui. »

« Prisonnier ? »

« Au début. »

Il n'ajoute rien. Je pose le doigt sur la croix.

« Et cette ville ? »

« Ils l'avaient appelée du nom de leur roi. Quand nous sommes repassés, il n'y avait plus personne. »

« Plus personne ? »

« Ils étaient morts de faim. Presque tous. »
