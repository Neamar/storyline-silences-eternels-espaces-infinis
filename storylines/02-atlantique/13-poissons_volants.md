---
trigger:
  condition: sl.etape == 13
on_display:
  - sl.etape = 14
  - r.vivres += 5
actions:
  "Allez-y, Vargas. Que les dames aient leur spectacle.":
    condition: g.artificier == "vargas"
    enabled: r.cargaison >= 8
    operations:
      - r.cargaison -= 8
      - r.vivres += 15
      - r.moral += 10
    text: |
      Vargas fait tendre un filet entre le canot et la poupe, puis tire ses fusées une à une, au ras de l'eau, en arc de cercle. Elles sifflent, ricochent, crachent des gerbes vertes et dorées. Le banc fuit la lumière, droit dans le filet.

      Sur la dunette, les passagères applaudissent. Jeanne crie de joie à chaque fusée. Vargas salue, trempé jusqu'aux genoux.

      « Biringuccio, de Sienne. Je l'ai un peu amélioré. »

      Kerbrat regarde les dernières étincelles s'éteindre sur l'eau.

      « Des feux de joie. Pour des poissons. »

      {% if g.cuisinier == "piquet" %}
      Piquet en fait griller la moitié sur le potager, et sale le reste en chantant. Pour une fois, personne ne compte les rations.
      {% else %}
      Goupil sale tout, jusqu'à la dernière bonite. Puis, après un long calcul sur sa tablette, il en fait griller une par homme. Les hommes l'acclament pour la première fois.
      {% endif %}
  "Allez-y, maître Mauduit.":
    condition: g.artificier == "mauduit"
    enabled: r.cargaison >= 3
    operations:
      - r.cargaison -= 3
      - r.vivres += 15
      - r.moral += 5
    text: |
      Mauduit prépare sa charge sans se presser : un petit baril goudronné, lesté d'un boulet, la mèche glissée dans un tuyau de plume enduit de cire. Il l'allume, compte à voix basse, et le lance au milieu du banc.

      Le coup est sourd, presque rien. La mer se bombe, blanchit. Puis les bonites remontent, le ventre en l'air, par dizaines.

      On met le canot à l'eau pour les ramasser. Je le regarde s'éloigner du bord plus longtemps qu'il ne faudrait.

      Mauduit essuie ses mains sur ses chausses.

      « Trois livres de poudre. Deux cents livres de poisson. »

      {% if g.cuisinier == "piquet" %}
      Piquet en fait griller la moitié sur le potager, et sale le reste en chantant. Pour une fois, personne ne compte les rations.
      {% else %}
      Goupil sale tout, jusqu'à la dernière bonite. Puis, après un long calcul sur sa tablette, il en fait griller une par homme. Les hommes l'acclament pour la première fois.
      {% endif %}
  "Les poissons volants suffiront. La poudre est pour le comptoir.":
    text: |
      L'artificier n'insiste pas. Les bonites suivent le navire jusqu'à midi, puis s'enfoncent et disparaissent.

      Les hommes les regardent partir. Puis ils retournent à leurs poissons volants, et mangent sans rien dire.
---

Pendant la nuit, le vent est tombé presque tout à fait, et la mer s'est faite lisse comme un miroir.

Au quart de minuit, les hommes de veille les ont entendus tomber sur le pont, d'abord un par un, puis comme une averse. Attirés par le fanal de poupe, des poissons gros comme la main, avec des nageoires longues comme des ailes, ont volé par-dessus le plat-bord pour venir mourir sur le tillac. Certains sont entrés par les sabords jusque dans l'entrepont. Au petit jour, il y en a partout.

Les hommes les ramassent en riant. Un poisson tombe dans la chemise de Petit-Louis, qui hurle en se tortillant, et Ballu rit si fort qu'il doit s'asseoir sur un tonneau.

{% if NOT s.crises.chat_mange %}
Maître Moustache ne sait plus où donner de la tête : un poisson dans la gueule, un sous chaque patte, il gronde dès qu'on approche.
{% endif %}

Le Guen en tient un par la queue, et le montre à qui veut le voir.

« La mer nous nourrit. C'est un bon signe, ça. »

Frère Côme hausse les épaules : c'est la Providence, pas un signe. Mais il sourit, lui aussi.

Je me penche par-dessus le plat-bord. Sous la surface, des ombres rapides filent autour de la coque : un banc de bonites, qui chassait les poissons volants, et qui nous suit maintenant. Les hommes jettent leurs lignes sans succès : elles nagent trop profond.

L'artificier me rejoint, et regarde l'eau avec moi.

{% if g.artificier == "vargas" %}
« Capitaine, j'ai dans la Sainte-Barbe quelques fusées destinées au comptoir. Pour célébrer, peut-être, ou pour effrayer les sauvages. Si vous me laissez les tirer, je vous mets ce banc dans un filet, et je vous offre le spectacle en prime. »
{% else %}
« Un petit baril de poudre, capitaine. Je vous les fais remonter. »
{% endif %}
