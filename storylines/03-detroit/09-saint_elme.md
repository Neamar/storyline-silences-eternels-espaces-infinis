---
trigger:
  condition: sl.etape == 9
on_display:
  - sl.etape = 10
actions:
  "Frère Côme, chassez ce qui la tient.":
    operations:
      - r.moral += 5
      - g.humanite -= 1
    text: |
      Côme s'agenouille près d'elle, le crucifix levé, et commence en latin. Il cherche ses mots, s'arrête, reprend une phrase au début.{% if NOT sl.lhuillier_aux_fers %} Personne ne le remarque, sauf peut-être Lhuillier.{% endif %} Il asperge Jeanne d'eau bénite, lui pose le crucifix sur le front, et elle se cabre sous le métal froid.

      Puis, d'un coup, elle cesse de se débattre. Elle reste sur les planches, les yeux ouverts, sans savoir où elle est.

      « Il est sorti ! » crie quelqu'un. Les hommes se signent. Au-dessus de nous, les flammes bleues se sont éteintes ; personne ne les a vues partir.

      Côme se relève, les joues brûlantes, plus grand que je ne l'ai jamais vu. Le lendemain, les hommes se signent quand Jeanne passe, et s'écartent.

      {% if NOT sl.lhuillier_aux_fers %}

      Tard dans la nuit, je vois Lhuillier frapper à la porte des passagères. Il glisse dans la main de Jeanne le flacon brun de sa trousse, et lui referme les doigts dessus.

      {% endif %}
  "Maître Lhuillier, c'est votre affaire.":
    enabled: NOT sl.lhuillier_aux_fers
    operations:
      - sl.lhuillier_a_soigne_jeanne = true
      - r.moral -= 10
      - g.humanite += 1
    text: |
      Lhuillier ne regarde pas Côme. Il glisse sa veste roulée sous la tête de Jeanne, lui tourne le visage sur le côté, et attend, une main sur son épaule, en comptant à voix basse. Les convulsions s'espacent, puis cessent. Au-dessus de nous, les flammes bleues se sont éteintes ; personne ne les a vues partir.

      Il sort de sa trousse un flacon brun, en fait couler quelques gouttes entre les lèvres de Jeanne, et le lui laisse dans la main. Elle le serre contre elle, sans ouvrir les yeux.

      Côme se signe, et s'en va sans un mot. Derrière moi, un matelot se signe aussi.

      « Une potion de sorcière, ça. »
  "[La porter moi-même dans sa cabine]":
    operations:
      - r.moral -= 5
      - g.humanite += 1
      - g.influence_vernier += 1
    text: |
      Je la soulève. Elle ne pèse rien ; elle se débat encore contre ma poitrine. Je traverse le tillac entre les hommes qui s'écartent, et je la dépose sur sa couchette.

      {% if sl.lhuillier_aux_fers %}

      Il n'y a pas de chirurgien. Je lui tiens la tête jusqu'à ce que les convulsions cessent. Côme prie derrière la porte, assez fort pour que tout le navire l'entende.

      {% else %}

      Lhuillier me suit et referme la porte sur Côme. Il attend que les convulsions cessent, puis sort de sa trousse le flacon brun, en fait couler quelques gouttes entre les lèvres de Jeanne, et le lui laisse dans la main. Elle le serre contre elle, sans ouvrir les yeux.

      {% endif %}

      Quand je ressors, les flammes bleues se sont éteintes. Sur le tillac, on parle bas. Pour une fois, Vernier se tait : les hommes s'en chargent.

      « Le capitaine a passé la nuit dans la cabine de la petite. Il paraît qu'elle était malade. »
---

La tempête nous prend au mouillage, de nuit. L'ancre chasse ; tout l'équipage est sur le pont, à filer du câble sous la neige.

Puis les hommes s'arrêtent de travailler, l'un après l'autre, et lèvent la tête.

Au sommet des mâts, au bout des vergues, des flammes bleues dansent sans brûler. Elles crépitent dans le vent comme de la graisse dans une poêle.

{% if NOT s.crises.chat_mange %}
Sous un rouleau de cordage, Maître Moustache crache contre le ciel, le poil hérissé comme une brosse.
{% endif %}

Frère Côme tombe à genoux.

« Saint Elme ! Le grand saint Elme veille sur nous ! »

Quelques hommes s'agenouillent avec lui. D'autres reculent. Près de moi, un vieux gabier murmure :

« C'est pas un saint. C'est eux. Ceux de l'autre voyage. Ils reviennent chercher leur navire. »

Sur la dunette, la porte des passagères s'est ouverte. Jeanne Rivière est sortie en chemise, un châle sur les épaules, et regarde les flammes, émerveillée.

« Capitaine, est-ce que ça brûle, si on les touche ? Est-ce que… »

Son regard se vide au milieu de la phrase. Elle tombe d'un bloc, sans tendre les mains.

Sur les planches, elle se tord. Ses talons battent le pont, sa tête cogne, une écume rose lui monte aux lèvres. Dans la lumière bleue, ses yeux sont blancs.

Personne ne bouge.

« Le diable », souffle quelqu'un. « Elle a le diable au corps. »

« Une sorcière. Voilà ce qu'on a embarqué. En Lorraine, on les brûle pour moins que ça. »

Côme se relève, le crucifix au poing, et marche sur elle.

{% if sl.lhuillier_aux_fers %}

Au fond de la cale, on entend la voix de Lhuillier monter par l'écoutille, qui demande ce qui se passe.

{% elif sl.alambic_garde %}

Lhuillier se jette entre eux. Il sent l'eau-de-vie à trois pas, mais ses mains, pour une fois, ne tremblent pas.

{% else %}

Lhuillier se jette entre eux, les mains tremblantes.

{% endif %}

{% if s.atlantique.passageres_rationnees AND NOT sl.lhuillier_aux_fers %}

« Je vous avais prévenu qu'elle avait besoin de boire son eau, capitaine. »

{% endif %}
