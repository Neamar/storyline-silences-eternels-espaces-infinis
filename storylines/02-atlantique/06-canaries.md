---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, diner_benedicite suit
  condition: sl.etape == 6 AND NOT sl.destination_revelee
  weight: 2
actions:
  "Je vous ai menti. Nous allons au détroit de Magellan.":
    operations:
      - r.moral -= 10
      - g.humanite += 1
      - g.influence_vernier += 1
    text: |
      Personne ne dit rien. Le Guen crache par-dessus le bord. Un jeune matelot, derrière lui, se signe.

      « Et si on refuse ? » lance une voix, au fond.

      « Les Antilles sont par là. À la nage. »

      Les hommes regagnent leurs postes, lentement. Vernier reste un moment en arrière, les bras croisés. Son sourire navré est une fausse sollicitude qui m'est insupportable.

      « Une vérité, capitaine. C'est un début. »
  "[Montrer la lettre de l'armateur]":
    operations:
      - sl.lettre_montree = true
      - r.moral -= 5
      - g.influence_vernier += 2
    text: |
      Je tends la lettre de Daubigny. Les hommes la regardent sans la prendre : aucun ne sait lire. C'est Vernier qui s'en saisit.

      Il la lit à voix haute, lentement, en détachant chaque mot : « Les hommes n'ont pas à savoir où ils vont avant d'avoir passé le détroit. » Puis il s'arrête sur la signature, et sourit.

      « “J. d'Aubigny”. Avec une apostrophe. Notre armateur s'est anobli depuis Nantes, on dirait. »

      Les rires éclatent, et la colère des hommes se tourne vers le marchand d'Angers. Mais j'entends aussi, dans les rangs : « Le capitaine obéit au marchand. »

      Vernier replie la lettre avec soin, puis me la rend. Je me demande jusqu'où il l'a lue.
  "Le capitaine n'a de comptes à rendre qu'à Dieu et au roi. À vos postes.":
    operations:
      - r.moral -= 15
      - g.humanite -= 1
      - g.influence_vernier += 1
    text: |
      Ballu fait un pas à mes côtés, et les hommes se dispersent devant lui. Personne ne discute.

      Mais à la relève, le quart monte en silence. Et au gaillard d'avant, plus personne ne chante.
---

Archipel des Canaries.

À l'aube, un cône de neige perce les nuages, loin à tribord : le pic de Tenerife.

Le Guen descend de la hune plus vite qu'il n'y est monté. Il vient droit à moi, son bonnet à la main{% if sl.coiffe_jetee %}. C'est la première fois qu'il m'adresse la parole depuis que j'ai jeté sa coiffe à la mer.{% else %}, le sachet de sa coiffe renoué autour du cou.{% endif %}

« Sauf votre respect, capitaine. J'ai fait deux fois la route des Îles. Le pic, c'est là qu'on vire à l'ouest, pour prendre les vents d'est. »

Il regarde Kerbrat, à la barre, qui tient le cap au sud.

« Pourquoi on ne vire pas ? »

Les hommes se sont approchés. Ils ne disent rien, mais ils sont là, de plus en plus nombreux, et ils attendent.

C'est Vernier qui répond pour moi.

« Parce que nous n'allons pas aux Antilles, mes amis. Nous allons à la mer du Sud, par le détroit de Magellan, là où les Espagnols pendent les Français à leurs vergues. Six mois de mer, si Dieu le veut. Le capitaine le sait depuis Nantes. »

{% if NOT s.embarquement.repris_de_justice %}
« Et à trente, mes amis. Magellan en avait deux cents, et il n'est pas revenu. »
{% endif %}

J'accuse le coup, surpris. Comment sait-il ? Il continue :

« Il vous a menti une fois. Il vous men... »

Je le fais taire d'une main sur la poitrine, interrompant sa phrase, mais tout le monde entend la fin sans qu'elle soit prononcée.

Sur la dunette, Solange Ozanne regarde la mer.

{% if g.cuisinier == "goupil" %}
Goupil se fraie un chemin jusqu'à moi, sa tablette sous le bras. Il est pâle.

« Mes comptes sont faits pour les Antilles, capitaine. Si c'est le détroit, il faut réduire la ration. Dès ce soir. »

Il l'a dit assez fort pour que tous l'entendent.

{% if sl.lard_jeudi %}
« Et le lard du jeudi ? » demande quelqu'un.

Goupil ne répond pas, mais pince les lèvres.
{% endif %}
{% endif %}

Tous les regards sont sur moi.
