---
trigger:
  # Suite directe des manchots : ne doit pas être coupée par une interruption
  condition: sl.etape == 4
  weight: 201
on_display:
  - sl.etape = 5
  - CHARACTER "Tanguy" "Gabier de Paimpol, la langue trop vive."
actions:
  "Je veillerai sur lui, Ballu. Je vous le promets.":
    operations:
      - sl.promesse_ballu = true
    text: |
      Sa main se referme sur la mienne, et la serre à me briser les doigts. Puis il ferme les yeux.

      Il ne meurt pas. Lhuillier lui fait boire de l'eau chaude jusqu'à ce qu'il rende tout ce qu'il a mangé depuis trois jours, puis s'en va se coucher sans un mot.

      Au matin, Ballu est sur le pont avant tout le monde, gris, mais debout, et rudoie les hommes comme d'habitude.

      Derrière lui, Tanguy, un gabier de Paimpol, souffle à son voisin : « Pas commode, le Goinfre. » L'autre pouffe. Ballu a entendu : lui qui frappe d'abord, d'habitude, ne se retourne pas.

      Quand je passe près de lui, il ne lève pas les yeux.

      « J'ai dit des bêtises, cette nuit, capitaine ? »

      « Aucune. »

      Il hoche la tête. Puis il cherche Petit-Louis des yeux, et ne se remet au travail qu'après l'avoir trouvé.
  "Vous veillerez sur lui vous-même. On ne meurt pas d'un pingouin.":
    text: |
      Il me regarde, longtemps, comme s'il ne comprenait pas. Puis il rit, et le rire se change en gémissement.

      « Vous êtes dur, capitaine. »

      Il ne meurt pas. Lhuillier lui fait boire de l'eau chaude jusqu'à ce qu'il rende tout ce qu'il a mangé depuis trois jours, puis s'en va se coucher sans un mot.

      Au matin, Ballu est sur le pont avant tout le monde, gris, mais debout, et rudoie les hommes comme d'habitude.

      Derrière lui, Tanguy, un gabier de Paimpol, souffle à son voisin : « Pas commode, le Goinfre. » L'autre pouffe. Ballu a entendu : lui qui frappe d'abord, d'habitude, ne se retourne pas.
---

La nuit suivante, Petit-Louis frappe à ma porte, en chemise, les pieds nus.

« Capitaine, c'est maître Ballu. Il va mourir. »

Dans l'entrepont, autour d'un hamac, des hommes se tiennent debout dans le noir, une lanterne à la main. Ballu est recroquevillé dedans, les genoux sous le menton, et il gémit. Le colosse qui porte un tonneau sur chaque épaule et fait taire les hommes d'un regard appuyé se tient le ventre comme un enfant.

Lhuillier est déjà là{% if g.cuisinier == "piquet" %}, et il sent le vin de Piquet{% endif %}. Il palpe le ventre, renifle l'haleine, et se redresse.

« Trois mois de biscuit, et il avale un oiseau entier par heure. Son ventre a oublié. »

Ballu m'a vu. Il agrippe ma manche.

« Capitaine. Faites-les sortir. »

Les hommes s'écartent. Petit-Louis reste, la lanterne à la main.

« Toi aussi, petit. Va chercher de l'eau. »

L'enfant s'en va. Ballu attend que ses pas se soient perdus dans l'échelle.

« Le petit. Vous veillerez sur lui. Promettez-le. »

Il a les yeux mouillés, et pas seulement de douleur.

« J'avais un frère. Plus petit que moi. On était mousses tous les deux, sur un terre-neuvier de Honfleur. Une année, les vivres ont manqué, au retour. »

Il se tait. Une crampe le plie en deux. Quand elle passe, il reprend plus bas.

« Lui, il tenait moins. Il était maigre comme un chat. »

Il regarde ses mains, ses grosses mains de bosco, ouvertes sur la couverture.

« C'est la faim qui l'a pris. Je vous jure. »

Dans l'échelle, on entend revenir Petit-Louis, qui renverse la moitié du seau.
