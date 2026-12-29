---
trigger:
  condition: sl.etape == 2
on_display:
  - sl.etape = 3
actions:
  "Kerbrat, vous garderez la clé du vin.":
    condition: g.cuisinier == "piquet"
    operations:
      - sl.vin_sous_cle = true
      - r.moral -= 5
    text: |
      Kerbrat glisse la clé à sa ceinture. Piquet porte la main à son cœur, comme si je l'avais poignardé.

      « Me soupçonner, moi ! Capitaine ! »

      Puis il éclate de rire, et ressert Ballu. Les hommes, eux, ne rient pas : ils ont compris que leur vin ne coulera pas plus que ce que prévoit le rôle.
  "[Lever mon gobelet à la santé du cuisinier]":
    condition: g.cuisinier == "piquet"
    enabled: r.vivres >= 5
    operations:
      - r.moral += 5
      - r.vivres -= 5
    text: |
      Piquet lève sa gourde en retour, et tout le gaillard d'avant lève son écuelle avec lui. On ressert. On ressert encore. Quelqu'un entonne une chanson à boire que la moitié de l'équipage reprend en chœur.

      Le lendemain matin, le tonneau a encore baissé.
  "Un peu de lard le jeudi aussi, maître Goupil.":
    condition: g.cuisinier == "goupil"
    enabled: r.vivres >= 10
    operations:
      - sl.lard_jeudi = true
      - r.vivres -= 10
      - r.moral += 5
    text: |
      Goupil efface une ligne sur son ardoise, refait son compte, puis le refait encore.

      « Dix jours de moins au bout du voyage, capitaine. Je le note. »

      Il le note. Les hommes, eux, n'ont entendu que « lard ».
  "Les comptes de maître Goupil nous ramèneront vivants.":
    condition: g.cuisinier == "goupil"
    operations:
      - r.moral -= 5
    text: |
      Goupil s'incline, satisfait. Les hommes baissent le nez dans leurs écuelles.

      Vernier essuie la sienne avec son biscuit, consciencieusement.

      « Vivants, c'est déjà beaucoup. Encore faut-il avoir envie de vivre… »

      Quelques rires. Goupil ne relève pas : il compte les biscuits qui restent.
---

La houle est tombée avec le vent du nord. Pour la première fois depuis Paimbœuf, le potager, le foyer de briques du gaillard d'avant, est allumé, et les hommes mangent chaud. Je descends au gaillard d'avant goûter ce que mange mon équipage.

Dans un coin, Petit-Louis fait courir une fève sous trois gobelets d'étain, si vite que les matelots perdent leur biscuit à chaque coup. Ballu, qui vient de perdre le sien, rit plus fort que les autres. Frère Côme fronce les sourcils.

{% if g.cuisinier == "piquet" %}
On sent la soupe de Piquet depuis la dunette : ail, lard fumé, un fond de vin. Les hommes font la queue devant le foyer, l'écuelle tendue, et Piquet sert en parlant fort.

« Du lard de Bayonne, mes agneaux ! Le même que je servais à monseigneur l'amiral de Joyeuse, paix à son âme. Il me disait : “Piquet, sans toi, je mangerais comme un huguenot.” »

Ballu tend son écuelle pour la troisième fois. Même Vernier se tait pour manger.

Maître Moustache se frotte aux chausses de Piquet, qui lui jette une couenne.

« Toi aussi, mon agneau. »

Kerbrat me prend à part.

« Le tonneau de vin des hommes. Il a baissé d'une main depuis Belle-Île. »

Piquet a l'oreille fine.

« L'évaporation, capitaine ! Plus on descend vers le sud, plus le soleil a soif. »

« Il pleut depuis Belle-Île », dit Kerbrat.
{% else %}
Goupil a préparé une bouillie de fèves, grise et sans sel. Il la sert avec une louche qu'il arase du pouce, et chaque écuelle reçoit exactement la même part. À côté du foyer pend une ardoise couverte de chiffres à la craie.

« Une livre et demie de biscuit par homme et par jour, une écuelle de fèves. Le lard, c'est le dimanche. »

{% if sl.destination_revelee %}
Il a refait ses comptes depuis Belle-Île, et me le dit à voix basse :

« Le Pérou, ce n'est pas les Antilles, capitaine. J'ai retiré une once de biscuit à chacun. Personne ne s'en est encore aperçu. »
{% else %}
Ses comptes sont faits pour les Antilles. Je ne le détrompe pas.
{% endif %}

Un matelot goûte, grimace, et jette le reste par terre pour le chat. Goupil prend sa craie.

« Une ration perdue. »

Maître Moustache vient renifler la bouillie, puis repart chasser dans la cale, la queue haute.

{% if g.artificier == "mauduit" %}
Mauduit, lui, racle le fond de son écuelle, puis la lèche, consciencieusement. Trente ans de sièges, il a dû manger pire.
{% else %}
Vargas touille sa bouillie du bout de sa cuillère, la contemple, et soupire.

« _Esse oportet ut vivas, non vivere ut edas._ Il faut manger pour vivre, et non vivre pour manger. Cicéron. J'ignorais que maître Goupil l'avait lu. »
{% endif %}

Ballu mâche longtemps, sans rien dire. Kerbrat repose sa cuillère.

« Ça tient au corps. »
{% endif %}
