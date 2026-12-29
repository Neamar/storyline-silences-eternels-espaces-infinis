---
trigger:
  # Interruption, une seule fois ; poids le plus faible des avertissements, pour passer en dernier. La dernière étape avant la mutinerie.
  condition: g.influence_vernier > 15
  weight: 105
actions:
  "Je veillerai sur lui.":
    text: |
      Ballu hoche la tête, une fois.

      « Vous avez déjà veillé sur des gens, capitaine. »

      Il sort avant que je trouve quoi répondre.
  "Veillez-y vous-même, Ballu.":
    text: |
      « C'est ce que je fais. »

      Il remet son bonnet et sort. Cette nuit, pour la première fois, il accroche son hamac à côté de celui du mousse.
---

Ballu entre en baissant la tête sous les barrots, son bonnet à la main. Il le tourne entre ses doigts. Je ne l'ai jamais vu tenir son bonnet à la main.

« Ils sont venus me voir, capitaine. Hier soir, à l'avant. Trois, et Vernier derrière, qui disait rien. Ils m'ont demandé de quel côté je serais. »

Il regarde le bonnet.

« J'ai dit : du côté de Kerbrat. »

{% if s.atlantique.kerbrat_ecarte %}
« Vous l'avez écarté une fois, capitaine. Il a rien dit. Moi non plus. Mais on a pas oublié. »
{% else %}
« Kerbrat est avec vous. Tant qu'il y est, moi aussi. »
{% endif %}

Il se tait un moment.

« Le petit m'a parlé du papier qu'il a trouvé. Lui, il a pas de croix. Quand ça viendra, ils le laisseront pas dans un coin. »

Il relève les yeux, enfin.

« Gardez-le près de vous, capitaine. »
