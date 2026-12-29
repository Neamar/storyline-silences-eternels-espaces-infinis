---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, froid suit
  condition: sl.etape == 22 AND sl.negrier_aborde
  # Suite immédiate : poids ≥ 200, passe devant les interruptions
  weight: 202
actions:
  "Nous ne pouvons rien pour eux. Éloignez-nous.":
    operations:
      - r.moral -= 10
      - g.humanite -= 2
    text: |
      Kerbrat ne traduit pas. L'homme au collier comprend quand même. Il nous regarde larguer nos voiles, prendre le vent, et s'éloigner, sans un geste.

      Il est encore debout contre le plat-bord quand le navire n'est plus qu'un point sur la mer.

      Les hommes ne parlent pas de la journée. Le soir, à la prière, frère Côme s'arrête après « pardonnez-nous nos offenses ». Le silence dure longtemps. Puis il reprend, plus bas.
  "Prenez leur eau et leurs vivres.":
    operations:
      - r.vivres += 15
      - r.eau += 10
      - r.moral += 5
      - r.equipage -= 1
      - g.humanite -= 5
      - g.influence_vernier += 1
    text: |
      Ils ne nous laissent pas monter. Il faut tirer.

      Les arquebuses parlent d'abord, puis les piques. Ils se battent avec ce qu'ils ont, des sabres portugais, des chaînes, des douves de tonneau, et ils n'ont plus de forces. Un de nos gabiers tombe entre les deux coques, un couteau dans le ventre, et les requins ne le laissent pas remonter.

      Nous hissons à bord quatre tonneaux d'eau croupie, des sacs de fèves, du biscuit charançonné. De la cale montent des cris que je n'oublierai pas.

      Vernier aide à porter les sacs. Il est le seul à parler.

      « Ils seraient morts de toute façon, capitaine. Vous leur avez épargné la peine d'attendre. »

      Ce soir, il y a plus à manger, et pourtant personne ne mange. {% if g.artificier == "mauduit" %}Seul Mauduit finit son écuelle.{% endif %}
  "Faites passer de l'eau et du biscuit.":
    enabled: r.vivres >= 20 AND r.eau >= 20
    operations:
      - r.vivres -= 20
      - r.eau -= 20
      - r.moral -= 5
      - g.humanite += 3
      - sl.tonneaux_donnes = true
    text: |
      On tend un cordage d'un bord à l'autre, et l'on fait glisser les tonneaux un par un. Les hommes grognent : c'est leur eau qui s'en va, et ils le savent. Personne ne refuse pourtant de haler.

      De l'autre côté, on ouvre le premier tonneau à coups de sabre. On boit à même les mains. On en descend dans la cale.

      Lhuillier attache au cordage sa charpie et ses onguents. Personne ne le laissera passer ; alors il montre de loin, sur sa propre jambe, comment on panse une cheville mordue par le fer.

      Kerbrat montre l'ouest à l'homme au collier, le soleil couchant, et dessine du doigt une côte dans l'air.

      « Le Brésil. Les Portugais. Mais la côte est grande. »

      Le soir, le négrier tourne toujours sur lui-même. Il est un peu plus loin. Je ne saurai jamais si l'eau a suffi, ni si le vent les a portés vers une terre, ou vers un marché.
  "Allez avec eux. Et que Dieu, le vôtre ou le mien, vous mène à terre.":
    condition: s.embarquement.repris_de_justice
    enabled: r.vivres >= 20 AND r.eau >= 20
    operations:
      - r.vivres -= 20
      - r.eau -= 20
      - r.moral -= 5
      - r.equipage -= 2
      - CHARACTER "Le More" "Un repris de justice grenadin, parti mener le négrier vers le Brésil."
      - g.humanite += 3
      - sl.tonneaux_donnes = true
    text: |
      On tend un cordage d'un bord à l'autre, et l'on fait glisser les tonneaux un par un. Les hommes grognent : c'est leur eau qui s'en va, et ils le savent. Personne ne refuse pourtant de haler.

      Le More passe le dernier, avec l'autre volontaire, accroché au cordage au-dessus des requins. De l'autre côté, l'homme au collier lui tend la main pour l'aider à franchir le plat-bord. Il porte en bandoulière une trousse fournie par Lhuillier.

      Le soir, le négrier a hissé un lambeau de voile sur son tronçon de mât, et il fait route vers l'ouest, lentement. Je le regarde jusqu'à la nuit. Je ne saurai jamais s'ils ont mené ces hommes à terre, ou au marché.
---

Kerbrat nous met en panne sous le vent du négrier, et c'est lui qui dérive vers nous, lentement, avec son odeur. Quand il est à portée de voix, on voit enfin son pont.

Ils sont une vingtaine d'hommes noirs sur le pont, peut-être plus, si maigres qu'on leur voit le jour entre les côtes. Ils tiennent des sabres, une pique, des barres de fer. Certains ont encore des fers aux chevilles, la chaîne brisée. À la grand-vergue pend un corps en chemise, le visage blanc, qui tourne avec la brise.

En dessous, dans la cale, d'autres voix. Beaucoup d'autres.

Un homme s'avance contre le plat-bord. Il est grand, il a un collier de fer au cou, et il crie quelque chose dans une langue qui ressemble à de l'espagnol.

Kerbrat écoute, les sourcils froncés.

« Du portugais. Mal parlé. Il demande où est la terre. Combien de jours. »

{% if sl.kerbrat_surveille %}
Je n'ai que la parole de Kerbrat pour savoir ce qu'ils disent. Ballu, à côté de lui, le regarde traduire.
{% endif %}

Kerbrat leur répond. Cent lieues jusqu'à la terre la plus proche. L'homme traduit aux siens dans un souffle. Sur le pont du négrier, quelqu'un se met à gémir. Un autre lâche sa barre de fer, et s'assied contre le mât, la tête dans les mains.

Quand l'homme au collier nous fait face de nouveau, il montre le pont, la cale, et parle longtemps.

« Ils ont tué l'équipage. Les requins ont eu le reste. Ils n'ont plus d'eau depuis quatre jours. Il en meurt en bas, chaque nuit. Personne ne montera à bord. Personne. »

Frère Côme s'est avancé jusqu'au plat-bord. Il regarde longtemps le corps qui tourne au bout de la vergue.

« Ils ont tué leurs maîtres, capitaine. Ce sang-là, Dieu le leur demandera. »

Puis il regarde les hommes qui nous font face, leurs côtes, leurs chevilles en sang.

« Mais saint Luc nous parle d'un homme tombé aux mains de brigands, entre Jérusalem et Jéricho. Le prêtre passa outre, et le lévite aussi. Celui qui s'arrêta était un Samaritain. Il n'a pas demandé au blessé ce qu'il avait fait. »

{% if s.embarquement.repris_de_justice %}
Un homme passe devant lui : le More. Il s'accoude au plat-bord, scrute ceux d'en face, et porte la main à son cœur.

« _Salam aleïkoum._ »

En face, l'homme au collier se fige. Puis il porte à son tour la main à son cœur.

« _Aleïkoum salam._ »

Un autre le répète derrière lui, puis un autre encore. Une pique s'abaisse.

Frère Côme regarde le More, puis les captifs. Il ouvre la bouche, et ne dit plus rien.

Le More se tourne vers moi. Un autre des hommes du prévôt s'est rangé à côté de lui.

« Ils ne savent pas tenir une barre, capitaine. Nous, si. »

Deux hommes de moins pour le détroit. Deux hommes sortis des geôles de Nantes, sur un navire sans maître, au large d'une côte où l'on vend les hommes.
{% endif %}

Vernier s'est glissé près de moi.

« Ils ont égorgé leur équipage, capitaine. Ils égorgeront le nôtre. Leur eau, leurs vivres : prenez-les, ils mourront de toute façon. »
