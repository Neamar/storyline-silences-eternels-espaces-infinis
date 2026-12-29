---
trigger:
  # Toujours affiché, mais ne fait pas avancer sl.etape : premier_dimanche suit
  condition: sl.etape == 4
  weight: 2
actions:
  "Faites-les tirer avec la poudre, maintenant. Qu'ils entendent ce que ça fait.":
    enabled: r.cargaison >= 3
    operations:
      - r.cargaison -= 3
      - r.moral += 10
    text: |
      {% if g.artificier == "vargas" %}
      On jette un tonneau vide à la mer. Vargas le laisse dériver à deux cents pas, pointe lui-même la Lucrezia, et approche la mèche. Le coup part, la fumée nous aveugle ; quand elle se dissipe, le tonneau n'est plus qu'une poignée de douves sur l'eau. Les hommes hurlent de joie. Vargas salue, la main sur le cœur, comme au théâtre.
      {% else %}
      Les quatre pièces tirent l'une après l'autre, lentement, sans un raté. La fumée roule sur le pont, les oreilles sifflent, et les hommes rient comme des enfants. Mauduit passe sa main mutilée sur chaque fût encore chaud, et hoche la tête.

      « C'est bien. »
      {% endif %}

      Kerbrat, à côté de moi, compte les charges qui manquent.
  "Pas de poudre pour les mouettes. Recommencez à vide.":
    text: |
      Les hommes grognent, et recommencent. Écouvillon, lanterne, refouloir, boulet. Le soir venu, leurs mains font les gestes toutes seules.

      Le jour où il faudra tirer, ils ne réfléchiront pas. C'est tout ce que je leur demande.
---

{% if g.artificier == "vargas" %}
Vargas a demandé l'équipage pour l'exercice du canon. Il a ôté son pourpoint, retroussé ses manches de chemise, et fait détacher les quatre couleuvrines du tillac.

« Messieurs, je vous présente Bianca, Lucrezia, Fiammetta et Beatrice. Elles sont florentines ; comme toutes les florentines, elles sont belles et bruyantes, et elles demandent une attention constante sans jamais pardonner le moindre écart. »

Il montre chaque geste comme un maître de danse : l'écouvillon pour nettoyer l'âme, la lanterne à poudre, le refouloir, le boulet, la bourre. Puis il trace une courbe dans l'air, du bout du doigt.

« Tartaglia l'a démontré : le boulet ne va jamais droit. Il monte, il hésite, et il retombe vers les flots. C'est un homme ivre. »

Les hommes rient. Un matelot lance :

« Et elle mord, la Lucrèce ? »

« Comme toutes les Florentines, mon ami : quand on lui manque de respect. »
{% else %}
Mauduit a demandé l'équipage pour l'exercice du canon. Il fait détacher les quatre couleuvrines du tillac, et ne dit que l'essentiel.

« Écouvillon. Lanterne. Refouloir. Boulet. Bourre. »

Il montre chaque geste une fois, puis le fait répéter par chacun. Encore. Encore. Toute la matinée. Les hommes soupirent, échangent des regards ; certains se moquent de sa lenteur, dans son dos.

Mauduit a les deux mains sur le refouloir, penché sur la bouche d'une pièce, quand un plaisantin crie « Feu ! » dans son dos, du côté de sa mauvaise oreille. Mauduit n'entend rien. Le jeune matelot qui tient la mèche, lui, a entendu, et l'approche de la lumière. Mauduit voit la mèche descendre : il lâche le refouloir et lui saisit le poignet. Quelques rires, nerveux.

Mauduit lève sa main gauche, celle qui n'a que trois doigts.

« Les deux autres, c'est un servant qui a mis le feu trop tôt. À La Rochelle. Attends toujours l'ordre. »

Les rires se taisent. On recommence.
{% endif %}

Petit-Louis court de la soute aux pièces, un baril de poudre vide dans les bras, fier comme un page.

{% if s.embarquement.repris_de_justice %}
Les hommes du prévôt ont pris place aux pièces avec les autres. Certains manient l'écouvillon comme s'ils avaient fait ça toute leur vie ; je préfère ne pas savoir où.
{% else %}
Trente hommes, c'est trop peu. Pour servir les quatre pièces et tenir la manœuvre en même temps, il en faudrait dix de plus. Kerbrat le sait. Moi aussi. Trop tard pour les regrets, il faut espérer que nous ne ferons pas de mauvaises rencontres.
{% endif %}
