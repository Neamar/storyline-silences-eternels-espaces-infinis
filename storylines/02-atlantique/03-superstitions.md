---
trigger:
  condition: sl.etape == 3
on_display:
  - sl.etape = 4
  - CHARACTER "Le Guen" "Vieux gabier de Douarnenez, né coiffé."
actions:
  "Frère Côme, laissez-lui sa coiffe.":
    operations:
      - r.moral += 5
    text: |
      Le Guen referme le poing sur son sachet et le renfonce sous sa chemise. Les gabiers regagnent leurs postes.

      Frère Côme me regarde longtemps, les lèvres serrées, puis s'éloigne vers la proue. Je l'entends prier, plus fort qu'il n'est nécessaire.

      Les jours suivants, je remarque que les hommes touchent leur médaille quand je passe près d'eux.
  "[Jeter la coiffe par-dessus bord]":
    operations:
      - r.moral -= 10
      - g.influence_vernier += 1
      - sl.coiffe_jetee = true
    text: |
      Je prends le sachet des mains de frère Côme et le lance moi-même. Il flotte un instant dans le sillage, puis disparaît.

      Le Guen ne dit rien. Il reste au bastingage jusqu'à la relève, à regarder l'endroit où il a coulé.

      À la relève, aucun gabier ne veut prendre son quart dans la mâture avec lui.
  "Bénissez-la, mon frère, et qu'on n'en parle plus.":
    operations:
      - r.moral += 3
    text: |
      Frère Côme ouvre la bouche, la referme. Il regarde le sachet, puis les hommes qui attendent.

      Il le bénit enfin, vite, à mi-voix, sans me regarder.

      Le Guen baise le sachet et le remet sous sa chemise. Il me fait un signe de tête que je n'avais encore reçu d'aucun gabier.
---

Les voix montent du tillac, près du grand mât. Je sors de ma chambre.

Frère Côme tient à bout de bras un petit sachet de cuir au bout d'un cordon rompu. En face de lui, Le Guen, un vieux gabier de Douarnenez, le cou nu et les poings serrés. Autour, les hommes se sont arrêtés de travailler.

« C'est une coiffe, capitaine, dit Le Guen. La peau que j'avais sur la tête en naissant. Ma mère l'a cousue là-dedans. Un homme né coiffé ne se noie pas. Trente ans que je monte là-haut, et je ne suis jamais tombé. »

Il jette un regard vers la mâture, puis vers moi.

« Je savais ce qu'on dit de ce navire, quand j'ai signé. C'est pour ça que je la garde sur moi. »

« Une superstition de païen, coupe frère Côme. On ne confie pas son salut à un morceau de peau. Ce qui protège un chrétien, c'est la grâce de Dieu, et rien d'autre. Ceci doit aller à la mer. »

Un murmure parcourt le tillac. Plusieurs hommes portent la main à leur cou, où pend leur propre médaille, leur propre amulette.

Adossé à la lisse, Vernier observe la scène, les bras croisés.

« Une coiffe, un scapulaire, un saint prépuce... Chacun ses reliques, mon frère. Les vôtres ont simplement meilleure réputation. »

Frère Côme rougit, et se tourne vers moi.

« Capitaine. Si vous la lui laissez, vous leur dites qu'ils ont raison d'avoir peur de ce navire. »

Il ne le dit pas, mais je sais ce qu'il pense : _et de celui qui le commande_.
