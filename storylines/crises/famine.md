---
trigger:
  # Interruption : coupe le chapitre en cours, mais pas une scène en plusieurs événements (poids 200+)
  condition: r.vivres <= 0 AND g.chapitre != null
  weight: 100
repeatable: true
actions:
  "[Faire ouvrir les caisses du comptoir]":
    enabled: r.cargaison >= 15
    operations:
      - r.cargaison -= 15
      - r.vivres += 30
    text: |
      Ballu fait sauter les couvercles au pied-de-biche. Le blé de semence coule dans les seaux, doré, sec, plus beau que tout ce qu'on a mangé depuis Nantes.

      Le soir, la marmite est pleine. En mangeant, je repense à la lettre de mon beau-père : « Ce qui manquera sera retenu sur votre part. »
  "[Le cuir et les rats]":
    operations:
      - r.vivres += 5
      - r.moral -= 10
      - r.equipage -= 1
    text: |
      On découpe le cuir qui garnit les vergues contre le frottement des cordages. Il trempe quatre jours dans un baquet d'eau de mer, puis grille sur les braises. Les hommes le mâchent pendant des heures.

      Dans la cale, la chasse commence. Les rats se vendent et s'échangent contre une ration de vin. Petit-Louis est le plus vif, mais les rats finissent par se faire rares.

      Un matin, un homme ne descend pas de son hamac. On le coud dans sa toile avec un boulet aux pieds. Frère Côme dit la prière, et la mer le prend sans un bruit.
---

{% if g.cuisinier == "goupil" %}
Goupil frappe à ma porte, sa tablette sous le bras. Il la pose sur ma table, ouverte à la dernière page : une colonne de chiffres qui descend, et en bas, un trait.

« Plus rien à compter, capitaine. »
{% else %}
Piquet frappe à ma porte, lui qui d'ordinaire entre sans frapper. Il tient son tablier plié sur le bras.

« Je sais faire une soupe avec n'importe quoi, capitaine. Rien n'est pas n'importe quoi. »
{% endif %}

Ballu attend à la porte, les bras croisés. Il a maigri ; sa chemise flotte sur ses épaules.

« Y a deux façons, capitaine. Les caisses du comptoir : du blé de semence, ça se mange. Mais ce qui passe à la marmite ici, là-bas, ça ne poussera pas. »

Il se tait un moment.

« Ou bien le cuir des vergues, et les rats. J'ai connu ça, mousse. Ça tient debout les forts. Les faibles, non. »
