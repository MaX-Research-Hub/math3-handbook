---
title: Riepilogo
source: content/D11-olympiad-combinatorics/08-colouring-tiling/summary.md
source_hash: "aa47c4a4"
translator: agent
reviewed_by: ""
---

- Un ragionamento per colorazione colora le caselle, individua una quantità che ogni tessera aggiunge in modo fisso e confronta il totale con il valore sulla scacchiera. I domino coprono una casella scura e una chiara, quindi la scacchiera mutilata non può essere ricoperta (@ex:tile-mutilated).
- Una colorazione dimostra che una tassellazione non esiste. Per il verso opposto serve una costruzione. La scacchiera privata di una casella scura e di una chiara può sempre essere tassellata, ritagliando un cammino chiuso attraverso tutte le caselle (@thm:tile-gomory).
- La colorazione $(x + y) \bmod k$ mostra che le barre $1 \times k$ tassellano la scacchiera $a \times b$ esattamente quando $k$ divide $a$ oppure $b$ (@thm:tile-bars). Una seconda colorazione lungo le altre diagonali dice dove sta la casella mancante (@ex:tile-monomino).
- I tromini a L tassellano la scacchiera di lato $2^n$ privata di una casella qualsiasi, per induzione sui quattro quarti (@thm:tile-tromino). I tetramini a T spostano di 2 ciascuno l'equilibrio dei colori, quindi una tassellazione ne contiene un numero pari e $8$ divide $mn$ (@prop:tile-t-tetromino).
- Un peso che è 0 su ogni tessera è 0 su ogni scacchiera tassellata (@prop:tile-weights). Il peso complesso $\omega^{x + y}$ trasforma il conteggio dei colori in due somme geometriche. Una scacchiera di passo mezza unità dimostra che un rettangolo tagliato in rettangoli con un lato intero ha un lato intero (@thm:tile-integer-side).
- Una colorazione che ogni mossa modifica in modo noto è un invariante delle mosse. La colorazione $(x + y) \bmod 3$ risolve il solitario dell'IMO 1993 (@prop:tile-solitaire), e due colorazioni insieme escludono un giro chiuso del cavallo su quattro righe (@prop:tile-knight).
- Le tassellazioni a domino della scacchiera a due righe sono contate dai numeri di Fibonacci. Quelle a tre righe soddisfano $T(3, n) = 4 T(3, n - 2) - T(3, n - 4)$, per un secondo conteggio della scacchiera privata di un angolo (@prop:tile-three-by-n). Un programma che riempie una colonna alla volta conta le tassellazioni di una scacchiera qualsiasi (@alg:tile-count), e la formula di Kasteleyn, Temperley e Fisher le dà come prodotto di coseni.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T(m, n)$ | il numero di tassellazioni a domino della scacchiera di $m$ righe e $n$ colonne | @sec:tile-counting |
