---
trigger:
  condition: sl.etape == 16
on_display:
  - sl.etape = 17
actions:
  "C'est vrai. Je l'ai dit.":
    operations:
      - r.moral -= 10
      - g.humanite += 1
      - g.influence_vernier -= 1
    text: |
      {% if g.secret_diner == "naufrage" %}
      « J'ai pris le canot. Il était plein. Je ne suis pas revenu. »

      Un matelot, dans la file :

      « Et nous, capitaine ? »

      « Cette fois, le capitaine restera à bord. »
      {% elif g.secret_diner == "comptoir" %}
      « Le comptoir n'existe pour aucun roi. Si les Espagnols nous prennent, ils nous pendront. Ne les laissons pas nous prendre. »
      {% else %}
      « Ma femme m'attend, et son père me tient. C'est moi qu'il tient. Pas vous. Je rentrerai avec vous, ou je ne rentrerai pas. »
      {% endif %}

      Vernier ouvre la bouche, puis la referme.

      Les hommes boivent leur eau sans un mot. Ils me regardent autrement, et je ne saurais dire si c'est mieux. Ballu crache par-dessus bord, tend sa tasse au tonnelier, et tonne aux hommes de reprendre leurs postes.
  "Un faussaire vous parle de mensonges ?":
    operations:
      - r.moral -= 5
      - g.humanite -= 1
      - g.influence_vernier += 2
    text: |
      « Imiter la parole des autres, c'est son métier. Il a imité celle des notaires ; il peut bien imiter la mienne. »

      Quelques rires. Vernier s'incline, sans se troubler.

      « Mot pour mot, capitaine. Je n'ai rien à imiter. »

      Il boit enfin sa tasse, lentement.

      Les rires se sont tus. La file avance de nouveau, et chacun, en passant devant moi, regarde ailleurs.
  "Ballu. Aux fers.":
    operations:
      - r.moral -= 5
      - g.humanite -= 1
      - g.influence_vernier += 3
    text: |
      Ballu s'avance. {% if sl.kerbrat_ecarte %}Il prend son temps.{% endif %} Vernier vide sa tasse d'un trait, puis tend lui-même les poignets.

      « On enchaîne celui qui répète, mes amis. Pas celui qui a fait. Retenez-le. »

      Les fers claquent au pied du grand mât. Toute la soirée, la file passe devant lui. Certains lui laissent le fond de leur tasse.

      Je le fais relâcher au matin : il faut des bras à la manœuvre. Il me remercie, très poliment.
  "[Regarder Solange Ozanne]":
    operations:
      - sl.liaison_devinee = true
      - g.influence_vernier -= 2
    text: |
      Je lève les yeux vers la dunette.

      Solange Ozanne soutient mon regard un instant, puis baisse les yeux vers ses mains, posées sur la lisse.

      Vernier a suivi mon regard. Il la voit, lui aussi. Sa phrase suivante hésite, cherche son chemin, et s'arrête.

      « Enfin... chacun jugera. »

      Il boit sa tasse d'un trait et retourne à l'avant. Les hommes se regardent : jamais l'Avocat n'a plaidé si court. Ils ne comprennent pas pourquoi.

      Cette nuit-là, sur le tillac, le pas de Solange ne dépasse pas sa cabine.
  "[Regarder Lhuillier]":
    operations:
      - g.influence_vernier += 1
    text: |
      Je baisse les yeux vers Lhuillier.

      {% if g.secret_diner == "naufrage" %}
      Il ne bouge pas. Il me regarde comme s'il attendait ce regard depuis longtemps.
      {% else %}
      Il lève son gobelet, surpris, comme pour trinquer.
      {% endif %}

      Vernier a suivi mon regard, et sourit.

      « C'est le chirurgien que vous soupçonnez, capitaine ? Il dormait. »

      Les rires partent de la file, et gagnent tout le pont.

      {% if g.secret_diner == "naufrage" %}
      Lhuillier ne rit pas avec les autres, et ne me quitte pas des yeux.
      {% else %}
      Lhuillier rit avec eux, et boit à ma santé.
      {% endif %}
  "[Regarder Kerbrat]":
    condition: sl.kerbrat_ecarte
    operations:
      - sl.kerbrat_soupconne = true
      - r.moral -= 5
      - g.influence_vernier += 2
    text: |
      Je me tourne vers Kerbrat. Il soutient mon regard ; il a compris avant moi ce que je pense.

      « J'étais à la barre, capitaine. »

      Il n'ajoute rien. Vernier, si.

      « Le second, maintenant ? Vous lui avez déjà pris ses quarts, capitaine. Que vous reste-t-il à lui prendre ? »

      Ballu pose sa tasse sur le tonneau sans l'avoir bue, et va se placer à côté de Kerbrat.
---

Le soir, à la distribution de l'eau.

Le tonnelier a monté un tonneau au pied du grand mât, et mesure chaque ration à la tasse d'étain. Les hommes font la queue en silence, les yeux sur la tasse. Personne ne boit tout de suite : on garde l'eau dans la bouche le plus longtemps possible.

Sur la dunette, les passagères cherchent le peu de fraîcheur du soir. Solange Ozanne est accoudée à la lisse. Lhuillier, assis sur un rouleau de cordage au pied de l'échelle, s'évente avec son chapeau, un gobelet à la main, qu'il ne tend pas au tonnelier.

{% if sl.kerbrat_ecarte %}
Kerbrat est adossé à l'échelle, les bras croisés. Il n'a plus de quart à prendre.
{% else %}
Kerbrat est à la barre.
{% endif %}

Vernier reçoit sa tasse, la regarde, et ne la boit pas. Il se tourne vers la file.

« Une tasse. Il faudra s'y faire, mes amis. Le capitaine a ses raisons, d'ailleurs. Il les dit, quand il a bu, et qu'il se croit entre gens de bonne compagnie. »

{% if g.secret_diner == "naufrage" %}
« Tout Nantes savait qu'il avait déjà commandé ce navire ; pas la suite. La suite, la voici, de sa bouche même : “J'ai pris le canot, et je ne suis pas revenu chercher les autres.” »

Il laisse le silence s'installer.

« Les autres, mes amis. Des hommes comme moi, comme vous, qui faisaient la queue pour leur eau. »

Des têtes se tournent vers le canot, retourné sur ses chantiers.

« Comptez combien il en porte. »
{% elif g.secret_diner == "comptoir" %}
« Vous savez où nous allons. Mais savez-vous pour qui ? Ni pour le roi de France, ni pour celui d'Espagne. De sa bouche même : “Si l'on nous prend, personne ne viendra nous réclamer.” »

Il laisse le silence s'installer.

« Personne, mes amis. Les Espagnols nous pendront comme pirates, et en France, on dira qu'on ne nous connaît pas. Encore faut-il que Dieu nous laisse arriver à destination ! Notre capitaine le sait. Il nous y mène quand même. »
{% else %}
« Vous vous demandez pourquoi un homme qui a perdu ce navire une fois accepte de le reprendre ? Écoutez-le plutôt : “Son père me tient, et si je reviens les mains vides, c'est elle qui paiera.” »

Il laisse le silence s'installer.

« Elle, c'est sa femme. La fille du père Daubigny. Quand il faudra choisir entre la cargaison de son beau-père et vos ventres, mes amis, devinez ce qu'il choisira. »
{% endif %}

{% if sl.passageres_rationnees %}
Il lève sa tasse vers la dunette.

« Il a déjà pris l'eau des dames. La prochaine, ce sera la vôtre. »
{% endif %}

Ce sont mes mots. Je les ai dits dans ma chambre, la nuit du dîner. Je ne les aurais pas formulés ainsi si j'avais su que l'équipage les entendrait.

{% if sl.kerbrat_ecarte %}
Kerbrat, contre l'échelle, me regarde. Ses yeux sont de verre : de la compassion, ou du mépris, je ne saurais plus dire.
{% endif %}

La file s'est arrêtée. Le tonnelier tient la tasse en l'air, et attend, comme les autres.
