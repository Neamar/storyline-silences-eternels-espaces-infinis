---
trigger:
  # Interruption, une seule fois : moins urgente que la soif et la grève, plus que la famine
  condition: g.influence_vernier > 5
  weight: 107
actions:
  "Que feriez-vous, à ma place ?":
    text: |
      Kerbrat a déjà la main sur la porte.

      « Je ne suis pas à votre place, capitaine. »
  "Je sais ce que je fais, Kerbrat.":
    text: |
      Kerbrat a déjà la main sur la porte.

      « Ce n'est pas ma place d'en douter, capitaine. »
---

On frappe à ma porte, tard, après le changement de quart. Kerbrat entre et referme derrière lui. Il ne s'assoit pas.

« À l'avant, on ne dit plus “l'Avocat”, capitaine. On dit “maître Vernier”. »

Il laisse passer un moment.

« À la soupe, on lui garde une place. Ce matin, un novice lui a demandé la permission de monter en vigie. »

{% if s.atlantique.kerbrat_ecarte %}
« Depuis l'affaire de la carte, on me parle plus volontiers, à l'avant. Vous n'aimeriez pas l'entendre. »
{% endif %}

« Je vois comment vous menez l'affaire Vernier. Prenez garde. »
