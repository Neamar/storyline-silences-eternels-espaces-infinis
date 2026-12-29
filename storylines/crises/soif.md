---
trigger:
  # Interruption, plus urgente que la famine : coupe le chapitre en cours, mais pas une scène en plusieurs événements (poids 200+)
  condition: r.eau <= 0 AND g.chapitre != null
  weight: 110
repeatable: true
on_display:
  - CHARACTER "Mathurin Boisseau" "Le tonnelier, gardien de l'eau du bord."
actions:
  "[Mettre en perce le vin du comptoir]":
    enabled: r.cargaison >= 10
    operations:
      - r.cargaison -= 10
      - r.eau += 15
    text: |
      Boisseau met en perce les tonneaux marqués pour le comptoir. Le vin coule dans les tasses d'étain, et les hommes le boivent comme de l'eau, d'un trait, le ventre vide.{% if g.cuisinier == "piquet" %} Piquet lève la sienne vers moi : « Enfin un usage raisonnable de ce vin, capitaine ! »{% endif %}

      Le soir, on chante à l'avant, faux et fort. Puis les chants s'arrêtent, et une seule voix continue, posée, qui ne chante pas. Je n'ai pas besoin de descendre pour savoir à qui elle appartient.
  "[Distiller l'eau de mer]":
    operations:
      - r.eau += 10
      - r.coque -= 20
    text: |
      {% if g.artificier == "vargas" %}
      Vargas monte sur le potager le chaudron du cuisinier, coiffé d'un couvercle de cuivre d'où part un tuyau qui serpente dans un baquet d'eau de mer.

      « Giambattista della Porta, capitaine. La _Magia naturalis_. Un Napolitain, mais il lui arrive d'avoir raison. »
      {% else %}
      Mauduit coiffe le chaudron du cuisinier d'un couvercle percé, y emmanche le canon d'une vieille arquebuse, et l'enveloppe de toile mouillée. Au bout du canon, une goutte se forme, tombe dans la tasse, puis une autre.

      « Ça goutte. C'est de l'eau. »
      {% endif %}

      Le chaudron bout jour et nuit, et le bois de chauffe ne dure pas. On brûle les espars de rechange, puis une cloison de l'entrepont, planche après planche. Une journée de feu pour une tasse par homme.

      Je regarde mon navire partir en fumée par le potager.
  "[Faire boire l'eau de mer]":
    operations:
      - r.eau += 5
      - r.moral -= 10
    text: |
      Un vieux gabier repousse sa tasse.

      « L'eau de mer rend fou, capitaine. Tout le monde sait ça. »

      Les autres boivent. La première gorgée soulage ; la seconde brûle, et la soif revient, pire qu'avant.

      La nuit, un novice se met à crier dans la hune : il voit une côte, des arbres, une rivière qui descend jusqu'à la mer. Il veut y aller à la nage. Ballu doit l'attacher à son hamac. Au matin, il ne se souvient de rien.

      Personne d'autre n'a vu la côte. Plusieurs regardent quand même de ce côté-là.
---

Boisseau remonte de la cale, son maillet à la main. Toute la matinée, on l'a entendu frapper les tonneaux un à un. Ils sonnaient tous creux.

Il pose le maillet sur ma table, sans un mot.

Plus personne ne crache à bord. Les lèvres se fendent, les langues gonflent et collent au palais. À l'aube, des hommes lèchent la rosée sur les cordages ; d'autres sucent une balle de plomb pour faire venir la salive.

Kerbrat est entré derrière lui. Il compte sur ses doigts.

« Le vin du comptoir. »

Un doigt.

« L'artificier dit qu'il peut tirer de l'eau douce de la mer. Il lui faut du bois. Beaucoup. »

Deux doigts. Il hésite sur le troisième.

« L'eau de mer. Je l'ai vu faire, une fois. »

Il baisse la main.

« Une fois. »
