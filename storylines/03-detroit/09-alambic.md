---
trigger:
  # Seulement avec Vargas, juste avant le Saint-Elme
  condition: g.artificier == "vargas" AND sl.etape == 9
  weight: 2
on_display:
  - r.coque -= 10
  - r.cargaison -= 5
actions:
  "[Faire jeter l'alambic par-dessus bord]":
    text: |
      Ballu remonte le serpentin et la cucurbite, encore tièdes, et les jette à la mer depuis le plat-bord. Le cuivre brille un instant dans l'eau noire.

      Vargas salue, comme un gentilhomme qui a perdu au jeu. Lhuillier regarde l'endroit où l'alambic a coulé, longtemps après qu'il n'y a plus rien à voir.
  "Monsieur Vargas, vous finirez le détroit aux fers.":
    operations:
      - sl.vargas_aux_fers = true
      - r.moral += 5
      - g.influence_vernier += 1
    text: |
      Vargas tend les poignets avant qu'on les lui prenne, avec un sourire d'homme du monde. Les hommes ne sont pas fâchés de voir l'étranger dans la cale.

      Lhuillier, lui, reste libre : il me faut un chirurgien. Vernier n'a pas besoin de le faire remarquer, mais il le fait quand même.

      « L'Italien aux fers, et le chirurgien qui buvait avec lui retourne à ses malades. Il y a une justice pour les étrangers, et une autre pour les amis du capitaine. »
  "Aux fers, tous.":
    operations:
      - sl.lhuillier_aux_fers = true
      - r.moral += 5
      - g.influence_vernier -= 1
    text: |
      {% if g.cuisinier == "piquet" %}

      On les enchaîne tous les trois à la même barre, dans la cale : Vargas, qui proteste en trois langues, Piquet, qui chante, et Lhuillier, qui ne dit rien.

      {% else %}

      On les enchaîne tous les deux à la même barre, dans la cale : Vargas, qui proteste en trois langues, et Lhuillier, qui ne dit rien.

      {% endif %}

      Les hommes approuvent : le capitaine n'épargne pas ses officiers.

      Il n'y a plus de chirurgien à bord.
  "Montez-le sur le tillac, sous mes yeux. Les hommes ont froid.":
    operations:
      - sl.alambic_garde = true
      - r.moral += 10
      - r.cargaison -= 5
    text: |
      On remonte l'alambic sur le tillac, au pied du grand mât, loin de la poudre. Le soir, chaque homme reçoit sa goutte d'eau-de-vie : elle brûle la gorge, et pour la première fois depuis le cap Froward, on entend chanter dans l'entrepont.

      Vargas tient le feu lui-même. Lhuillier ne s'éloigne jamais beaucoup.
---

Je suis réveillé par l'odeur avant le cri. Une odeur de vin chaud, de résine, et de fumée.

« Au feu ! Au feu dans la cale ! »

L'entrepont est plein de fumée et d'hommes qui toussent. Au fond de la cale, à l'arrière, contre la cloison de la Sainte-Barbe, des flammes bleues courent sur le plancher, et sur un tonneau.

Ballu forme la chaîne des seaux. Une voix couvre la sienne :

« Pas d'eau ! Pas d'eau, malheureux, elle va s'étendre ! Du sable ! »

C'est Vargas, en chemise, les mains noires. Il plonge les bras dans le lest, et jette le sable à pleines poignées. On l'imite, puis on étouffe le reste sous une voile mouillée. Le feu s'éteint comme il est venu.

À la lanterne, on découvre ce qui brûlait : un chaudron de cuivre coiffé d'un chapiteau, d'où part un tuyau en serpentin qui plonge dans un baquet. Un alambic. Autour, des bouteilles, et un tonneau du comptoir, ouvert.

{% if g.cuisinier == "piquet" %}

Piquet est là, les sourcils roussis, un gobelet encore à la main.

« Pour la science, capitaine ! Pour la science ! »

{% else %}

Goupil, qui a suivi la chaîne des seaux, regarde le tonneau ouvert.

« Le vin du comptoir. Je l'avais bien dit, qu'il sonnait faux. »

{% endif %}

Lhuillier est assis sur une caisse, à l'écart. Il a les yeux brillants et la voix trop douce.

« De l'eau-de-vie, capitaine. Pour les plaies. Et pour le froid. »

Vargas essuie ses mains noires sur sa chemise.

« _Aqua vitae_, capitaine. Les médecins de Florence en donnent aux mourants. Il n'y a rien de plus pur. »

{% if sl.glace_fondue %}

C'est moi qui lui ai donné l'idée, en faisant fondre la glace à bord.

{% endif %}

Kerbrat pose la main sur la cloison de la Sainte-Barbe. Le bois est chaud.

« La poudre est derrière, capitaine. À trois pieds. »
