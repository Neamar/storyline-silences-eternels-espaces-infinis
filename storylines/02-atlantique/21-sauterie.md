---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, voile suit
  condition: sl.etape == 21 AND g.cuisinier == "piquet"
  weight: 2
on_display:
  - r.vivres -= 10
actions:
  "[Tendre mon gobelet]":
    enabled: r.vivres >= 5 AND r.eau >= 5
    operations:
      - r.moral += 5
      - r.vivres -= 5
      - r.eau -= 5
    text: |
      Piquet le remplit à ras bord, et le tillac m'acclame comme si j'avais pris un galion. On ressert. On découpe la carcasse jusqu'à l'os, puis on fait griller les os. Le Guen chante une complainte de Douarnenez dont tout le monde reprend le refrain, même ceux qui n'en comprennent pas un mot.

      Lhuillier lève son gobelet vers le mien, et le vide avant moi.

      Au matin, le tonnelier vient me trouver, la mine longue. Le porc était salé comme il faut, et le vin coupé d'eau pour qu'il dure : deux tonneaux d'eau ont été entamés dans la nuit.
  "Ce sera retenu sur votre part, maître Piquet.":
    operations:
      - r.moral -= 5
      - g.humanite -= 1
    text: |
      Piquet ouvre la bouche, puis la referme. Il repose sa louche.

      « Sur ma part. Bien sûr, capitaine. »

      Les chants s'arrêtent. Il sert la fin du cochon en silence, et les hommes mangent sans lever les yeux, comme s'ils volaient eux aussi.

      En regagnant ma chambre, je m'aperçois que Daubigny a utilisé la même phrase dans sa lettre.
  "Aux fers pour la nuit. Et salez ce qui reste de cette viande.":
    operations:
      - r.moral -= 5
      - r.vivres += 5
      - g.humanite -= 1
      - g.influence_vernier += 1
    text: |
      Ballu essuie ses doigts sur ses chausses, lentement, et regarde la broche avant de regarder Piquet. Piquet lui tend lui-même les poignets.

      « Salez-le bien, mes agneaux. Une poignée par livre, pas moins. »

      On décroche la broche. Les hommes regardent passer le cochon jusqu'à l'écoutille de la cale, l'écuelle encore tendue. Petit-Louis garde son os serré contre lui, comme si on allait le lui prendre aussi.

      On entend Piquet chanter aux fers jusqu'au milieu de la nuit.

      À l'avant, Vernier ronge la seule côte qu'on n'a pas reprise, assis sur un rouleau de cordage.

      « Dieu nous préserve de bien vivre ! Le capitaine veut que nous mourions tristes. »
---

Dans ma chambre, à la chandelle, j'écris à ma femme une lettre que je ne pourrai jamais envoyer.

> Ma mie,
>
> Nous avons passé la Ligne. Les étoiles ne sont plus les mêmes ; Kerbrat m'en montre d'autres, sans me dire leur nom. Je me porte bien.
>
> Il y a à bord un homme que le prévôt m'a imposé à Nantes. Il parle bien, et les hommes l'écoutent. On ne pend pas un homme pour ses paroles, mais ses paroles vont finir par me faire pendre. Chez ton père, à table, on le prendrait pour un homme de bonne compagnie et tu le trouverais charmant, je crois. C'est ce qui m'inquiète.
>
> Ton père m'a dit qu'il avait un homme à bord. Il ne m'a pas dit lequel. Depuis, je les regarde tous. Vernier, évidemment. Kerbrat a servi les Espagnols{% if g.artificier == "vargas" %}, Vargas en porte le nom{% endif %}, et Lhuillier en sait plus qu'il ne le dit sur

Je raye la dernière phrase, puis tout le paragraphe. À quoi bon ? Elle ne lira ces mots qu'à mon retour. D'ici là, j'aurai trouvé l'espion, ou bien tout cela n'aura plus d'intérêt.

Reste la date. Je ne sais plus quel jour nous sommes : depuis la Ligne, les jours se ressemblent, et le livre de bord est chez Kerbrat.

À l'avant, des rires. Puis un fifre, et des chants.

{% if sl.fete_ligne %}
La Ligne est passée depuis une semaine. Je croyais les hommes rassasiés de fêtes.
{% else %}
J'ai interdit la fête de la Ligne. On chante quand même.
{% endif %}

Petit-Louis entre sans frapper, les joues luisantes de graisse, et pose une assiette fumante sur ma lettre.

« De la part de maître Piquet, capitaine ! C'est la Saint-Anselme ! »

Ses yeux restent un instant sur la page. Il ne sait pas lire, je crois.

Il est reparti avant que je puisse demander qui est Anselme. J'écris tout de même la date : « le jour de la Saint-Anselme ». Puis l'odeur me fait lever les yeux de la page. Je tire l'assiette à moi : une côte rôtie, la couenne dorée qui craque sous le couteau, la chair rose. Pas du lard de la cale, dessalé dans l'eau de mer. De la viande fraîche.

Je monte, mon assiette à la main. Au gaillard d'avant, tout l'équipage est assis autour du potager. Ce qui reste du cochon tourne sur une broche improvisée et la graisse grésille dans les braises. Piquet découpe, le tablier noué sous les bras, et sert en parlant fort. À côté de lui, sur un tonneau, Lhuillier tient un gobelet ; ils trinquent comme deux vieux compères.

Piquet me voit, et lève son couteau.

« Capitaine ! Vous avez goûté ? Le dernier cochon de la chrétienté australe ! C'est ma fête, capitaine : saint Anselme, mon saint patron, docteur de l'Église et archevêque de Cantorbéry, un homme qui savait manger. »

Frère Côme, au bord du cercle, n'a pas d'assiette.

« La Saint-Anselme est le vingt et un avril, maître Piquet. »

« En France, mon frère ! Ici, l'étoile du Nord est passée sous l'eau. Tout est à l'envers : les saisons, les étoiles, et le calendrier avec. »

Les hommes rient. Lhuillier lève son gobelet vers frère Côme. Je ne ris pas.

« Ce cochon était pour le détroit, maître Piquet. »

« Le détroit ! Il aurait maigri d'ici là, la pauvre bête, de froid et de chagrin. Je lui ai épargné ça. Saint Anselme m'en saura gré. »

Au fond, un matelot lance :

« Et le vin de Hamon, c'était la Saint-Anselme aussi ? »

Piquet porte la main à son cœur.

« Le vin, non coupable ! Le cochon… je vous laisse seuls juges. »

Nouveaux rires. Petit-Louis ronge un os, assis entre les pieds de Ballu{% if NOT s.crises.chat_mange %} ; Maître Moustache lui lèche les doigts{% endif %}. Le Guen a de la graisse jusque dans la barbe. Les visages autour du feu sont ceux d'hommes qui ont oublié pour une soirée où ils vont.

Mon assiette sent délicieusement bon.
