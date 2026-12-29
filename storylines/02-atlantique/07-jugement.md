---
trigger:
  condition: sl.etape == 7
  # Suite immédiate : poids ≥ 200, passe devant les interruptions
  weight: 201
on_display:
  - sl.etape = 8
  - r.vivres -= 10
  - r.eau -= 10
actions:
  "Douze coups de garcette, Ballu.":
    operations:
      - sl.punition_hamon = "fouet"
      - r.moral -= 5
      - g.humanite -= 1
      - g.influence_vernier -= 1
    text: |
      Ballu attache Hamon au grand mât, torse nu, et déroule la garcette, une corde tressée. Il frappe sans colère et sans pitié, comme il ferait n'importe quel travail. Hamon crie aux premiers coups, puis ne crie plus. Les hommes comptent à mi-voix.

      Au douzième, Ballu le détache et le porte lui-même jusqu'à l'entrepont. Les femmes sont rentrées dans leurs cabines avant la fin.
  "Qu'il passe sous la quille.":
    operations:
      - sl.punition_hamon = "cale"
      - r.moral -= 10
      - g.humanite -= 2
      - g.influence_vernier += 1
    text: |
      On passe une corde sous la coque, d'un bord à l'autre. On y attache Hamon par les poignets et les chevilles, on le hisse au bout de la vergue, et on le lâche. Ses gémissements s'arrêtent net lorsqu'il disparaît sous l'eau.

      Les hommes halent. Le temps d'un _Pater_, puis d'un autre. Sur le pont, pas un mot, rien que le souffle des matelots qui tirent la corde. Hamon reparaît de l'autre bord, le dos ouvert par les coquillages de la coque. Il ne bouge plus.

      Lhuillier s'agenouille, lui écrase la poitrine de ses deux mains. Hamon vomit de l'eau de mer, et sa respiration revient, faible et saccadée.

      Le silence demeure toute la journée. Le soir, à l'avant, j'entends la voix de Vernier, et je n'entends que la sienne.
  "Il a passé la nuit aux fers. Cela suffira.":
    operations:
      - sl.punition_hamon = "clemence"
      - r.moral += 5
      - g.humanite += 1
      - g.influence_vernier += 2
    text: |
      Ballu ouvre les fers. Hamon se frotte les poignets, regarde autour de lui sans comprendre, puis va droit à Vernier et lui serre la main. Des hommes lui tapent sur l'épaule.

      Kerbrat ne dit rien. Il retourne à la barre, et ne m'adresse plus la parole de la journée.

      Au gaillard d'avant, on parle de la clémence du capitaine mais aussi du talent de celui qu'ils surnomment l'Avocat.
  "La coutume, Kerbrat. La main au mât.":
    condition: g.cuisinier == "goupil"
    operations:
      - sl.punition_hamon = "main"
      - r.moral -= 15
      - g.humanite -= 3
      - g.influence_vernier += 1
    text: |
      Kerbrat me regarde longtemps. Puis il se tourne vers Ballu, qui ne bouge pas.

      « Pas moi, capitaine. »

      Alors Kerbrat le fait lui-même. Il plaque la main de Hamon contre le grand mât et la cloue avec le couteau qu'il porte à sa ceinture depuis la veille. Le cri couvre le vent. Frère Côme murmure le _Miserere_, pour lui, trop vite. Solange Ozanne a détourné les yeux ; Jeanne Rivière, sidérée, n'y parvient pas.

      Hamon reste ainsi, sanglotant, jusqu'au coucher du soleil, à genoux, le bras levé. À la nuit tombée, à l'écart de tous, Lhuillier retire la lame et rince la plaie.

      Je sais que dorénavant, plus personne ne tirera le couteau à bord. Mais à quel prix…
---

Au matin, tout l'équipage est rassemblé sur le pont. Les passagères se tiennent sur la dunette, frère Côme à leurs côtés. Hamon est à genoux au pied du grand mât, les fers aux poignets.

Kerbrat énonce la faute, sans hausser la voix.

{% if g.cuisinier == "piquet" %}
« Abandon de quart. Vol du vin de l'équipage. »
{% else %}
« Couteau tiré contre un homme d'équipage. »
{% endif %}

Avant que je puisse parler, Vernier fait un pas hors du rang.

{% if s.embarquement.repris_de_justice %}
Derrière lui, les hommes du prévôt se sont rangés en bloc. Quinze hommes sortis des geôles de Nantes, qui n'ont rien à perdre : je me surprends à compter ceux qui portent un couteau à la ceinture.
{% endif %}

« Le capitaine permet-il qu'un homme parle pour lui ? À terre, même un faussaire a droit à un avocat. J'en sais quelque chose. »

Quelques rires. Je n'ai pas le temps de répondre ; il a déjà commencé.

{% if g.cuisinier == "piquet" AND sl.vin_sous_cle %}
« Abandon de quart, soit. Mais le vol ? La porte de la soute était fermée à clé, et on l'a ouverte sans forcer la serrure. Hamon n'a pas de clé. Qui en a une, capitaine ? Vous le savez aussi bien que moi. »

Il me regarde droit dans les yeux. Les hommes, eux, se tournent vers Kerbrat qui soutient leurs regards, la mâchoire serrée.
{% elif g.cuisinier == "piquet" %}
« Abandon de quart, soit. Mais le vol ? Hamon vous l'a dit : le tonneau coulait quand il est descendu. Un ivrogne ment mal, capitaine. Cherchez plutôt qui, à bord, sait ouvrir un tonneau sans bruit. »

Il me regarde droit dans les yeux. Les hommes, eux, se tournent vers Piquet, qui ouvre la bouche, et la referme.
{% else %}
« Couteau tiré, soit. Mais qui l'a fait tirer ? Ce garçon a faim. Nous avons tous faim. Les comptes de maître Goupil sont justes, je n'en doute pas ; mais nos ventres ne peuvent pas tous avoir tort. »

Goupil serre sa tablette contre lui. Les hommes ne rient pas, cette fois. Ils hochent la tête.
{% endif %}

« On ne punit pas un homme pour le crime d'un autre, capitaine. Ou alors, il faut punir tout le navire. »

Kerbrat se tourne vers moi.

« À terre, il y a des juges. Ici, il y a le capitaine. »

{% if g.cuisinier == "goupil" %}
Puis, plus bas, pour moi seul :

« Couteau tiré, c'est la main clouée au mât, avec la même lame. C'est la vieille coutume d'Oléron. Je ne dis pas qu'il faut. Je dis qu'elle existe. »
{% endif %}

Hamon ne lève pas les yeux.
