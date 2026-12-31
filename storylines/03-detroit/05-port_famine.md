---
trigger:
  condition: sl.etape == 5
on_display:
  - sl.etape = 6
actions:
  "[Le faire monter à bord]":
    operations:
      - sl.espagnol_recueilli = true
      - r.equipage += 1
      - r.vivres -= 3
      - g.humanite += 1
      - CHARACTER "Andrés" "Survivant espagnol de Port-Famine."
    text: |
      Ballu le porte jusqu'au canot comme un enfant. Il ne pèse rien.

      À bord, Lhuillier lui fait boire du bouillon chaud, une cuillère à la fois. L'homme pleure sans bruit. Kerbrat reste près de lui jusqu'à ce qu'il s'endorme, et me rapporte ce qu'il a dit : il s'appelle Andrés, il était soldat, ils étaient quatre cents.

      À l'avant, Vernier fait ses comptes à voix haute.

      « Une bouche de plus. Et un Espagnol à bord, sur la route du Pérou. Le capitaine a le cœur grand. »
  "[Lui laisser des vivres, et repartir]":
    operations:
      - r.vivres -= 3
      - g.humanite -= 1
    text: |
      Nous lui laissons un sac de biscuit, un quartier de lard, une couverture, sur la plage, au-dessus de la marée.

      Il sanglote sans larmes. Il suit le canot qui s'éloigne, jusqu'aux genoux, jusqu'à la taille. Puis il s'arrête.

      Je ne me retourne pas. J'ai déjà passé trop de temps à imaginer ce que l'on voit quand un canot s'éloigne.
  "Nous ne pouvons pas nourrir un homme de plus.":
    operations:
      - r.moral -= 5
      - g.humanite -= 2
    text: |
      Kerbrat lui dit quelques mots en castillan. L'homme ne répond pas. Il s'affaisse sur les galets, jambes écartées, les épaules basses.

      Personne ne parle, dans le canot. Ballu rame en fixant le fond du bateau.
---

Sur la rive nord, au fond d'une anse, il y a une ville.

Des maisons de bois et de terre, une palissade, une église au clocher de planches. Quatre canons de bronze pointés vers le chenal, mais pas une fumée.

« Rey Don Felipe, dit Kerbrat. Les Espagnols l'ont bâtie pour fermer le détroit aux Anglais. Les Anglais l'appellent Port-Famine. »

Je descends à terre avec lui, Ballu et six hommes. Marguerite Lestang demande à venir. Je refuse. Elle insiste, calmement, et je finis par céder.

La palissade est debout, les portes ouvertes. Dans les rues, rien que le vent. Les maisons sont fermées de l'intérieur ; dans la première que Ballu enfonce, il y a un homme couché sur un lit de planches, tout habillé, sa cuillère à côté de lui. Il est mort depuis longtemps, conservé par le froid.

Les autres maisons sont pareilles.

Dans l'église, sur l'autel, une écritoire et un paquet de lettres, cachetées, adressées au roi d'Espagne et au vice-roi du Pérou. Les dernières sont d'une main différente. Aucun navire n'est venu les prendre.

Marguerite les regarde longtemps, sans y toucher. Elle a sorti son propre paquet de lettres, celui qu'elle garde noué d'un ruban, et le serre contre elle.

Kerbrat hésite, puis brise un cachet, le dernier. Il lit à mi-voix, en traduisant :

> La ville tient bon, par la grâce de Dieu. Que Votre Majesté nous envoie du blé.

Il repose la lettre.

Marguerite regarde les morts dans leurs maisons fermées, puis son paquet de lettres.

« Mon mari aussi m'écrit que tout va bien. »

Elle sort de l'église sans un mot.

Sur la plage, au moment de rembarquer, un homme sort des rochers. Sa barbe atteint sa poitrine, les peaux de bête sur son dos sont mitées. Il tend les mains vers nous, et parle castillan, très vite, sans reprendre son souffle.

Kerbrat écoute, et se tourne vers moi.

« Ils étaient une vingtaine à survivre, il y a trois ans. Un navire anglais est passé ; il en a pris un, et il est reparti avec le vent. Les autres sont partis à pied vers le nord. »

L'homme me regarde. Il a compris que c'est moi qui décide.
