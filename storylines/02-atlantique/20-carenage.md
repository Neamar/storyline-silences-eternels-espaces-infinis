---
trigger:
  # Conditionnel : ne fait pas avancer sl.etape, aiguade suit
  condition: sl.etape == 20 AND sl.carenage
  weight: 2
on_display:
  - r.coque += 15
actions:
  "Rembarquez tout. Nous partons à la marée.":
    text: |
      Personne ne discute. On roule les tonneaux, on démonte les tentes, on éteint les feux. À la marée, la _Sainte Bénédicte_ se relève, et elle répond de nouveau à la barre. Le soir même, la baie n'est plus derrière nous qu'une ligne grise, et les hommes regardent la côte jusqu'à ce que la nuit la prenne.
  "Que dix hommes aillent chasser. Avec des arquebuses et des tonneaux.":
    operations:
      - r.vivres += 10
      - sl.fumees_vues = true
    text: |
      Ils partent à l'aube, Ballu en tête, et reviennent au crépuscule, plus vite qu'ils ne sont partis. Ils rapportent deux bêtes au long cou, comme des chameaux sans bosse, et des oiseaux qui ne volent pas, assommés à coups de bâton.

      Les tonneaux sont vides.

      « Il y a un ruisseau, à une lieue, dit Ballu. On allait remplir. Et puis on a vu les fumées, sur les collines. Trois. Elles ne bougeaient pas. »

      Kerbrat regarde longtemps les collines, sans rien dire.

      Nous rembarquons tout dans la nuit. À la marée du matin, la _Sainte Bénédicte_ se relève, et elle répond de nouveau à la barre. Sur les collines, les fumées sont toujours là.
---

Il faut d'abord vider la cale. Les tonneaux, les caisses du comptoir, les couleuvrines, tout passe à terre par le canot, et s'empile sur le sable sous des voiles tendues. Puis, à la marée haute, nous échouons la _Sainte Bénédicte_ sur la plage, et la mer en se retirant la couche sur le flanc, comme une baleine morte.

Pendant dix jours, les hommes brûlent l'herbe de la carène à la torche, arrachent les planches mangées, en clouent de neuves, et passent le brai. Le soir, ils dorment à terre autour des feux, pour la première fois depuis Nantes. Le vent ne s'arrête jamais.

Le dernier matin, Le Guen revient des dunes, pâle. Il a vu des bêtes, derrière, des troupeaux entiers, qui l'ont regardé passer sans fuir. Et dans le sable, la trace d'un pied nu, deux fois longue comme la sienne. Le vent l'a effacée avant que personne d'autre ne la voie.

Les hommes regardent les dunes. Ils pensent à la viande fraîche. Ils pensent au pied.
