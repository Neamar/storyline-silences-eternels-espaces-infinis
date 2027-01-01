---
trigger:
  # La nuit de l'aiguade, si Andrés est à bord ; suite directe, sur les deux routes
  condition: s.detroit.espagnol_recueilli AND sl.aiguade != null
  weight: 201
actions:
  "Faites-le conduire à terre.":
    operations:
      - sl.andres_parti = true
      - CHARACTER "Andrés" "Survivant espagnol de Port-Famine. Débarqué, avec sa promesse de se taire."
      - g.humanite += 1
      - g.influence_vernier += 1
    text: |
      Ballu et deux hommes le mènent à la plage dans le canot, sans lanterne. Avant de descendre l'échelle, Andrés prend ma main dans les deux siennes, et la serre. Il ne dit rien ; Kerbrat n'a rien à traduire.

      Depuis le tillac, je le vois remonter les galets, puis disparaître vers la pointe, du côté de la cloche.

      Kerbrat reste près de moi.

      « Il tiendra parole, capitaine. Jusqu'au premier qui lui posera la question. »

      Au matin, la place d'Andrés est vide dans l'entrepont, et tout le monde sait pourquoi. Vernier le dit à la soupe, pour ceux qui l'auraient oublié.

      « Le capitaine a le cœur grand. Espérons que l'Espagnol ait la mémoire courte. »
  "Mettez-lui un fer au pied.":
    operations:
      - sl.andres_aux_fers = true
      - g.humanite -= 1
    text: |
      Kerbrat ne traduit pas. Il n'en a pas besoin.

      Andrés ne se débat pas. Ballu le descend dans la cale, et lui passe l'anneau à la cheville, au bout d'une chaîne scellée dans la membrure. Il regarde faire, sans rien dire. Puis il me regarde, moi, qui l'ai ramassé sur la plage de Port-Famine.

      Je remonte sans attendre qu'il parle.
---

Petit-Louis me secoue l'épaule, au milieu de la nuit.

« Capitaine. L'Espagnol. »

Sur le tillac, à l'avant, Andrés est à califourchon sur le plat-bord, un baluchon noué sur le dos, la main sur le câble de l'ancre. La plage n'est pas à deux encablures. Il n'a pas encore sauté. Quand il me voit, il ne bouge plus.

Kerbrat arrive, les pieds nus. Andrés lui parle longtemps, à voix basse, sans quitter sa position. Kerbrat traduit.

« Il dit que derrière la pointe, ce sont les siens. Il dit qu'ils étaient quatre cents à Port-Famine, et qu'il est le seul à revoir une église de son pays. Il dit qu'il ne dira rien de nous. Il le jure sur la Vierge. »

{% if sl.guide_andres %}

Il nous a menés baie après baie depuis le détroit, sans jamais se tromper, et sans jamais rien demander.

{% endif %}

{% if sl.aiguade == "verger" %}

Derrière la pointe, les frères comptent encore ce qu'on leur a volé. Il arrivera chez eux les mains vides, en venant de la mer.

{% elif sl.aiguade == "mission" %}

Derrière la pointe, le vieux frère avec qui nous avons troqué n'aura pas besoin de lui poser beaucoup de questions.

{% endif %}

Andrés a vu la carte de Daubigny. Il a lu les noms, baie après baie, jusqu'à la croix du comptoir.
