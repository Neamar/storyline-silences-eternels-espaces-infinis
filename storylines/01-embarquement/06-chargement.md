---
trigger:
  condition: sl.etape == 5
on_display:
  - sl.etape = 6
  - CHARACTER "Maître Moustache" "Le chat du bord, gris et balafré. Il dort dans le hamac de Petit-Louis."
actions:
  "[DIFFICILE] Rendez les fèves et le biscuit. Le comptoir aura tout ce qu'il attend.":
    operations:
      - r.vivres -= 4
      - r.eau += 20
      - r.cargaison = 100
    text: |
      Le commis coche sa liste jusqu'à la dernière ligne, satisfait. Toute la nuit, les hommes descendent dans les barques les sacs qu'ils avaient montés à Nantes.

      Ballu ne dit rien. Il regarde partir le biscuit comme on regarde partir un cercueil.
  "[MOYEN] Faire la part des choses":
    operations:
      - r.vivres -= 2
      - r.eau += 40
      - r.cargaison = 80
    text: |
      Je renvoie un peu de tout : quelques tonneaux d'eau, des sacs de fèves, des caisses d'outils, une partie du vin. Le commis raye des lignes en soupirant, comme on raye des dettes impayées.

      Personne n'est content. C'est peut-être bon signe.
  "[FACILE] Rendez à monsieur d'Aubigny ce qui ne tient pas. Mes hommes mangeront d'abord.":
    operations:
      - r.eau += 60
      - r.cargaison = 60
    text: |
      Le commis pâlit, puis raye des lignes entières : des tonneaux de vin, des caisses d'outils, des sacs de semences. Il ne proteste pas. Il écrit seulement, longuement, dans la marge.
---

Les barques arrivent avec la nuit, sans fanal, à la rame. Le commis de Daubigny, celui du quai, monte à bord le premier, une liste à la main.

Derrière lui, les hommes hissent la cargaison pour le comptoir : des barils de poudre, des tonneaux de vin, des caisses d'outils, des sacs de semences. Ce que Daubigny ne veut pas charger sous les yeux de tout Nantes.

La cale est pourtant déjà à moitié pleine : le biscuit, le lard salé, les fèves et les tonneaux d'eau chargés au quai. Kerbrat y descend avec une lanterne voilée, et remonte sans se presser.

Un chat gris remonte sur ses talons, un rat dans la gueule, et vient le déposer aux pieds du commis, qui recule d'un pas.

« C'est Maître Moustache, dit Petit-Louis, ravi. Lui aussi, il fait ses comptes. »

« Tout ne tiendra pas, capitaine. »

« Monsieur d'Aubigny a été formel, répond le commis. Tout ce qui est sur cette liste part. »

« Alors il faudra débarquer ce qui y est déjà. »

Le commis se tourne vers moi.

« Les vivres sont votre affaire, capitaine. La cargaison est celle de monsieur d'Aubigny. Tout ce que vous renverrez, il le verra revenir. »

{% if g.cuisinier == "piquet" %}
Piquet suit des yeux les tonneaux de vin qui passent devant lui.

« Du vin pour le comptoir… Quel dommage de le laisser partir si loin. Si vous renvoyez quelque chose, capitaine, renvoyez les fèves. Personne ne les regrettera. »
{% else %}
Goupil a déjà fait ses comptes, à la craie, sur le couvercle d'un tonneau.

« Il y a là de quoi aller aux Antilles et en revenir deux fois. Si c'est bien aux Antilles que nous allons, capitaine, renvoyez donc les fèves. »

Il me regarde, attendant une réponse.
{% endif %}

Ballu croise les bras.

« Les hommes ne mangent pas de la poudre. »
