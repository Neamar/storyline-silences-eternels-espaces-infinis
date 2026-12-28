---
trigger:
  condition: sl.etape == 16
on_display:
  - sl.etape = 17
  - r.vivres -= 10
  - r.eau -= 10
actions:
  "Baptisez-les, maître Ballu. La Ligne ne se passe qu'une fois.":
    operations:
      - sl.fete_ligne = true
      - r.moral += 15
    text: |
      Une clameur monte du tillac. Ballu remet son bonnet, et redescend en distribuant déjà les rôles : il faudra un barbier, un greffier, un baquet, et quelqu'un pour faire le père la Ligne.

      Frère Côme me regarde, puis tourne les talons.

      « Je ne bénirai pas cela. Dieu demandera compte à ceux qui profanent le sacré. »

      Kerbrat attend qu'il soit loin.

      « Ivres, les hommes écoutent n'importe qui. »
  "Pas de mascarade à bord. Frère Côme a raison.":
    operations:
      - r.moral -= 10
      - g.influence_vernier += 1
    text: |
      Ballu remet son bonnet sans un mot, et redescend. Le Guen reste un instant, puis crache par-dessus le bord, du côté du vent.

      Frère Côme me remercie d'un signe de tête, trop appuyé.

      Petit-Louis, qui attendait au pied de l'échelle, regarde longtemps l'eau qui file le long de la coque. Puis il retourne à son ampoulette.

      Le soir, à l'avant, j'entends la voix de Vernier :

      « Le capitaine ne veut pas qu'on présente les novices à la mer. Je le comprends : sur ce navire, mieux vaut qu'elle ne regarde pas de trop près qui elle porte. »
---

La Ligne.

À midi, Kerbrat abaisse son arbalestrille, fait son calcul, et le refait.

« La Ligne, capitaine. »

Nous sommes au milieu du monde. Cette nuit, l'étoile du Nord touchera l'horizon ; dans quelques jours, elle aura disparu derrière nous, et il faudra apprendre d'autres étoiles.

La nouvelle fait le tour du navire plus vite que la relève. Une heure plus tard, Ballu monte sur la dunette, le bonnet à la main, Le Guen sur ses talons. En bas, au pied de l'échelle, les anciens attendent en souriant de toutes leurs dents.

« Capitaine. Y a des hommes à bord qui n'ont jamais passé la Ligne. La coutume veut qu'on les baptise. »

« Ceux qu'on ne baptise pas, ajoute Le Guen, la mer les reconnaît. Elle les reprend plus tard. »

Ballu compte sur ses gros doigts. Petit-Louis, d'abord, qui rougit jusqu'aux oreilles. Vernier, ensuite, qui salue comme si on l'appelait à la barre.

{% if s.embarquement.repris_de_justice %}
Les quinze hommes du prévôt, qui ne savent pas encore ce qui les attend.
{% endif %}

{% if g.artificier == "mauduit" %}
Mauduit, trente ans de sièges et pas une traversée. Il n'a pas entendu son nom ; on le lui répète, à gauche, et il hausse les épaules.
{% else %}
Vargas, qui proteste qu'à Florence on n'est baptisé qu'une fois, et qu'il l'a été par un évêque.
{% endif %}

« Et les dames, capitaine. À moins qu'elles ne paient leur gage : une bouteille chacunes, pour l'équipage. »

Frère Côme s'est approché. Il est blême.

« Un baptême ! Capitaine, on ne singe pas un sacrement. Il n'y a qu'un baptême, celui qui lave du péché. De l'eau de mer et des grimaces d'ivrogne, c'est se moquer du Christ. »

Vernier, adossé au grand mât, lève les yeux vers lui.

« Laissez-nous jouer, mon frère. Un faux baptême ne fait de mal à personne. Ce sont les vrais qui engagent. »

Frère Côme ouvre la bouche, et ne répond rien.

Ballu attend, le bonnet entre les mains.
