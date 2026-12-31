---
trigger:
  # Suite directe de rafale, si le capitaine envoie le canot sans y monter
  condition: sl.canot_envoye
  weight: 201
on_display:
  - sl.ancre_perdue = true
  - r.equipage -= 4
  - r.coque -= 15
  - r.moral -= 15
  - g.influence_vernier += 2
  - CHARACTER "Le Guen" "Vieux gabier de Douarnenez, né coiffé. Noyé dans le détroit."
  - CHARACTER "Tanguy" "Gabier de Paimpol. Noyé dans le détroit en voulant sauver Le Guen."
actions:
  "[Faire route]":
---

Trois hommes sautent dans le canot : Tanguy, le nez encore de travers depuis les poings de Ballu, et deux novices de Nantes dont je n'ai jamais retenu les noms. Je n'ai pas à les choisir. Ils se sont levés.

Le canot s'écarte du bord, et tourne aussitôt sur lui-même. Ils rament, et il tourne encore. Ils se crient dessus. Ils finissent par avancer, de travers, en crabe, le nez toujours qui revient vers les rochers.

Je sais pourquoi. Je ne le leur ai pas dit. Il n'y avait pas le temps, et je n'y ai pas pensé. Je le hurle, trop tard :

« Le canot tire sur bâbord ! Deux hommes à bâbord ! »

À l'avant, le câble de l'ancre se raidit, se relâche, se raidit encore. Notre galion chasse, un pied, puis un autre.

Ils atteignent enfin Le Guen. Il lâche son espar, s'agrippe au plat-bord, et tous se penchent pour le hisser, du même côté. À bâbord.

Le canot se retourne.

Pendant un moment, on voit encore des têtes, une main sur la quille. Puis la mer est noire, et il n'y a plus que la coque, qui tourne doucement au bout de l'aussière.

« Le câble ne tiendra plus ! »

Kerbrat lève la hache, et le tranche d'un seul coup. L'ancre de miséricorde reste au fond. Le navire part en arrière, racle les rochers dans un long cri de bois, et se dégage enfin, poussé par le reflux.

On hale le canot à bord par l'aussière. Il est vide.

Personne ne parle. Ballu reste à l'arrière jusqu'à la nuit, les mains sur le plat-bord, à regarder l'eau.

Vernier passe derrière moi, et commence à parler. Je le fais taire d'un geste. Pas aujourd'hui.
