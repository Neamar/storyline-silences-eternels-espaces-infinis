---
trigger:
  condition: sl.etape == 2
on_display:
  - sl.etape = 3
  - r.vivres -= 5
  - r.eau -= 5
  - r.equipage -= 5 IF sl.route == "cote"
  - r.equipage -= 8 IF sl.route == "large"
  # Le mourant de frère Côme, en cascade selon qui a survécu au détroit
  - sl.mourant = "Guillou"
  - sl.mourant = "Jacquot" IF s.embarquement.repris_de_justice
  - sl.mourant = "Tanguy" IF NOT s.detroit.canot_envoye AND NOT s.detroit.le_guen_sauve
  - sl.mourant = "Le Guen" IF s.detroit.le_guen_sauve
actions:
  "Désormais, c'est moi qui recevrai les dernières volontés.":
    operations:
      - sl.plume_reprise = true
      - g.influence_vernier -= 1
    text: |
      Vernier pose la plume sur la table, et s'incline.

      « Elle est à vous, capitaine. Vous en ferez meilleur usage que moi. »

      Je descends moi-même porter le testament à {{ sl.mourant }}.
  "[Lui rendre la plume]":
    operations:
      - g.influence_vernier += 1
    text: |
      Vernier reprend la plume, et l'essuie sur sa manche.

      « À chacun son métier, capitaine. »

      Il redescend dans l'entrepont, le testament à la main, vers le hamac de {{ sl.mourant }}.
---

Le mal de terre monte à bord avec le brouillard.

D'abord les gencives, qui gonflent et saignent au premier biscuit. Puis des taches violettes sur les jambes, et les dents qui branlent. Les vieilles cicatrices se rouvrent, le corps oubliant qu'il avait guéri. Les hommes se traînent à la manœuvre, s'assoient au pied du mât pour reprendre leur souffle, et ne se relèvent plus.

{% if sl.route == "large" %}
Au large, nous n'avons rien à leur donner. Pas une herbe, pas un fruit : rien que le biscuit, qu'ils ne peuvent plus mâcher.
{% else %}
La côte défile sur tribord, verte, à une lieue. Les malades la regardent comme une table servie à travers une grille.
{% endif %}

Lhuillier ne dort plus. Il passe d'un hamac à l'autre avec sa lanterne, et presse les gencives du pouce pour voir si le sang vient. Le premier homme meurt le deuxième jour.

Au pied de l'échelle de l'entrepont, Vernier a posé une écritoire sur un tonneau. Les hommes viennent le trouver, un par un, et dictent.

« À ma sœur, à Paimpol. {% if s.crises.part_promise %}La part que le capitaine a jurée{% else %}Ma part du voyage{% endif %}, et mon couteau. »

« Dites à ma femme qu'elle peut se remarier. Pas avec Le Bihan. »

« Trois sous que me doit Boisseau. Qu'il les donne pour une messe. »

« J'ai rien. Écrivez juste mon nom. Quelque part. »

Vernier écrit tout. Il relit à voix haute, en ajoutant ses formules : « par-devant témoins », « pour le repos de son âme ». Les hommes repartent plus droits ; à défaut de tombe, ils auront eu un notaire.

Puis il porte les papiers à Lhuillier, qui signe en second, entre deux malades, sans les lire.

L'usage aurait voulu que je les reçoive ; le capitaine est le notaire du bord. Personne n'est venu me trouver.

Le cinquième soir, Lhuillier s'endort assis contre un hamac, sa lanterne encore allumée entre les genoux. Personne n'ose le réveiller. Vernier monte à la dunette, un papier à la main.

« {{ sl.mourant }} ne passera pas la nuit, capitaine. Il lui faut un second témoin qui sache signer, et le chirurgien a besoin de son sommeil. »

Il me tend le papier.

> Au nom du Père, du Fils et du Saint-Esprit. Par-devant nous a comparu {{ sl.mourant }}, de l'équipage de la _Sainte Bénédicte d'Angers_, malade de corps, sain d'esprit, qui, ne sachant signer, a fait sa marque ci-dessous. Il lègue sa part du voyage à qui priera pour lui, et demande les derniers sacrements de la main de frère Côme, aumônier du bord.
>
> Premier témoin : Thibaut Vernier.

Une croix, tremblée, pour le mourant. Puis la signature de Vernier, et sous son nom, un paraphe qui s'enroule trois fois sur lui-même, file vers la droite, et finit en boucle, comme un nœud coulant. Au-dessous, la place d'un nom.

Vernier trempe la plume, et me la tend.

Je la prends, et je ne signe pas. Je regarde le paraphe. Je le connais.

{% if s.crises.liste_vue %}
L'écriture, je l'ai vue sur la liste de l'entrepont, celle que Petit-Louis m'a apportée, celle des croix. Mais ce paraphe, je l'ai vu bien avant, et je n'ai jamais su à qui il était. J'ai signé à côté.
{% else %}
Je l'ai déjà vu, une fois, et je n'ai jamais su à qui il était. J'ai signé à côté.
{% endif %}

_Angers._

_Le cabinet de Daubigny, la pluie contre les vitres, l'odeur de la cire. Sur le bureau, un rapport de mer, tourné vers moi. Je n'en ai lu que la fin : « perdu corps et biens, par fortune de mer ». Au bas de chaque page, le paraphe d'un clerc, trois boucles et un nœud coulant. Le doigt de Daubigny, posé à côté, là où il fallait signer._

_« Signez, mon gendre. Fortune de mer. Personne n'aura rien à se reprocher. »_

_J'ai signé._

Une goutte d'encre tombe de la plume, sur le testament. Je signe à côté.

Vernier jette une pincée de sable sur l'encre, et souffle.

« Mon paraphe vous trouble, capitaine ? C'est lui qui m'a perdu. Un faussaire sait imiter toutes les mains, sauf la sienne. »
