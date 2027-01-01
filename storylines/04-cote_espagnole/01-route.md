---
trigger:
  condition: g.chapitre == "cote_espagnole" AND sl.etape == null
on_display:
  - sl.etape = 2
actions:
  "Nous longerons la côte.":
    operations:
      - sl.route = "cote"
      - r.vivres -= 15
      - r.eau -= 15
    text: |
      Kerbrat roule la carte, et ne dit rien.

      Dès le lendemain, la côte ne nous quitte plus, sur tribord : des îles noires sous la pluie, puis des forêts, et des montagnes si hautes que la neige n'en descend jamais. Le vent du sud nous pousse, et le courant avec lui. Jamais la _Sainte Bénédicte_ n'a filé ainsi.

      Chaque nuit, je fais éteindre les fanaux. Chaque matin, la vigie compte les caps, et cherche une voile.

      À la soupe, Vernier explique aux hommes ce que font les Espagnols des corsaires qu'ils prennent. Il a lu les procès, dit-il. Il n'épargne aucun détail.
  "Andrés, vous connaissez cette côte. Vous nous guiderez.":
    condition: s.detroit.espagnol_recueilli
    operations:
      - sl.route = "cote"
      - sl.guide_andres = true
    text: |
      Kerbrat traduit. Andrés me regarde longtemps, puis pose le doigt sur la carte, baie après baie, et dit un nom à chaque fois. Ici un fort. Ici un village d'Indiens, qui ne parlera pas. Ici, rien que des phoques.

      Dès le lendemain, la côte ne nous quitte plus, sur tribord : des îles noires sous la pluie, puis des forêts, et des montagnes si hautes que la neige n'en descend jamais. Le vent du sud nous pousse, et le courant avec lui. Jamais la _Sainte Bénédicte_ n'a filé ainsi.

      Andrés passe ses journées à l'avant, près de la vigie. Il reconnaît des caps que je ne vois pas encore.

      Vernier s'en amuse à voix haute.

      « Un Breton de l'Espagne à la barre, un Espagnol à la proue. Le capitaine aime les Espagnols mieux que nous. »
  "Nous passerons au large.":
    operations:
      - sl.route = "large"
      - r.vivres -= 30
      - r.eau -= 30
    text: |
      Nous mettons le cap au nord-ouest, jusqu'à ce que les montagnes ne soient plus qu'une ligne blanche, puis plus rien.

      Trente jours de mer vide. Pas une voile, pas un oiseau. Le ciel est bas et gris, la houle longue ; le courant qui nous portait près des côtes nous a lâchés. {% if g.cuisinier == "piquet" %}Piquet{% else %}Goupil{% endif %} racle le fond des barils, et la ration diminue chaque semaine.

      Les hommes regardent leurs gencives dans le reflet de l'eau, au fond de leur gamelle.

      « Le capitaine a peur des Espagnols, dit Vernier. Moi je ne crains que la faim. »
---

Dans ma chambre, j'ai déplié la carte de Daubigny sur la table, et Kerbrat la tient à plat de ses deux mains.

Le détroit, en bas. La croix, tout en haut, par les quinze degrés. Entre les deux, plus de sept cents lieues de côte, toute au roi d'Espagne.

« Par la côte, quinze jours, dit Kerbrat. Le vent porte au nord, le courant aussi. Et il y a de l'eau, dans les baies. »

« Mais ? »

« Mais les Espagnols aussi longent la côte. Depuis le Drake, ils ont une vigie sur chaque cap. »

Il n'a pas besoin de m'expliquer. Tout le monde, à Nantes, connaît l'histoire de l'Anglais qui a passé le détroit il y a douze ans, et pillé cette côte jusqu'à Lima.

« Et au large ? »

« Trente jours. Peut-être plus. Personne, à part nous. »

{% if s.detroit.espagnol_recueilli %}

Andrés se tient à la porte, le bonnet à la main. Il a entendu. Il regarde la carte par-dessus l'épaule de Kerbrat, et ses lèvres remuent : il lit les noms.

{% endif %}

On frappe. C'est Lhuillier.

« Capitaine, deux hommes ont les gencives qui saignent, ce matin. »

Il regarde la carte, lui aussi.

« Les marins l'appellent le mal de terre. Parce qu'on ne le guérit qu'à terre. »
