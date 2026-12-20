---
trigger:
    # Le tout premier événement de l'histoire
    condition: NOT sl.started
    weight: 101
on_display:
    - sl.started = true
actions:
    "[Monter à bord]":
---

*À écrire.* Les quais, au petit matin. La Sainte Bénédicte d'Angers vous attend.
