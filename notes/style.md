# Style

Narration à la première personne, au présent : c'est le capitaine qui raconte. Les personnages le vouvoient.

Le ton est grave et sobre. L'émotion se montre (show don't tell). Les petites touches comiques sont bienvenues dans les scènes du quotidien/

Pour le vocabulaire, la lisibilité passe avant la technique : « reflux » plutôt que « jusant », « plancher » plutôt que « vaigrage ». On garde quelques mots justes lorsque le contexte permet de les deviner facilement.

Penser à vérifier les anachronismes historiques : vers 1590, les guerres de Religion ne sont pas finies. Pour les anachronismes de nom, je suis plus souple (par exemple la cotriade peut être mentionnée)

Les personnages sont présentés en une ou deux phrases : un détail physique, un geste, un trait ou un surnom.

À sa première apparition, un personnage qui compte entre dans l'index par `CHARACTER "Nom" "Une phrase."`, dans l'`on_display` (ou dans l'action qui l'engage, pour le cuisinier et l'artificier). La phrase ne trahit aucun secret. Les figurants (le pilote, le commis) n'y entrent pas ; un matelot qui revient souvent, comme Tanguy, y entre, et sa description suit son sort.

Essayez d'annoncer les secrets en avance (le coffre de Lhuillier qui tinte, les lettres de Marguerite nouées d'un ruban, le regard de Jeanne qui se vide un instant) pour "gratifier" le lecteur perspicace.

Chacun sa voix :

- Kerbrat : peu de mots, des phrases courtes ;
- Ballu : bourru, direct ;
- Vernier : des phrases bien tournées, ironiques et mordantes
- Daubigny : condescendant, « mon gendre » ;
- Côme : ardent et péremptoire contre les superstitions, un peu la foi du pharisien (mais la vraie foi tout de même)
- Piquet : hâbleur ; Goupil : comptable ; Vargas : brillant, mondain ; Mauduit : laconique.
- Les marins jasent et les répliques anonyme suffisent pour transmettre les rumeurs.

Les présages ont une explication rationnelle sans être jamais tranchés.

Un événement de transition peut n'avoir qu'une action (par exemple un ordre du capitaine « Larguez les amarres. »)

Le `text` d'une action montre la conséquence, souvent par la réaction d'un tiers (Ballu, Kerbrat, le commis).
Un choix sans effet chiffré est acceptable s'il colore la scène.

Adapter le texte aux choix passés avec `{% if %}` (cuisinier, artificier, repris de justice) permet une narration vivante et de donner du poids aux choix du lecteurs.

## Format (pour la relecture automatique)

- Une ligne vide avant `{% if %}` et après `{% endif %}`, comme autour d'un paragraphe ; aucune à l'intérieur du bloc, ni autour de `{% elif %}` et `{% else %}`. Le moteur retire chaque balise seule sur sa ligne.
- Guillemets français « » ; à l'intérieur d'une réplique, “ ”.
- Italique pour les noms de navires et le latin (_Sainte Bénédicte d'Angers_, _amen_), et pour un mot prononcé avec ironie, avec parcimonie (« Une nuit dans la cale, _capitaine_. »).
