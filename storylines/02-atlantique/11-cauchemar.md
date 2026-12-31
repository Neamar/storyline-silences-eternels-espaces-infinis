---
trigger:
  condition: sl.etape == 11
  # Suite immédiate : poids ≥ 200, passe devant les interruptions
  weight: 201
on_display:
  - sl.etape = 12
actions:
  "[Allumer la chandelle]":
    text: |
      Je n'ose plus fermer les yeux. Je monte sur le tillac, pieds nus.

      Le canot est là, retourné sur ses chantiers, sec, sous les étoiles. Je reste à côté jusqu'à l'aube. L'homme de quart fait semblant de ne pas me voir.
  "[Se rendormir]":
    text: |
      Le rêve revient. Le même, jusqu'à la rame.
---

La mer est noire et hurle, le navire gîte si fort que le pont est un mur.

On met le canot à l'eau. Quelqu'un crie qu'il n'y en a qu'un. Je le savais. Je l'ai toujours su.

Une femme au ventre rond s'agrippe à mon bras, je la descends dans le canot. Son mari suit, puis l'autre couple. Puis moi.

Les vagues passent par-dessus le plat-bord. Le canot est si chargé que l'eau n'est qu'à deux doigts du bord ; la femme écope avec ses mains bleuies. Le canot tire sur bâbord, comme toujours ; je crie aux deux maris de ramer plus fort de ce côté. Derrière nous, la _Sainte Bénédicte_ n'est plus qu'une ombre, et sur l'ombre, des lanternes, et des voix.

« Capitaine ! »

Des hommes ont sauté. Ils nagent vers nous. Une main sort de l'eau et s'accroche au plat-bord. Le canot penche, embarque un paquet de mer. La femme hurle.

Un éclair, et le tonnerre aussitôt. La lumière montre un visage sous la main, ruisselant, paniqué. Je le connais. Je ne sais pas d'où.

{% if g.secret_diner == "naufrage" %}
« Vous n'êtes pas revenu, capitaine. »

L'homme qui se noie n'a pas ouvert la bouche. C'est ma voix, ce soir, à table.
{% endif %}

Je ferme les yeux et lève la rame.

Puis le canot se redresse, et il n'y a plus de main.

L'aube point, et la _Sainte Bénédicte_ dérive devant moi, toutes voiles dehors, ses lanternes allumées. Il n'y a personne sur le pont. Personne à la barre. Personne nulle part.

Je me réveille dans ma couchette, trempé.

J'ai un goût de sel dans la bouche, comme ce jour-là.

Mes mains me font mal, comme si j'avais ramé toute la nuit. Comme ce jour-là.
