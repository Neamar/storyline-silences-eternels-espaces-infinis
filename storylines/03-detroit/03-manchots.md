---
trigger:
  condition: sl.etape == 3
on_display:
  - sl.etape = 4
actions:
  "Salez tout. Le détroit est encore long.":
    operations:
      - r.vivres += 40
      - r.moral -= 5
    text: |
      {% if g.cuisinier == "piquet" %}
      Piquet lève les bras au ciel.

      « Du sel ! Sur une viande pareille ! »

      Puis il sale, en goûtant tout ce qui passe à sa portée.
      Trois jours durant, le pont est rouge. Les barils se remplissent. Le soir, les hommes mangent leur biscuit en regardant les barils, et la graisse qu'on fait fondre pour les lampes leur met l'eau à la bouche.
      {% else %}
      Goupil a déjà fait ses comptes. Il fait plumer, vider, découper ; il sale par couches, une poignée de sel entre chaque, sans en perdre un grain. Rien ne se perd : les peaux pour le cuir, la graisse pour les lampes.

      Trois jours durant, le pont est rouge. Les barils se remplissent. Le soir, chacun reçoit son biscuit et sa fève, comme d'habitude. Goupil tient ses comptes à la lueur d'une lampe qui sent le poisson.

      « Quarante jours de viande, capitaine. Une bonne affaire. »
      {% endif %}

      Ballu, lui, passe ses journées au dépeçage, et je le vois porter à sa bouche plus d'une poignée de lard cru.
  "Ce soir, les hommes mangeront tout leur soûl.":
    operations:
      - r.vivres += 20
      - r.moral += 10
    text: |
      {% if g.cuisinier == "piquet" %}
      Piquet n'attendait que ça. Il fait allumer trois feux sur la plage, embroche les oiseaux par douzaines, les farcit de moules et d'une herbe grise qu'il a trouvée entre les rochers. La viande est noire, grasse, elle sent le poisson et le gibier à la fois. C'est la meilleure chose que nous ayons mangée depuis Nantes.

      La moitié des oiseaux pourrit sur les galets avant qu'on ait pensé à les saler. Personne ne s'en soucie.
      {% else %}
      Goupil me regarde comme si je lui demandais de jeter son argent à la mer, mais il obéit. Il fait bouillir les oiseaux dans le grand chaudron à l'eau de mer : une viande grise, dure, qui sent l'huile de lampe.

      Les hommes la mangent quand même, à pleines mains, jusqu'à ce que la graisse leur coule dans les manches. Pour la première fois depuis des semaines, l'entrepont s'endort le ventre plein. Goupil sale le reste dans la nuit, en marmonnant des chiffres.
      {% endif %}

      Ballu mange plus que tout le monde, un oiseau après l'autre, sans rien dire, comme s'il avait peur qu'on le lui reprenne.
---

Au sortir des goulets, le détroit s'élargit en un grand bassin gris, semé d'îles basses. De loin, l'une d'elles paraît couverte de pierres noires et blanches. Puis les pierres se mettent à bouger.

« Des pingouins, dit Kerbrat. _Pen gwenn_, tête blanche, en breton. »

Des milliers d'oiseaux, gros comme des oies, qui ne volent pas. Ils se tiennent debout, serrés les uns contre les autres, le dos noir et le ventre blanc, et vont en se dandinant jusqu'à l'eau.

« Des dominicains ! crie quelqu'un. En procession ! »

Les hommes rient. Frère Côme serre les lèvres, mais ne dit rien.

Ballu descend à terre avec vingt hommes et des bâtons. Les oiseaux ne fuient pas. Ils regardent venir les hommes, la tête penchée, et se laissent assommer sans un cri. Les hommes frappent, et frappent encore. Le soir, les oiseaux morts s'entassent sur la plage en tas plus hauts qu'un homme, et l'île, en face, paraît à peine moins noire.

Petit-Louis remonte à bord le dernier, un oiseau vivant serré sous le bras, qui se débat et lui pince les doigts. Il ne veut pas le lâcher.

{% if NOT s.crises.chat_mange %}
Maître Moustache, assis sur le cabestan, le regarde passer avec un air curieux.
{% endif %}

{% if g.cuisinier == "piquet" %}
Piquet vient me trouver, les bras rouges jusqu'aux coudes.

« Capitaine, je peux vous saler tout ça pour le détroit. Ou je peux vous en faire, ce soir, un festin dont on parlera jusqu'à Lima. »
{% else %}
Goupil vient me trouver, sa tablette à la main.

« Capitaine, salé, ça tient deux mois. Mais il faut le saler tout de suite. Les hommes voudront manger ce soir. »
{% endif %}
