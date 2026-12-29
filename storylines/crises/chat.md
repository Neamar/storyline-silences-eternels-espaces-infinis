---
trigger:
  # Juste avant la première famine, une seule fois
  condition: r.vivres <= 0 AND g.chapitre != null
  weight: 101
on_display:
  - sl.chat_mange = true
  - CHARACTER "Maître Moustache" "Le chat du bord. Personne ne l'a revu."
actions:
  "Il reviendra, Petit-Louis.":
    text: |
      Il hoche la tête sans me croire. Ce soir encore, il laisse un bout de son biscuit dans l'écuelle.
  "[Ne rien dire]":
    text: |
      Petit-Louis souffle sa lanterne. Le lendemain, l'écuelle a disparu, elle aussi.
---

Depuis trois soirs, au changement de quart, Petit-Louis descend dans la cale avec une lanterne. On l'entend appeler à voix basse entre les tonneaux vides.

« Moustache… Moustache… »

Rien ne répond. Les rats, eux, s'enhardissent : ils courent sur les tonneaux sans se presser.

Le matin, l'écuelle du chat est toujours à sa place, au pied du potager, avec le bout de biscuit que le mousse y a laissé la veille. Personne n'y a touché.

Avant-hier, à la nuit, ça sentait la viande grillée à l'avant. Le potager était éteint depuis deux jours.

Ce soir, Petit-Louis remonte de la cale, la lanterne à la main, et passe devant Ballu, assis sur un rouleau de cordage. Ballu regarde la mer.
