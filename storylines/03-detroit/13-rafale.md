---
# À lire avec "Sorrow Calls", d'Abilene, en fond
trigger:
  condition: sl.etape == 12
on_display:
  - sl.etape = 13
  - r.vivres -= 3
  - r.eau -= 3
actions:
  "[Faire mouiller l'ancre de miséricorde]":
    operations:
      - sl.ancre_mouillee = true
  "Laissez-le.":
    operations:
      - r.equipage -= 1
      - r.moral -= 15
      - g.humanite -= 2
      - CHARACTER "Le Guen" "Vieux gabier de Douarnenez, né coiffé. Noyé dans le détroit."
    text: |
      Kerbrat ne discute pas. Le navire reprend de l'erre, s'écarte des rochers, et s'éloigne de Le Guen.

      Il nous voit ne pas venir. Il lâche l'espar d'une main, et lève le bras vers nous. Une lame le couvre. Quand elle passe, il n'y a plus que l'espar.

      À l'avant, Lhuillier n'a pas regardé la mer. Il m'a regardé, moi, tout le temps, et il me regarde encore.
---

Une rafale blanche tombe des montagnes sans prévenir. Elle dévale la pente d'un glacier et frappe la mer en soulevant l'écume comme de la poussière. Le navire se couche. Le plat-bord sous le vent disparaît dans l'eau noire, les vergues craquent, des hommes glissent sur le pont jusqu'aux haubans.

{% if sl.lhuillier_aux_fers %}

Lhuillier est aux poulaines, à l'avant, sous la garde d'un matelot ; on l'y mène deux fois par jour, avec ses fers aux chevilles. Il en sort à quatre pattes, cul nu, en se tenant au beaupré.

{% else %}

Lhuillier est aux poulaines, à l'avant. Il en sort à quatre pattes, cul nu, en se tenant au beaupré.

{% endif %}

Puis le navire se redresse, d'un coup, et le cri part de la hune :

« Un homme à la mer ! »

C'est Le Guen. La rafale l'a arraché de la vergue. Il a refait surface à trente brasses, accroché à un espar brisé, et le vent l'emporte vers la passe.

{% if s.atlantique.coiffe_jetee %}

« Sa coiffe l'aurait gardé », dit quelqu'un derrière moi. Personne ne lui répond, mais plusieurs regardent de mon côté.

{% else %}

Le sachet de sa coiffe est toujours noué à son cou. Il n'est pas tombé, à proprement parler : la vergue a plongé dans la mer, et Le Guen avec elle.

{% endif %}

Le navire dérive vers les rochers, et avec lui notre chance de rejoindre Le Guen.

Kerbrat est déjà près de moi.

« L'ancre de miséricorde, capitaine ? »

C'est la plus grosse du bord, celle qu'on ne mouille qu'en dernier recours. Si elle ne tient pas, rien ne tiendra. Si on la perd, rien ne nous sauvera.

Les cris de Le Guen nous parviennent entre deux vagues. Tout l'équipage me regarde.
