---
trigger:
  condition: sl.etape == 10
  # Suite immédiate : poids ≥ 200, passe devant les interruptions
  weight: 201
on_display:
  - sl.etape = 11
actions:
  "J'ai déjà commandé ce navire. J'ai pris le canot, et je ne suis pas revenu chercher les autres.":
    operations:
      - g.secret_diner = "naufrage"
    text: |
      Je ne sais pas pourquoi je le dis. Les mots sont sortis, et je ne pense pas que le vin soit seul à blâmer.

      « Pas revenu ? » répète Solange.

      Je ne réponds pas. Dans son fauteuil, Lhuillier a ouvert les yeux. Il les referme.

      Solange se lève, et resserre son châle.

      « Vous devriez dormir, capitaine. »

      Par le sabord, j'entends son pas sur le tillac. Il me semble qu'il dépasse sa cabine. Mais j'ai trop bu pour en être sûr.
  "Votre comptoir n'existe pour aucun roi, madame. Encore moins pour celui de France. Si l'on nous prend, personne ne viendra nous réclamer.":
    operations:
      - g.secret_diner = "comptoir"
    text: |
      Solange ne pâlit pas. Elle fait tourner son verre entre ses doigts.

      « Mon mari m'a écrit qu'il faisait du commerce. Le mot peut signifier beaucoup de choses. »

      Elle boit, lentement, jusqu'à la dernière goutte. Puis elle se lève, et resserre son châle.

      « Bonne nuit, capitaine. Je ne dirai rien aux autres. Elles dorment si bien. »

      Par le sabord, j'entends son pas sur le tillac. Il me semble qu'il dépasse sa cabine. Mais j'ai trop bu pour en être sûr.
  "Pour ma femme. Son père me tient, et si je reviens les mains vides, c'est elle qui paiera.":
    operations:
      - g.secret_diner = "daubigny"
    text: |
      Je revois le paraphe de Daubigny, qui mange le tiers de la page, sous ses quatre mots : « Ma fille se porte bien ». Je ne sais pas si c'était une nouvelle, ou une menace.

      Solange ne répond pas tout de suite.

      « Elle a de la chance, capitaine. Mon premier mari ne comptait pas les jours. »

      Elle se lève, et resserre son châle.

      « Bonne nuit. Elle vous attendra, j'en suis sûre. »

      Par le sabord, j'entends son pas sur le tillac. Il me semble qu'il dépasse sa cabine. Mais j'ai trop bu pour en être sûr.
---

Les chandelles ont baissé. Kerbrat est sorti le premier, pour son quart ; puis frère Côme, pour ses complies. Marguerite Lestang a emmené Jeanne, qui protestait qu'elle n'avait pas sommeil. Lhuillier somnole dans son fauteuil, le menton sur la poitrine.

Il ne reste que Solange Ozanne. Elle prend la cruche de vin, et remplit mon verre sans me demander mon avis.

« Vous buvez beaucoup, capitaine, pour un homme qui ne dit rien. »

Je bois. Elle attend, comme si elle rassemblait son courage avant de parler.

« Sur les quais de Nantes, on dit que vous aviez juré de ne jamais remonter sur ce navire. On dit aussi que personne d'autre ne voulait le commander. Alors pourquoi vous ? Pourquoi ce voyage ? »

Le vin est lourd, la chambre est chaude, et sa voix me donne envie de répondre. Je repose mon verre. Pour ce soir, je ne mentirai pas.
