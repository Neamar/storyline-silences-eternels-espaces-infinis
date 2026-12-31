---
trigger:
  # Le moral retombe à 0 après la grève (crises/greve, poids 120, une seule fois) : c'est la fin
  condition: r.moral <= 0 AND g.chapitre != null
  weight: 100
---

Ils viennent de nuit, sans un cri.

Je m'éveille avec une main sur la bouche et une lanterne dans les yeux. Ils sont quatre dans ma chambre. Je reconnais l'un d'eux : c'est moi qui l'ai engagé, sur le quai de la Fosse.

Sur le tillac, Ballu est à genoux, les mains liées dans le dos, le visage en sang. Il a fallu six hommes. Kerbrat, à côté de lui, n'a pas résisté ; il me regarde passer sans rien dire.

Vernier attend près de l'écoutille, les mains derrière le dos, comme un juge.

« Une nuit dans la cale, _capitaine_. Le temps de nommer les nouveaux officiers. »

L'écoutille se referme au-dessus de moi.

Il fait noir. Ça sent l'eau croupie, le goudron, et les rats, qui ne se gênent pas. J'entends, au-dessus, des pas, des rires, puis la voix de Vernier, posée, qui ne crie jamais. Et puis, un mouvement : le navire vire de bord.

{% if g.humanite > -3 %}
Au milieu de la nuit, un frottement contre la grille. Une petite main passe entre les barreaux, et une tasse d'eau descend au bout d'une ficelle.

« C'est moi, capitaine. »

Petit-Louis reste là un moment, sans parler, puis ses pieds nus s'éloignent sur le pont.
{% else %}
Personne ne vient. Les rats, seulement, qui s'enhardissent.
{% endif %}

Je pense à mon précédent voyage avec la _Sainte Bénédicte_. À ceux qui sont restés à bord quand j'ai pris le canot.

Au matin, on me remonte sur le tillac. Le canot est déjà à l'eau, le long du bord, avec un tonneau et un sac de biscuit à moitié vide.

Kerbrat est à la barre, Ballu aux fers à ses pieds. Vernier a besoin d'un pilote, et Kerbrat a accepté. Il ne me regarde pas. Je comprends : c'est le prix de la vie de Ballu.

Vernier se tient à la coupée. Solange Ozanne est à son bras.

{% if s.atlantique.liaison_devinee OR "solange" IN g.secrets_decouverts %}
Je ne suis pas surpris. Elle soutient mon regard.
{% elif g.secret_diner != null %}
Je la regarde, et je comprends enfin d'où il tenait ce que je disais à ma table.
{% else %}
Elle soutient mon regard, sans un mot. Depuis combien de temps ?
{% endif %}

Vernier désigne le canot d'un geste élégant.

« Vous connaissez le chemin, capitaine. »

Je descends l'échelle. Personne ne me retient.

On largue l'amarre. La _Sainte Bénédicte_ prend le vent et s'éloigne, ses voiles blanches dans le soleil du matin, et je reste seul sur l'eau, assis à l'arrière d'un canot trop grand pour un homme seul.

Cette fois, c'est moi qui la regarde partir.

Le silence éternel de cet espace infini m'effraie.
