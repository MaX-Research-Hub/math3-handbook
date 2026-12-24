---
title: Riepilogo
source: content/S20-sequences-and-series/07-recursion-fibonacci/summary.md
source_hash: "112cc8ca"
translator: agent
reviewed_by: ""
---

1. Una regola ricorsiva dà il primo termine di una successione e un passo che calcola ogni termine a partire dai termini precedenti. Una formula esplicita dà il termine $a_n$ direttamente da $n$.
2. Due successioni con lo stesso primo termine e la stessa regola di passo sono uguali (@prop:rcs-same-start). Quindi per dimostrare una formula esplicita, controlla il primo termine e che la formula segua la regola.
3. Il rompicapo delle torri di Hanoi richiede $M_n = 2^n - 1$ mosse, dalla regola $M_{n+1} = 2M_n + 1$.
4. La regola $a_{n+1} = ra_n + c$ con $r \ne 1$ ha il punto fisso $p = \frac{c}{1 - r}$, e $a_n = p + r^{n-1}(a_1 - p)$.
5. La successione di Fibonacci ha $F_1 = F_2 = 1$ e $F_{n+2} = F_{n+1} + F_n$. Inizia con 1, 1, 2, 3, 5, 8, 13, 21, 34, 55. Una regola che guarda due passi indietro richiede due primi termini.
6. Leonardo Pisano pose il problema dei conigli nel *Liber abaci* del 1202. Studiosi indiani avevano già trovato gli stessi numeri, contando i ritmi di sillabe brevi e lunghe.
7. Il numero di modi per salire $n$ gradini con passi da 1 e da 2, o per rivestire una striscia di lunghezza $n$ con quadrati e domino, è $F_{n+1}$. Per trovare un conteggio del genere, guarda il primo passo o la prima tessera.
8. Le somme telescopiche danno $F_1 + \dots + F_n = F_{n+2} - 1$ e $F_1^2 + \dots + F_n^2 = F_n F_{n+1}$. Un numero di Fibonacci ogni tre è pari.
9. L'identità di Cassini $F_{n+1}F_{n-1} - F_n^2 = (-1)^n$ spiega l'enigma del quadrato di lato 64 e del rettangolo di area 65. Il Capitolo 8 la dimostra.
10. I rapporti $F_{n+1} / F_n$ si stabilizzano vicino alla sezione aurea $\phi = \frac{1 + \sqrt5}{2} \approx 1.618$, la soluzione positiva di $x^2 = x + 1$. Sono a turno sopra e sotto $\phi$.
11. La formula di Binet è $F_n = \frac{\phi^n - \psi^n}{\sqrt5}$ con $\psi = \frac{1 - \sqrt5}{2}$. Quindi $F_n$ è il numero intero più vicino a $\frac{\phi^n}{\sqrt5}$.
