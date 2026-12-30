---
trigger:
  condition: sl.etape == 23
on_display:
  - sl.etape = 24
  - g.chapitre = "detroit"
actions:
  "Quelques tonneaux, et nous repartons.":
    operations:
      - r.eau += 15
    text: |
      Le canot fait trois voyages avant la nuit. Au dernier, Ballu remonte à bord le premier, et ne se retourne pas vers la terre.

      Nous levons l'ancre avec la marée. Les tonneaux pleins se comptent sur les doigts. La ration ne bouge pas.
  "Remplissez tout ce qui tient l'eau, même s'il faut y passer trois jours.":
    operations:
      - r.eau += 40
      - r.vivres -= 3
      - r.equipage -= 1
    text: |
      Le canot fait la navette du matin au soir. À terre, les hommes creusent le lit du filet d'eau pour qu'il remplisse plus vite, et montent la garde à tour de rôle, l'arquebuse sur les genoux.

      La troisième nuit, un novice de garde ne revient pas. Au matin, on retrouve son tonneau près du trou, plein, bien bouché. Ses traces remontent la ravine. Le vent a effacé le reste.

      Nous l'appelons jusqu'à midi. Personne ne répond. Je finis par donner l'ordre de lever l'ancre.

      À l'avant, Vernier regarde la côte s'éloigner.

      « Encore un que le capitaine laisse derrière lui. »

      {% if sl.passageres_rationnees %}Ce soir-là, je fais porter aux passagères une cruche entière. Marguerite Lestang me remercie. Jeanne Rivière boit sans s'arrêter. Solange Ozanne ne dit rien.{% endif %}
  "Kerbrat, cette _aguada_ sur votre carte. Menez-nous-y.":
    condition: NOT sl.carte_confisquee
    operations:
      - r.eau += 40
      - r.vivres -= 2
    text: |
      Kerbrat nous fait longer la côte encore deux jours, la carte sous sa chemise, et jette l'ancre devant une entaille dans la falaise que je n'aurais jamais vue.

      Au fond coule une vraie rivière, froide, qui sent la neige. Sur un rocher, au-dessus de l'eau, une croix est taillée dans la pierre, et une date que le vent a presque effacée. Plus haut, trois tertres de pierres, alignés.

      Kerbrat regarde les tertres, et ne dit rien.

      Le canot fait la navette tout le jour. Au soir, le vent tourne à l'est et nous pousse vers la falaise : Kerbrat fait lever l'ancre sans attendre, les derniers tonneaux encore vides sur le pont.

      {% if sl.passageres_rationnees %}Ce soir-là, je fais porter aux passagères une cruche entière. Marguerite Lestang me remercie. Jeanne Rivière boit sans s'arrêter. Solange Ozanne ne dit rien.{% endif %}
---

{% if sl.carenage %}
Depuis la baie, nous suivons la côte vers le sud, à une lieue au large. Toujours les mêmes falaises basses, brunes, sans un arbre. Le vent souffle de la terre sans jamais faiblir, et il ne sent rien, ni l'herbe ni le bois.
{% else %}
La côte, enfin, sur tribord : des falaises basses, brunes, sans un arbre. Le vent souffle de la terre sans jamais faiblir, et il ne sent rien, ni l'herbe ni le bois.
{% endif %}

{% if sl.fumees_vues %}
Sur les collines, des fumées, encore. Les mêmes, ou d'autres. Personne ne les montre du doigt.
{% else %}
Sur les collines, des fumées immobiles. Personne ne les montre du doigt.
{% endif %}

Il nous faut de l'eau. Le tonnelier a fait le compte des tonneaux vides : {% if sl.tonneaux_donnes %}il en manque une douzaine, ceux qui sont partis vers le négrier. On remplira aussi les marmites du cuisinier.{% else %}il y en a trop.{% endif %}

Ballu descend à terre avec le canot, et revient au bout de deux heures, les bottes pleines de sable.

« Un filet d'eau, au fond d'une ravine. Saumâtre, mais ça se boit. Il faut des heures pour remplir un tonneau. »

Il regarde les falaises.

« La ravine tourne sans arrêt. On ne voit pas qui vient. »

{% if NOT sl.carte_confisquee %}
Kerbrat me prend à part. Il tire de sous sa chemise le routier espagnol, celui que Petit-Louis avait ramassé. Sur la carte du bord, cette côte est vide ; sur la sienne, plus au sud, il pose le doigt sur un mot : _aguada_.

« Les Espagnols ont trouvé de l'eau, là. Deux jours. Si la carte dit vrai. »
{% endif %}
