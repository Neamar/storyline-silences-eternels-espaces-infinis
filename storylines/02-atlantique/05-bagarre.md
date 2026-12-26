---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, jugement suit
  condition: sl.etape == 5 AND g.cuisinier == "goupil"
  weight: 2
actions:
  "Aux fers. Il sera jugé demain, devant tout l'équipage.":
    text: |
      Ballu traîne Hamon jusqu'aux fers, au pied du grand mât. Tanguy crache un peu de sang par-dessus le bord, et retourne mastiquer son biscuit.
---

Midi. Goupil distribue le biscuit au pied du grand mât, une galette par homme, et coche chaque nom sur sa tablette. Le biscuit est dur comme une brique, et les charançons y ont creusé leurs galeries ; les hommes le cognent contre le plat-bord avant d'y mordre.

Des cris éclatent à l'avant. Le temps que j'arrive, deux hommes roulent sur le pont : Hamon, un jeune matelot de Saint-Malo, et Tanguy, un gabier de Paimpol. Hamon a le dessus. Une lame brille dans son poing.

Ballu est plus rapide que moi. Il lui tord le poignet, le couteau tombe, et il le relève par le col sans ménagement. Tanguy se redresse, la lèvre fendue.

« Il m'a pris mon biscuit ! crie Hamon. Je l'avais posé là, le temps de boire. »

« Il est tombé à l'eau, ton biscuit ! Je l'ai pas touché. »

Goupil consulte sa tablette.

« J'ai donné autant de galettes que de noms. Si l'un en a deux, l'autre n'en a pas. Je ne peux pas en dire plus. »

Les hommes se taisent. Ils regardent Hamon, puis Tanguy, puis la tablette de Goupil.

Vernier s'est approché, son biscuit à la main. Il le retourne, comme pour l'examiner.

« Personne ne tire un couteau pour un biscuit, capitaine. Pas sans avoir vraiment trop faim. »

Il mord dedans et grimace.

{% if sl.lard_jeudi %}

« Heureusement, jeudi approche. »

{% else %}

« Mais les comptes de maître Goupil nous ramèneront vivants, n'est-ce pas ? »

{% endif %}

Kerbrat ramasse le couteau et le glisse à sa ceinture.

« Couteau tiré à bord. Ça se juge, capitaine. »
