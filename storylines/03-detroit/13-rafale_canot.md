---
trigger:
  # Suite directe de rafale, si le capitaine descend dans le canot. Le canot tire sur bâbord (atlantique/cauchemar) : il faut ramer plus fort à bâbord.
  condition: sl.capitaine_au_canot
  weight: 202
actions:
  "Plus fort à tribord !":
    operations:
      - sl.mauvais_bord = true
      - r.coque -= 10
    text: |
      Les hommes de tribord pèsent sur leurs avirons. Le canot tourne encore, plus vite, et revient presque face au navire. Le temps de comprendre, de crier l'inverse, nous avons perdu vingt brasses.

      À bord, le câble de l'ancre se tend à craquer. Le navire chasse vers les rochers.
  "Plus fort à bâbord !":
    text: |
      Les hommes de bâbord pèsent sur leurs avirons, et le canot se redresse, file droit dans la lame. Mes mains se souviennent avant moi.
---

Je saute dans le canot. Tanguy est déjà au banc, le nez encore de travers depuis les poings de Ballu ; deux autres le suivent. Je prends l'aviron de queue. On largue.

Le froid de l'eau monte à travers le bois. Les lames sont courtes et dures, la neige me fouette le visage. Derrière moi, l'aussière se déroule depuis le bord, notre seul lien avec le galion, et quelque part, des voix.

La dernière fois que je me suis assis à cette place, il y avait une femme qui écopait avec ses mains, et des voix, derrière, qui criaient mon nom.

Le canot s'écarte du bord. Il ne va pas droit. Il ne va jamais droit.

« Capitaine ? » crie Tanguy.
