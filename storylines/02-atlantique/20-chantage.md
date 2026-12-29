---
trigger:
  condition: sl.etape == 20
on_display:
  - sl.etape = 21
actions:
  "[Descendre parler à frère Côme]":
    text: |
      Il ne m'entend pas approcher. Quand je pose la main sur son épaule, il sursaute comme un voleur.

      « Il s'est confessé, capitaine. Ce qu'il m'a dit appartient à Dieu. »

      Il replie son étole, la replie encore. Puis il ajoute, trop vite :

      « C'est un homme qui se repent. Il faudra le traiter avec charité. »

      Je ne lui ai rien demandé.
  "[Faire appeler Vernier]":
    text: |
      Vernier entre dans ma chambre en se frottant les genoux.

      « Le pont est dur, capitaine, pour un pénitent. »

      « Quelles lettres ? »

      Il sourit, et prend le temps de s'asseoir sans y être invité.

      « Le secret de la confession lie le prêtre, capitaine. Le pénitent est libre, mais je suis discret de nature. Frère Côme a la main légère, même pour les péchés graves : vous devriez essayer, capitaine. »
  "[Laisser l'Avocat à ses péchés]":
    text: |
      On n'écoute pas une confession. Je retourne à mes étoiles.

      Au matin, sur le tillac, frère Côme salue Vernier le premier.
---

Quelques nuits après la Ligne, je monte sur la dunette apprendre les étoiles du Sud. L'étoile du Nord a disparu derrière nous. Devant nous, bas sur l'horizon, quatre étoiles en croix que Kerbrat m'a montrées du doigt, sans les nommer.

En bas, près du canot, deux ombres. Frère Côme est assis sur le chantier, une étole sur les épaules. Vernier est à genoux devant lui, tête nue.

Une confession. Je vais pour me détourner quand le vent saute, et m'apporte la voix de Vernier.

« Mon père, je m'accuse d'avoir lu des lettres qui ne m'étaient pas adressées. »

{% if sl.fete_ligne %}
« C'était le soir de la Ligne, pendant que vous défendiez madame Rivière contre le baquet. »
{% else %}
« C'était le soir de la Ligne, pendant vos complies. Le capitaine nous avait privés de fête ; il fallait bien s'occuper. »
{% endif %}

Un temps.

« De fort belles lettres. Une écriture soignée, comme on n'en voit plus guère. Je m'y connais, mon père : on m'a condamné pour moins beau. »

Puis il baisse la voix, et je n'entends plus rien. Frère Côme a levé la main pour l'absoudre. Sa main reste en l'air, longtemps, puis retombe sur ses genoux.

Vernier se relève, se signe, et redescend dans l'entrepont. Frère Côme ne bouge pas.

Des lettres. Je pense au paquet que Marguerite Lestang serre contre elle, à son ruban, au « trois de mars ».

{% if sl.lettre_montree %}
Et à celle de Daubigny, que Vernier a tenue entre ses mains, aux Canaries, plus longtemps qu'il ne fallait.
{% endif %}
