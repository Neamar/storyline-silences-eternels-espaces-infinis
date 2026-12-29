---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, chantage suit
  condition: sl.etape == 20 AND sl.fete_ligne
  # Suite immédiate : poids ≥ 200, passe devant les interruptions
  weight: 202
actions:
  "[Monter dans le baquet]":
    operations:
      - g.influence_vernier -= 1
    text: |
      Je descends l'échelle sous les cris. Je m'assieds sur la planche. Ballu me barbouille le menton de suif, avec une douceur que je ne lui connaissais pas, et me rase de son coutelas de bois.

      La planche bascule. L'eau est tiède, et sent le goudron.

      Quand je ressors la tête, Le Guen me pose la main sur le front.

      « Te voilà marin, capitaine. »

      Le tillac entier rit, et je ris avec lui. Vernier applaudit, plus longtemps que les autres. Son sourire n'a pas bougé.
  "Le capitaine a déjà payé son passage.":
    operations:
      - r.moral -= 5
      - g.influence_vernier += 1
    text: |
      Les rires tombent d'un coup. Le Guen baisse son trident.

      Personne ne sait plus quoi faire de ses mains. On ressert à boire, pour se donner une contenance ; la chanson reprend, plus bas, puis s'éteint.

      Vernier lève son gobelet vers moi.

      « Vous l'avez déjà payé, c'est vrai. Avec l'équipage précédent. »

      Les hommes trinquent avec lui.
  "[Payer le gage : un tonneau du vin du comptoir]":
    enabled: r.cargaison >= 5
    operations:
      - r.cargaison -= 5
      - r.moral += 5
      - g.influence_vernier += 1
    text: |
      Ballu remonte le tonneau de la cale sur son épaule, et le tillac l'acclame comme un saint qu'on promène. On le met en perce sur place.

      Vernier remplit le premier gobelet, et le lève.

      « Au capitaine, mes amis, qui paie si bien avec le vin des autres. »

      On rit, on boit. À l'aube, les hommes dorment sur le pont, entre les gobelets renversés.
---

La nuit tombe sur la Ligne, et le tillac s'allume de toutes les lanternes du bord.

{% if g.cuisinier == "piquet" %}
Piquet a sorti un tonneau de vin dont personne ne connaissait l'existence. Il jure l'avoir trouvé derrière le lest, « par miracle, capitaine, la Ligne fait des miracles ».
{% else %}
Goupil a sorti la double ration de vin, en grinçant des dents, et l'a notée sur son ardoise.
{% endif %}

Le Guen préside, assis sur un tonneau. Une barbe d'étoupe lui pend jusqu'au ventre, une couronne de cordage lui tient lieu de diadème, et il tient une gaffe comme un trident : il est le père la Ligne. À côté de lui, Ballu, le barbier, aiguise un coutelas de bois. Devant eux, un baquet d'eau de mer, et une planche posée en travers.

Petit-Louis passe le premier. Ballu lui barbouille les joues de suif, le rase en trois gestes, et la planche bascule. Le petit ressort de l'eau en crachant, et en riant si fort qu'il en avale encore.

{% if g.artificier == "mauduit" %}
Puis Mauduit, qui se laisse raser sans un mot, et ressort du baquet aussi grave qu'il y est entré. On l'acclame comme un héros.
{% else %}
Vargas, lui, propose un gage : trois fusées, tirées à minuit. Le père la Ligne accepte, mais le fait plonger quand même.
{% endif %}

{% if s.embarquement.repris_de_justice %}
Les hommes du prévôt suivent, un par un, sous les huées. L'eau du baquet se trouble ; on ne la change pas. Le More passe sans un mot. Quand la planche bascule, il ferme les yeux, et ses lèvres remuent.
{% endif %}

Les dames sont descendues de la dunette. Marguerite Lestang paie son gage d'une pièce d'argent, sans sourire. Solange Ozanne paie le sien d'un baiser sur la barbe d'étoupe, et le tillac hurle. Jeanne Rivière, elle, refuse de payer : elle veut être baptisée. Elle s'assied sur la planche, les yeux brillants, et Ballu lui verse un gobelet d'eau sur la tête, avec précaution, comme s'il arrosait une fleur. Jeanne tremble légèrement.

C'est alors que frère Côme sort de sa cabine, sous la dunette.

« Une femme ! Vous baptisez une chrétienne dans un baquet ! »

Il fend la foule jusqu'au père la Ligne. On le hue, on lui tend un gobelet, quelqu'un lui fait une révérence ; il les repousse tous. Je cherche Vernier des yeux, sûr de le trouver au premier rang pour en rire : il n'est plus là. Ballu entraîne Côme à l'écart, vers la proue, une main sur l'épaule, pour qu'il se calme.

Vernier ne revient qu'un peu plus tard, en sortant de l'ombre de la dunette, et chante plus fort que les autres.

Puis vient son tour. Il ne s'assied pas sur la planche. Il s'agenouille devant le père la Ligne, les mains jointes, et plaide. Il a volé, dit-il, mais pour nourrir sa vieille mère ; il a menti, mais par charité ; il a fait le faux, mais avec une si belle écriture. À chaque crime, le tillac rugit davantage. Le père la Ligne l'absout d'un coup de gaffe sur la tête, et le pousse lui-même dans le baquet.

Vernier en ressort ruisselant, et lève les bras.

« Justice est faite, mes amis ! Mais le père la Ligne a oublié quelqu'un. Il y a à bord un homme qui a déjà commandé ce navire, avec un autre équipage. Cet équipage-là, la mer l'a gardé. Faute d'avoir payé son gage, peut-être. »

Il se tourne vers moi.

« Le capitaine, mes amis ! Que le capitaine paie son gage ! »

Le tillac reprend en chœur. Le Guen, sur son tonneau, n'ose pas me regarder.
