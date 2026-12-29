---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, negrier ou froid suit
  condition: sl.etape == 22 AND NOT sl.negrier_aborde
  # Suite immédiate : poids ≥ 200, passe devant les interruptions
  weight: 203
actions:
  "Kerbrat, virez de bord. Nous allons essayer.":
    operations:
      - sl.negrier_aborde = true
    text: |
      Kerbrat donne ses ordres avant que j'aie fini ma phrase. Jeanne Rivière ferme les yeux et murmure un merci.

      Ballu fait distribuer les piques et les arquebuses. {% if g.artificier == "vargas" %}Vargas{% else %}Mauduit{% endif %} fait charger les couleuvrines de tribord.

      Nous retrouvons le négrier dans la dernière heure du jour, à la tache de ses requins sur la mer.
  "Nous gardons notre cap.":
    operations:
      - g.humanite -= 1
    text: |
      Jeanne Rivière me regarde comme si elle me voyait pour la première fois. Puis elle redescend sans un mot.

      Lhuillier reste un moment à la lisse.

      « Comme vous voudrez, capitaine. »

      Le négrier reste à l'horizon jusqu'au soir, de plus en plus petit, avec ses requins.

      Vernier, lui, n'a pas besoin de parler fort.

      « Des hommes qu'on laisse derrière soi. Le capitaine a l'habitude. »

      Cette nuit, je ne cherche pas le sommeil. Je sais déjà de quoi je rêverai.
---

Je suis à la poupe. Derrière nous, le négrier n'est plus qu'une tache qui tourne sur la mer.

Maître Lhuillier monte l'échelle de la dunette. Jeanne Rivière le suit, pâle, un mouchoir contre la bouche. À l'avant, des têtes se tournent pour les voir monter ensemble.

« Capitaine. Madame Rivière voudrait vous parler. »

Elle ne parle pas tout de suite. Elle regarde la tache sur la mer.

« Que vont-ils devenir ? »

Je ne réponds pas. Elle le sait déjà.

« Les hommes disent qu'il y en a d'autres, dans la cale. Des femmes, peut-être. Des enfants. »

« Il y en a toujours, dans un négrier », dit Lhuillier.

Il pose les mains sur la lisse.

« J'ai de l'eau-de-vie, de la charpie, des onguents. Je ne vous demande pas de les sauver tous, capitaine. Je vous demande d'essayer. »

Puis, plus bas, sans me regarder :

« Quelque part, des gens attendent ces hommes. Ils ne sauront jamais ce qu'ils sont devenus. C'est le pire, vous savez. Ne pas savoir. »

Jeanne serre son mouchoir.

« On m'attend, moi aussi, de l'autre côté de la mer. Un homme que je n'ai jamais vu. Si mon navire tournait sur l'eau comme celui-là, je voudrais croire que quelqu'un ferait demi-tour. »

À la barre, Kerbrat n'a rien perdu.

« Le vent est pour nous, capitaine. Si on vire, c'est maintenant. »
