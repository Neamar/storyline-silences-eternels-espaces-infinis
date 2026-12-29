---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, premiere_soupe suit
  condition: sl.etape == 2 AND s.embarquement.repris_de_justice
  weight: 2
on_display:
  - CHARACTER "Jacquot" "Un repris de justice."
  - CHARACTER "Le More" "Un repris de justice."
actions:
  "Ballu a raison. Qu'ils montent.":
    operations:
      - r.moral += 5
      - g.humanite -= 1
      - g.influence_vernier -= 1
    text: |
      Ballu les hisse par le col jusqu'au tillac, un par un. Ils tirent sur les cordages entre deux vomissements, et les anciens rient de les voir faire. Au coucher du soleil, plus personne ne grogne contre les doubles quarts.

      Vernier est monté avec eux, sans qu'on le lui demande. Il se place à côté des plus faibles et tire pour deux. Quand Jacquot lâche le cordage et s'effondre, Vernier se penche pour le relever. Ballu lui saisit le poignet.

      « Laisse-le, l'Avocat. Il se relèvera tout seul. Celui qui tire pour deux, c'est celui qui veut qu'on lui doive quelque chose. »

      Jacquot se relève, seul, et reprend son cordage. Les anciens l'applaudissent. Vernier sourit, s'incline, et retourne à sa place. Pour une fois, personne ne rit avec lui.

      Dans l'entrepont, à la nuit, Jacquot raconte à qui veut l'entendre qu'il a tenu son quart. Il ne parle pas de Vernier.
  "Laissez-les jusqu'à ce que la mer se calme. Maître Lhuillier verra ce qu'il peut faire.":
    enabled: r.vivres >= 10
    operations:
      - r.moral -= 5
      - r.vivres -= 10
      - g.humanite += 1
    text: |
      Lhuillier descend avec son coffre et en sort un flacon. Avant de servir quiconque, il y goûte, les yeux mi-clos.

      « Il faut s'assurer qu'il n'a pas tourné. »

      Puis il verse à chacun un doigt d'un liquide brun. L'entrepont sent bientôt l'eau-de-vie.

      « Un remède ancien : il ne guérit rien, mais on s'en soucie moins. »

      Sur le tillac, ceux qui doublent les quarts grognent :

      « Le gibier de potence se soûle, et nous on manœuvre… »
---

Golfe de Gascogne.

Depuis trois jours, la houle vient de l'ouest, longue et grise, et le navire roule bord sur bord.

Les hommes du prévôt n'avaient jamais vu que la Loire, et encore à travers les barreaux de leur prison. Ils gisent dans l'entrepont, entre les hamacs, dans l'odeur aigre du vomi. Certains appellent leur mère. L'un d'eux a juré qu'il se jetterait à l'eau si ça ne s'arrêtait pas ; un matelot lui a répondu en ricanant que c'était le meilleur remède.

Ballu descend l'échelle, un seau d'eau de mer à la main, et le vide sur les corps.

« Debout ! C'est la houle qui fait les marins. Les cordages ne se tirent pas tout seuls. »

Quelques-uns se lèvent, verts, et se raccrochent aux hamacs.

Un seul se tient droit : Vernier. Il passe de hamac en hamac, une écuelle d'eau à la main, soulève une tête, essuie une bouche, et parle, toujours.

« Mâche ce biscuit, Jacquot. Le ventre vide, c'est pire. »

Je lui demande comment il fait.

« Trois ans au pain du roi, capitaine. Après ça, plus rien ne me retourne l'estomac. »

Dans le coin le plus sombre, un homme ne gémit pas. Malade comme les autres, il murmure, le front contre la coque, dans une langue que personne ici ne connaît.

Kerbrat me rejoint au pied de l'échelle, et suit mon regard.

« Le More. Un Grenadin. Il dit qu'il est chrétien. »

Puis il revient aux autres.

« Quinze hommes de moins à la manœuvre. Les autres doublent leurs quarts. Ils grognent. »
