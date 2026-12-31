---
trigger:
  condition: sl.etape == 13
on_display:
  - sl.etape = 14
  - r.vivres -= 2
  - r.eau -= 2
actions:
  "Cap au nord. C'est là-bas que se terminera notre voyage.":
    operations:
      - g.chapitre = "cote_espagnole"
---

Cap Pilier.

Deux jours après la rafale, les falaises s'écartent. Au sud, un dernier rocher noir se dresse hors de l'eau, droit comme un pilier. Au nord, quelques îlots. Puis plus rien.

{% if sl.le_guen_sauve %}

« La mer ! » crie Le Guen depuis la hune. « La mer libre ! »

{% else %}

« La mer ! » crie un novice depuis la hune. « La mer libre ! » C'était la place de Le Guen.

{% endif %}

Magellan l'avait appelée Pacifique, cette mer, parce qu'elle était calme le jour où il y était entré. Elle l'est aujourd'hui. Une houle longue et lente soulève le navire comme une main, et le vent sent le large.

{% if sl.ancre_perdue %}

À l'avant, la place de l'ancre de miséricorde est vide. Le bout de câble tranché pend encore à la bitte, effiloché. Personne n'a eu le cœur de le ranger.

{% endif %}

{% if sl.lhuillier_aux_fers %}

Je fais remonter les hommes de la cale. Ils clignent des yeux dans la lumière, les chevilles à vif.{% if g.cuisinier == "piquet" %} Piquet tombe à genoux et embrasse le pont.{% endif %} Vargas salue la mer comme une dame.

« Le détroit est fini, capitaine ? Alors notre peine aussi. »

Lhuillier ne dit rien. Il va droit à la cabine des passagères.

{% elif sl.vargas_aux_fers %}

Je fais remonter Vargas de la cale. Il cligne des yeux dans la lumière, les chevilles à vif, et salue la mer comme une dame.

« Le détroit est fini, capitaine ? Alors ma peine aussi. »

{% endif %}

{% if sl.espagnol_recueilli %}

Andrés s'est accoudé au plat-bord, et regarde vers le nord, là où la côte s'efface dans la brume. Quelque part par là, à des semaines de mer, il y a les ports de son roi. Il se signe, et ne dit rien.

{% endif %}

Derrière nous, le détroit se referme dans le brouillard, comme s'il n'avait jamais existé.
