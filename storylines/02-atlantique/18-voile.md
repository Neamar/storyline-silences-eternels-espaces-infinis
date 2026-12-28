---
trigger:
  condition: sl.etape == 18
on_display:
  - sl.etape = 19
  - r.vivres -= 15
  - r.eau -= 15
actions:
  "Approchez. À portée de voix.":
    operations:
      - sl.negrier_aborde = true
    text: |
      Ballu fait distribuer les piques et les arquebuses. {% if g.artificier == "vargas" %}Vargas{% else %}Mauduit{% endif %} fait charger les couleuvrines de tribord, sans un mot de trop.

      Nous approchons sous le vent, dans l'odeur. Des hommes nouent un linge sur leur visage. Les requins s'écartent à peine pour nous laisser passer.
  "Passez au large.":
    operations:
      - g.humanite -= 2
      - g.influence_vernier += 1
    text: |
      Kerbrat fait virer sans un mot. Le navire reste à l'horizon jusqu'au soir, de plus en plus petit, avec ses requins.

      L'odeur nous suit longtemps après qu'il a disparu. Personne ne parle à l'avant. Frère Côme prie à la proue, seul.

      Vernier, lui, n'a pas besoin de parler fort.

      « Des hommes qu'on laisse derrière soi. Le capitaine a l'habitude. »

      Cette nuit, je ne cherche pas le sommeil. Je sais déjà de quoi je rêverai.
---

Atlantique Sud.

Le Guen la signale depuis la grand-hune, au petit matin : une voile, au sud-est. Elle ne grandit pas, ne s'éloigne pas. Nous changeons de cap pour la rejoindre. À midi, elle n'a pas bougé.

Nous nous en approchons dans l'après-midi. Un navire de notre taille, peut-être un peu plus petit, qui gîte sur tribord. Son grand mât est brisé à mi-hauteur, et ses voiles en lambeaux traînent dans l'eau. Il tourne lentement sur lui-même, au gré du vent.

Personne à la barre. Personne sur le pont.

Je connais ce spectacle. Je l'ai vu en rêve. Autour de moi, les hommes se taisent, et je sais qu'ils pensent tous à la même chose : la _Sainte Bénédicte_, retrouvée au large, toutes voiles dehors, sans un homme à bord.

Puis le vent saute, et l'odeur nous arrive.

Une odeur épaisse, de sueur, d'excréments et de chair morte, qui prend à la gorge et ne lâche plus. Un novice vomit par-dessus le bord.

« Un négrier », dit Ballu, et il crache.

Kerbrat regarde la poupe, où pend encore un pavillon déchiré.

« Portugais. »

Le Portugal a un roi, et ce roi est celui d'Espagne. Des requins tournent autour de sa coque ; ils le suivent depuis longtemps, sans doute, et ils ont été nourris.

Alors quelque chose bouge sur le pont. Une silhouette se dresse contre le plat-bord, nous regarde, et disparaît.

Vernier s'est approché de la dunette.

« Un navire sans maître, capitaine. Des tonneaux, des vivres, peut-être de l'or. La mer nous fait un cadeau. »

Le navire est à moitié couché sur l'eau. Ceux qui sont à bord, quels qu'ils soient, ne le relèveront pas. Si nous passons notre chemin, il dérivera jusqu'à ce que la faim, la soif ou la mer les prenne.
