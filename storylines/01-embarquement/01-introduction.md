---
trigger:
  # Le tout premier événement de l'histoire
  condition: g.chapitre == null
on_display:
  - g.chapitre = "embarquement"
  - g.humanite = 0
  - g.influence_vernier = 0
  - g.secrets_decouverts = []
  - sl.etape = 1
  - CHARACTER "Capitaine de la Pierre Grisse" "Le capitaine. Moi-même."
  - CHARACTER "Josse Daubigny" "L'armateur, mon beau-père, marchand angevin aux gants blancs."
    # Les vivres et l'eau chargés au quai ; le chargement en renverra une partie
  - r.vivres += 60
  - r.eau += 60
actions:
  "Je vous ramènerai votre navire, monsieur.":
    text: Daubigny incline la tête, plus satisfait du « monsieur » que de la promesse. Il s'éloigne sans un regard pour la femme en noir.
  "Gardez vos espions, maître Daubigny.":
    text: |
      Le « maître » a porté. Daubigny pince les lèvres.

      « Je garde ce qui m'appartient, capitaine. Ce navire en fait partie. Vous aussi. »
  "[Prendre le pli sans un mot]":
    text: Daubigny attend un remerciement qui ne vient pas, puis tourne les talons. Derrière lui, la femme en noir n'a pas bougé.
---

**Cette histoire est en cours d'écriture. Ô lecteur, tu peux lire si tu veux mais sache que tout s'arrêtera en queue de poisson. Fais-moi tes retours quand même par message :)**

Quai de la Fosse, Nantes.

Le jour se lève à peine et déjà les portefaix roulent les tonneaux sur les pavés ; l'air sent la vase et le goudron. Le soleil n'est qu'une tache pâle sans chaleur dans la brume dont il ne sortira sans doute pas de la journée.

La _Sainte Bénédicte d'Angers_ est amarrée au bout du quai, à moitié chargée, haute sur l'eau. Sa coque sent encore le goudron frais ; à la poupe, un échafaudage est en cours de démontage : la statue de la sainte vient d'être repeinte. L'allure rénovée du navire ne trompe personne : ceux qui passent devant pressent le pas, un vieux calfat se signe. Plus loin sur le quai, deux marchands espagnols regardent charger, et parlent bas.

Au pied de la passerelle se tient une femme voilée de noir. Elle était là hier. Elle sera là demain. Elle ne dit rien et me regarde. Je ne sais pas son nom, mais je connaissais sans doute celui de son mari.

Monsieur Josse Daubigny arrive à pied, précédé d'un commis qui lui fraie sans ménagement un chemin parmi les portefaix. Manteau fourré, bagues aux doigts, il ne lève pas les yeux vers son navire. Il me tend un pli scellé de cire rouge ; dessus, de sa main, « Au capitaine de la Pierre Grisse », et sa signature : « J. d'Aubigny ».

« Vous l'ouvrirez au large de Belle-Île, pas avant. Tout y est : où trouver le comptoir, ce qu'on y attend de vous, ce que vous m'en rapporterez. »

Il suit mon regard jusqu'à la femme en noir.

« Ignorez-la, mon gendre. Ce navire m'a déjà coûté une fortune ; il ne m'en coûtera pas deux. Et ne vous croyez pas seul, là-bas. J'aurai des yeux à bord. Je saurai ce que vous faites, et ce que vous ne faites pas. »

Il ajuste ses gants blancs.

« Ma fille prie pour vous chaque soir. Faites en sorte que ses prières servent à quelque chose. »
