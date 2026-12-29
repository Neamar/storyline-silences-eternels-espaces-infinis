---
trigger:
  # Toujours affiché, mais ne fait pas avancer sl.etape : galant, releve, puis grain suivent
  condition: sl.etape == 15
  weight: 4
on_display:
  - r.coque -= 5
actions:
  "Ballu, une bouteille du vin du comptoir.":
    enabled: r.cargaison >= 1
    operations:
      - r.cargaison -= 1
      - CHARACTER "Hamon" "Jeune matelot de Saint-Malo, amputé d'une jambe."
    text: |
      Ballu remonte avec la bouteille, et la tend à Lhuillier sans le regarder. Lhuillier boit au goulot, longtemps, la tête renversée. Hamon le regarde boire, la bouche ouverte. Il n'y en aura pas pour lui.

      Quand Lhuillier repose la bouteille, ses mains ne tremblent plus.

      Quatre hommes tiennent Hamon. Petit-Louis tient la lanterne, et détourne les yeux. Lhuillier serre le garrot, prend son couteau, puis sa scie. Il travaille vite, sans un mot de trop, comme un homme qui a fait cela cent fois, et qui le fait mieux ivre qu'à jeun.

      {% if sl.punition_hamon == "cale" %}
      Au matin, Hamon respire encore. Lhuillier, assis contre le plat-bord, s'essuie les mains, puis remet le flacon brun au fond de sa trousse, toujours plein.

      « Deux fois que je te tire des griffes de la mort, mon garçon. Je ne sais pas si tu survivras à la troisième. »
      {% else %}
      Au matin, Hamon respire encore. Lhuillier range ses fers, et remet le flacon brun au fond de sa trousse, toujours plein.
      {% endif %}
  "Vous opérerez à jeun, maître Lhuillier.":
    operations:
      - r.moral -= 10
      - r.equipage -= 1
      - CHARACTER "Hamon" "Jeune matelot de Saint-Malo, mort sous la scie."
    text: |
      Lhuillier me regarde. Puis il serre les poings, très fort, jusqu'à ce que ses jointures blanchissent, et s'agenouille.

      Quatre hommes tiennent Hamon. Petit-Louis tient la lanterne, et détourne les yeux. Le couteau tremble. La scie dévie, mord, reprend. Hamon hurle, puis ne hurle plus. Le sang ne s'arrête pas.

      Il meurt avant l'aube. Frère Côme prie à côté de lui ; Lhuillier, lui, est resté à genoux, les mains rouges posées sur les cuisses, et regarde ses doigts trembler.

      Au matin, nous le cousons dans son hamac, et la mer le prend. Lhuillier regarde le corps s'éloigner jusqu'à ce qu'il disparaisse.
---

Au premier souffle de la nuit, après des jours de calme, je fais brasser les vergues. Hamon est sur la grand-vergue avec trois autres, à larguer la voile.

La drisse, cuite par des semaines de soleil, casse avec un bruit de fouet.

La vergue tombe de toute sa hauteur. Elle fend le plat-bord à tribord, emporte un morceau du bordage, et retombe en travers du tillac. Les trois autres se sont rattrapés aux haubans. Hamon est dessous.

Quand on parvient à la soulever, sa jambe gauche n'a plus de forme. L'os perce la peau sous le genou.

« Le chirurgien ! »

Petit-Louis court le chercher en hurlant. Lhuillier monte de l'entrepont en chemise, les cheveux en désordre, et s'agenouille près de Hamon. Il regarde la jambe, et je vois son visage changer.

« Il faut couper. Tout de suite, ou la gangrène le prendra. »

Il ouvre sa trousse. Au fond, entre les fers, un flacon brun, plein jusqu'au bouchon. Il ne le regarde pas. Ses mains vont aux instruments, et s'arrêtent au-dessus. Elles tremblent. Pas un peu : comme des feuilles.

Lhuillier voit que je l'ai vu. Il cache ses mains sous ses aisselles et parle pour moi seul.

« Il me faudrait un doigt de quelque chose, capitaine. Pour les mains. Avec ça, je réponds de lui. »
