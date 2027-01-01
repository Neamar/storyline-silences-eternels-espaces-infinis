---
trigger:
  # Interruption, une seule fois ; poids entre avertissement_kerbrat et avertissement_ballu, pour l'ordre si plusieurs passent ensemble
  condition: g.influence_vernier > 10
  weight: 106
on_display:
  - sl.liste_vue = true
actions:
  "Où as-tu trouvé ça ?":
    text: |
      « Par terre, capitaine. Dans l'entrepont. Il était tombé. »

      Il me regarde bien en face en le disant, sans ciller. C'est un bon petit.

      Je plie la feuille en quatre, et la glisse dans le coffre aux ordres.
  "[Brûler la liste à la chandelle]":
    text: |
      La feuille se tord, noircit. Les croix disparaissent les dernières.

      Petit-Louis regarde la cendre tomber sur la table.

      « Il va la chercher, capitaine. »

      Qu'il la cherche.
---

Petit-Louis entre sans frapper, comme il entre partout. Il pose sur ma table une feuille pliée en quatre, et recule d'un pas.

C'est le rôle d'équipage, recopié d'une écriture ronde et soignée, une écriture de notaire. Tous les noms y sont, de Kerbrat au dernier novice, chacun avec sa fonction. Le mien n'y est pas.

En face de la plupart des noms, une petite croix, à l'encre.

Je compte les croix. Puis les noms sans croix : Kerbrat, Ballu, maître Lhuillier, quelques vieux de Nantes{% if g.artificier == "mauduit" %}, Mauduit{% endif %}. Je recompte. Ça ne change rien.

Il y a une croix en face de frère Côme. Une erreur, sans doute.

Je cherche les noms des hommes que je croyais sûrs.{% if (s.detroit.etape == null OR s.detroit.etape < 13 OR s.detroit.le_guen_sauve) AND s.cote_espagnole.mourant != "Le Guen" %} Le Guen : une croix.{% endif %}{% if NOT s.detroit.canot_envoye AND NOT s.detroit.le_guen_sauve AND s.cote_espagnole.mourant != "Tanguy" %} Tanguy : une croix.{% endif %}{% if s.embarquement.repris_de_justice AND s.cote_espagnole.mourant != "Jacquot" %} Jacquot : une croix.{% endif %}{% if s.cote_espagnole.mourant != "Guillou" %} Guillou, qui chante au cabestan : une croix.{% endif %}

{% if s.cote_espagnole.mourant != null %}
En face du nom de {{ s.cote_espagnole.mourant }}, la croix est barrée d'un trait. Nous l'avons cousu dans son hamac il y a quelques jours. Vernier tient ses comptes à jour.
{% endif %}

Petit-Louis montre du doigt un nom, en bas de la feuille, le plus court.

« Je sais pas lire, capitaine. Mais celui-là, c'est moi. J'ai pas de croix. »
