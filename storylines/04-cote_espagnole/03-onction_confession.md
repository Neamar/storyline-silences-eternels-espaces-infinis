---
trigger:
  # Deuxième reniement, si le capitaine a veillé au lieu de pousser ou d'accuser
  condition: sl.onction == 2
  weight: 202
actions:
  "[M'agenouiller près de lui, et l'écouter]":
    operations:
      - sl.confession_entendue = true
    text: |
      Je m'agenouille. Il faut approcher l'oreille de sa bouche ; son haleine sent la viande gâtée.

      « J'ai mis ma croix, capitaine. Sur le papier de l'Avocat. Il passait dans les hamacs, la nuit, avec son écritoire et le rôle d'équipage. »

      « Qu'est-ce qu'il demandait ? »

      « Il disait qu'un jour, on demanderait des comptes au capitaine. Sur ce que vous avez fait ici, et sur ce que vous avez fait avant. Il a dit qu'il savait des choses. Ce jour-là, il voulait savoir qui lèverait la main. »

      Il tousse.

      « Il écrivait nos lettres pour rien, l'Avocat. On pouvait pas lui dire non. »

      {% if s.crises.liste_vue %}

      Je revois la feuille que Petit-Louis m'a apportée. Je croyais compter des mutins, pas des jurés.

      {% else %}

      Une liste. Vernier fait le tour des hamacs avec les noms de mes hommes sur une feuille, et il compte. Je n'en savais rien.

      {% endif %}

      « Vous me pardonnez, capitaine ? »

      Je n'ai pas le droit de le dire. Je le dis quand même.

      De l'autre côté du hamac, frère Côme s'est endormi sur son tonneau, le bréviaire ouvert sur les genoux. Il a le visage d'un homme qu'on vient de décharger d'un fardeau.

      {{ sl.mourant }} s'éteint à l'aube.
  "Un prêtre ne se décharge pas sur un laïc !":
    operations:
      - r.moral -= 10
      - g.influence_vernier += 1
    text: |
      Côme se lève si brusquement que le tonneau roule sur le plancher.

      « Vous me faites la leçon, capitaine ? À moi ? Sur les sacrements ? »

      Il remonte l'échelle sans se retourner.

      {{ sl.mourant }} attend, les yeux sur l'écoutille. Puis il se met à parler tout seul, à voix basse, à quelqu'un qui n'est pas là. Dans les hamacs, les hommes ne dorment pas. Ils écoutent.

      {{ sl.mourant }} s'éteint à l'aube. Le lendemain, tout le navire le sait : le capitaine a chassé le prêtre du chevet d'un mourant.
  "Mon frère… Pourquoi pas vous ?":
    operations:
      - sl.onction = 3
    text: |
      Je l'ai dit doucement, sans reproche.

      Côme ouvre la bouche.

      « Je suis prêtre, capitaine. Je le jure devant Dieu. »

      Il regarde ses mains, puis le mourant, puis moi.

      Sur l'échelle, un pas descend.
---

La nuit avance. La lampe fume ; personne ne pense à moucher la mèche.

Frère Côme prie à mi-voix, les yeux fermés, en égrenant son chapelet. Je reconnais les mots, sans suivre. De temps en temps, il s'arrête, et regarde {{ sl.mourant }}, comme pour s'assurer qu'il respire encore.

Vers le milieu de la nuit, le mourant ouvre les yeux. Il cherche Côme du regard, et le trouve.

« Je veux me confesser, mon frère. Avant. »

Côme pâlit. Il ferme son chapelet dans son poing.

« En nécessité, un chrétien peut se confesser à un autre chrétien. Saint Thomas l'enseigne. Ce n'est pas le sacrement, mais Dieu entend. »

Il ne parle pas au mourant. C'est moi qu'il regarde.

« Il peut se confesser à vous, capitaine. C'est permis. »
