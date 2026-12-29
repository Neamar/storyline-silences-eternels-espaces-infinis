# Crises

Les interruptions répétables qui ne terminent pas l'histoire : famine et soif (voir `notes/equilibrage.md`). Elles peuvent survenir dans n'importe quel chapitre après l'embarquement : la condition exige `g.chapitre != null`, car `r.vivres` et `r.eau` valent 0 avant l'introduction.

Poids 100 à 199 : elles coupent le chapitre en cours, jamais une scène en plusieurs événements (poids 200+). Chaque action redonne des vivres ou de l'eau, ce qui fait sortir de l'événement ; il revient à l'étape suivante si cela ne suffit pas. Le texte doit donc supporter d'être relu.

La mutinerie (`r.moral <= 0`) est une fin : elle va dans `end`.

## Événements

- **`chat`** (`r.vivres <= 0`, poids 101, une seule fois, juste avant la première famine). Maître Moustache, le chat du bord, a disparu : Petit-Louis l'appelle dans la cale, une odeur de viande grillée à l'avant alors que le potager est éteint, Ballu regarde la mer. Quelqu'un l'a mangé, on ne saura pas qui. Le chat est présenté dans `embarquement/chargement` et rappelé dans `atlantique/premiere_soupe`, `poissons_volants` et `sauterie` (ces deux derniers seulement si `NOT s.crises.chat_mange`).
- **`famine`** (`r.vivres <= 0`, poids 100). Le cuisinier vient annoncer qu'il n'y a plus rien ; Ballu expose les deux issues, et en dit trop sur sa propre disette de mousse (voir son secret dans `notes/personnages.md`). Ouvrir les caisses du comptoir (le blé de semence) ou manger le cuir et les rats.
- **`soif`** (`r.eau <= 0`, poids 110, plus urgente que la faim). Boisseau, le tonnelier (présenté dans `atlantique/eau_croupie`), a sondé les tonneaux : tous sonnent creux. Kerbrat compte les issues sur ses doigts. Le vin du comptoir (l'ivresse, et Vernier qui parle), l'eau de mer distillée par l'artificier dans le chaudron du cuisinier, en brûlant le bois du navire (Vargas cite della Porta, _Magia naturalis_, 1589), ou l'eau de mer bue telle quelle (un novice voit une côte qui n'existe pas).

## Drapeaux `sl.`

- `sl.chat_mange` : Maître Moustache a disparu, à la première famine (`chat`). Lu par les chapitres qui mentionnent le chat (`s.crises.chat_mange`).
