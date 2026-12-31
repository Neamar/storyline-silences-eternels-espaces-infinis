---
trigger:
  # Suite directe de rafale_canot (poids 202, affiché avant)
  condition: sl.capitaine_au_canot
  weight: 201
actions:
  "[Lever l'aviron]":
    operations:
      - r.equipage -= 1
      - r.moral -= 5
      - g.humanite -= 3
      - CHARACTER "Le Guen" "Vieux gabier de Douarnenez, né coiffé. Noyé dans le détroit."
    text: |
      Je lève l'aviron de queue.

      Le Guen me regarde. Il comprend avant que je frappe.

      Le coup sonne sur son crâne comme sur une planche. Sa main glisse du plat-bord. Le canot se redresse, et il n'y a plus de main.

      Personne ne dit rien. Tanguy et les deux autres rament vers le navire, les yeux sur leurs avirons. À bord, on remonte l'ancre de miséricorde, couverte de vase noire.

      Je remonte l'échelle le dernier. À l'avant, près des poulaines, Lhuillier n'a pas bougé. Il a tout vu. Il regarde l'aviron que je tiens encore à la main, et je le lâche sur le pont.

      Je m'effondre contre le plat-bord, et je pleure.
  "[Le hisser à bord]":
    operations:
      - sl.ancre_perdue = true
      - sl.le_guen_sauve = true
      - r.equipage -= 1
      - r.coque -= 15
      - r.moral += 10
      - g.humanite += 2
      - CHARACTER "Tanguy" "Gabier de Paimpol. Noyé dans le détroit en sauvant Le Guen."
    text: |
      Je lâche l'aviron, et j'attrape Le Guen sous les bras. Tanguy se penche pour m'aider. Le canot s'incline, s'incline encore, et se retourne.

      L'eau me prend tout entier. Le froid me serre la poitrine comme un poing ; je ne sais plus où est le haut. Ma main trouve le bois de la quille, l'autre tient toujours le col de Le Guen. Je ne la lâche pas.

      À côté de moi, Tanguy crie, une fois. Une vague déferle, et le fait taire.

      L'aussière se tend. Là-haut, Ballu hale à pleins bras, et le canot retourné glisse vers le navire, lentement, avec nous accrochés dessous comme des moules à un rocher. Le câble de l'ancre vibre comme une corde de luth.

      « Il ne tiendra plus ! »

      Kerbrat lève la hache, et tranche d'un seul coup le câble, qui file à la mer. L'ancre de miséricorde restera au fond. Le navire part en arrière, racle les rochers dans un long cri de bois, puis se dégage.

      On nous hisse à bord, Le Guen et moi, comme deux sacs. Lhuillier m'enroule dans une voile, me frotte les bras, les mains. Il regarde mes mains, longtemps, sans rien dire.

      {% if s.atlantique.coiffe_jetee %}

      Les hommes se pressent autour de Le Guen, qui crache l'eau de mer. « C'est le capitaine qui l'a gardé », dit quelqu'un. « Pas la coiffe. »

      {% else %}

      Les hommes se pressent autour de Le Guen, qui crache l'eau de mer, et touchent le sachet de sa coiffe. « Il ne pouvait pas se noyer », disent-ils.

      {% endif %}

      Tanguy ne remonte pas.

      Le soir, frère Côme reste à l'avant jusqu'à la nuit tombée, devant le bout de câble tranché, effiloché comme une plaie. Je l'entends murmurer, en latin d'abord, puis pour les hommes qui l'entourent :

      « _Quam sicut anchoram habemus animae tutam ac firmam._ Cette espérance, nous l'avons comme une ancre de l'âme, sûre et ferme. »

      Il se signe. Personne n'ose lui dire que la nôtre n'a été ni sûre, ni ferme.
---

{% if sl.mauvais_bord %}

Quand nous atteignons enfin Le Guen, il a lâché l'espar. Il nage encore, à peine, la bouche au ras de l'eau, les lèvres bleues.

{% else %}

Le Guen est encore accroché à son espar quand nous l'atteignons. Il le lâche en nous voyant, et nage vers nous.

{% endif %}

Sa main s'accroche au plat-bord. Le canot penche, embarque un paquet de mer. Tanguy hurle.

« On va chavirer, capitaine ! S'il monte, on chavire ! »

Le Guen me regarde. Sa main glisse, se rattrape. Le canot penche encore.

Derrière nous, sur le navire, le câble de l'ancre gémit à chaque lame.

C'est la même main. Ce n'est pas la même main. C'est la même mer. Ce n'est pas la même mer. Je sais comment cela se termine dans mon cauchemar.
