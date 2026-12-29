---
trigger:
  condition: sl.etape == 6
on_display:
  - sl.etape = 7
  - CHARACTER "Thibaut Vernier" "Clerc de notaire imposé par le prévôt."
actions:
  "Ôtez-lui ses fers. À bord, il est un matelot comme les autres.":
    operations:
      - g.influence_vernier += 1
    text: |
      Ballu lui ôte ses fers. Vernier se frotte les poignets, me remercie d'une phrase si bien tournée que je jurerais qu'il l'a préparée, et descend dans l'entrepont.

      Avant que j'aie regagné ma chambre, j'entends déjà sa voix, en bas, et des rires.
  "Gardez-lui ses fers jusqu'à la mer.":
    operations:
      - g.humanite -= 1
      - sl.vernier_aux_fers = true
    text: |
      Vernier ne proteste pas.  Il lève ses poignets enchaînés vers moi, comme en salutations :

      « Jusqu'à la mer. C'est noté, capitaine. »

      Les hommes le regardent descendre dans la cale, entre deux tonneaux de vin. Certains, je crois, le plaignent déjà.
---

Une barque n'apporte pas de tonneaux. Entre deux sergents, un homme aux fers monte l'échelle sans aide, et sans hâte.

Thibaut Vernier a quarante ans, un manteau de drap élimé mais brossé, et des mains de clerc. Arrivé sur le tillac, il remercie les sergents comme on remercie des laquais, puis lève les yeux vers la mâture.

« Alors c'est elle. On en parle beaucoup, dans les prisons de Nantes. Vous seriez surpris de ce qu'on y raconte, capitaine. »

{% if sl.repris_de_justice %}
Dans l'ombre du gaillard, quelques-uns des hommes du prévôt se sont approchés. L'un d'eux le salue à mi-voix ; Vernier lui répond par son prénom, puis il les nomme tous, l'un après l'autre, comme on fait l'appel.
{% endif %}

Le commis de Daubigny passe près de lui, sa liste à la main. Vernier y jette un œil par-dessus son épaule, s'attarde sur la signature, et sourit.

« “d'Aubigny”. Une bien jolie apostrophe. Dans mon ancien métier, nous les faisions plus discrètes. »

Le commis replie sa liste et s'éloigne. Derrière moi, un matelot étouffe un rire.
