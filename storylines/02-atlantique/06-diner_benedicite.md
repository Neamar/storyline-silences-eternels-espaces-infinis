---
trigger:
  condition: sl.etape == 6
on_display:
  - sl.etape = 7
actions:
  "Le roulis, mon frère ?":
    text: |
      Jeanne rit la première, puis Lhuillier, et Solange Ozanne sourit derrière sa main. Frère Côme sourit aussi, du bout des lèvres, et garde les yeux baissés jusqu'à ce que Petit-Louis desserve.
  "Le Seigneur entend l'intention, maître Lhuillier, pas la grammaire.":
    text: |
      Frère Côme me jette un regard de gratitude, si vif que j'en suis presque gêné.

      Lhuillier lève son verre vers lui.

      « À l'intention, donc. »

      Côme ne boit pas.
  "[Remplir les verres]":
    text: |
      Je prends la cruche et fais le tour de la table. Les passagères couvrent leur verre de la main après un doigt de vin ; Kerbrat aussi. Lhuillier, non.

      Je me sers en dernier, jusqu'au bord. Solange Ozanne me regarde faire, sans rien dire.
---

Petit-Louis a dressé la table dans ma chambre : une nappe, les gobelets d'étain, et le chandelier vissé au plateau, à cause du roulis. Mes invités ne sont pas encore là. Je me sers un verre de vin, puis un second.

{% if NOT sl.destination_revelee %}

Depuis Tenerife, je revois les visages des hommes au pied du grand mât, quand Vernier a parlé à ma place.

{% elif sl.punition_hamon == "fouet" %}

Depuis le jugement, j'entends encore les hommes compter les coups à mi-voix.

{% elif sl.punition_hamon == "cale" %}

Depuis le jugement, je n'entends plus que le silence sur le pont, quand Hamon était sous la quille.

{% elif sl.punition_hamon == "main" %}

Depuis le jugement, j'entends encore le cri de Hamon, et le bruit du couteau qui entre dans les chairs et dans le bois.

{% else %}

Depuis le jugement, j'entends encore les rires, à l'avant, et le nom de l'Avocat.

{% endif %}

Je vide mon verre. Petit-Louis me regarde faire, puis remet la cruche à sa place, sans rien dire.

Kerbrat arrive le premier, à l'heure exacte, et s'assied sans un mot. Puis Lhuillier, rasé de frais ; il sent le clou de girofle. Puis frère Côme. Les passagères viennent ensemble : Marguerite Lestang, droite comme à la messe, Solange Ozanne, un châle sur les épaules, et Jeanne Rivière, qui regarde partout à la fois.

« C'est donc ici que vous dormez, capitaine ? Et cette carte, c'est le détroit ? Maître Kerbrat, est-il vrai que vous l'avez déjà passé ? »

Kerbrat lève les yeux de son assiette vide.

« Une fois. »

« Et comment est-ce ? »

« Froid. »

Lhuillier rit dans sa barbe. Solange Ozanne pose la main sur le bras de Jeanne.

« Laissez-les donc s'asseoir, ma chère. Nous avons plusieurs mois pour nos questions et leurs réponses. »

{% if g.cuisinier == "piquet" %}

Piquet a tué une poule pour l'occasion ; elle arrive rôtie, au lard et aux oignons, et Jeanne applaudit.

{% else %}

Goupil a consenti à tuer une poule pour l'occasion. Il l'a fait bouillir jusqu'à ce qu'elle n'ait plus aucun goût.

{% endif %}

Frère Côme se lève pour le bénédicité. Nous baissons la tête.

« _Benedic, Domine, nos et haec tua dona, quae de tua largitate sumus sumpturus..._ »

« _Sumpturi_ », murmure Lhuillier.

Le silence tombe sur la table. Frère Côme rougit jusqu'aux oreilles. Il reprend :

« _... sumpturi. Per Christum Dominum nostrum._ »

« _Amen._ »

Lhuillier déplie sa serviette.

« Pardonnez-moi, mon frère. Une vieille habitude de collège. »

« C'est le roulis, maître Lhuillier. Il me fait perdre le fil. »

Ce soir, la mer est d'huile. Tous les regards se tournent vers moi.
