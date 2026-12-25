---
title: Le torri di Hanoi
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/04-pzr-towers.md
source_hash: "59f65a99"
translator: agent
reviewed_by: ""
---

Il rompicapo ha 3 pioli, A, B e C. Sul piolo A ci sono alcuni dischi di grandezza diversa, con il più grande in basso. Sposta tutti i dischi sul piolo C. Ci sono due regole:

1. Si sposta un disco alla volta, da un piolo all'altro.
2. Non si mette mai un disco più grande sopra uno più piccolo.

Con 1 disco basta 1 mossa. Con 2 dischi, servono 3 mosse, come nella @fig:pzr-two.

::: figure fig:pzr-two {fig=s8-pzr-two width=0.85}
Due dischi vanno dal piolo A al piolo C in 3 mosse.
:::

Con 3 dischi, usa le mosse dei 2 dischi. Sposta i 2 dischi in alto sul piolo B: 3 mosse. Sposta il disco grande sul piolo C: 1 mossa. Sposta i 2 dischi da B sopra il disco grande: 3 mosse. Sono $3 + 1 + 3 = 7$ mosse, come nella @fig:pzr-three.

::: figure fig:pzr-three {fig=s8-pzr-three width=0.85}
Tre dischi: i 2 in alto vanno sul piolo B, il disco grande va sul piolo C, e i 2 dischi tornano sopra il grande.
:::

Per ogni disco in più si fa nello stesso modo. Sposta i dischi che gli stanno sopra, poi il disco nuovo, poi di nuovo quelli che gli stavano sopra. Quindi il numero di mosse raddoppia e cresce di 1.

| Dischi | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Spostamenti | 1 | 3 | 7 | 15 | 31 | 63 |

::: proposition prop:pzr-moves (Le mosse delle torri)
La regola del passo è «raddoppia e aggiungi 1». Aggiungi 1 a ogni numero di mosse: ottieni 2, 4, 8, 16, 32 e 64, dove ogni numero è il doppio del precedente. Quindi con $n$ dischi le mosse sono $2 \times 2 \times \dots \times 2 - 1$, con $n$ fattori uguali a 2.
:::

::: example ex:pzr-ten (Dieci dischi)
Con 10 dischi, moltiplica dieci 2 tra loro: $2 \times 2 \times \dots \times 2 = 1024$. Per il rompicapo servono $1024 - 1 = 1023$ mosse.
:::

::: pitfall pit:pzr-add-two (Le mosse non crescono con lo stesso salto)
Lan vede 1 e 3, e per 3 dischi prevede 5, con un salto di 2 ogni volta. Ma i salti sono 2, 4, 8, 16: raddoppiano. Usa la regola «raddoppia e aggiungi 1», non «aggiungi 2».
:::

::: check chk:pzr-towers
1. Quante mosse servono con 7 dischi?
2. Con 4 dischi, quante volte si muove il disco più grande?
3. Con 3 dischi, il disco più piccolo si muove alle mosse 1, 3, 5 e 7. Con 4 dischi, a quali mosse si muove il disco più piccolo?
:::
