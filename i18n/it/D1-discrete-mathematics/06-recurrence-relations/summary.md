---
title: Riepilogo
source: content/D1-discrete-mathematics/06-recurrence-relations/summary.md
source_hash: "f1bb8c98"
translator: agent
reviewed_by: ""
---

- Molti conteggi obbediscono a una ricorrenza: si taglia un oggetto di dimensione $n$ in un oggetto più piccolo e una parte piccola. Le torri di Hanoi richiedono $T_n = 2T_{n-1} + 1 = 2^n - 1$ mosse (@prop:hanoi-moves), $n$ rette in posizione generale determinano $L_n = L_{n-1} + n = 1 + n(n+1)/2$ regioni (@prop:lines-regions) e il numero di ricoprimenti di una striscia $1 \times n$ con quadrati e domino è $F_{n+1}$ (@prop:rec-square-domino).
- Una ricorrenza lineare di ordine $k$ a coefficienti costanti esprime $a_n$ come $c_1 a_{n-1} + \dots + c_k a_{n-k} + f(n)$ (@def:linear-recurrence). I suoi primi $k$ termini fissano la soluzione e per $f = 0$ somme e multipli di soluzioni sono soluzioni (@prop:rec-solutions).
- Il polinomio caratteristico è $x^k - c_1 x^{k-1} - \dots - c_k$ (@def:recurrence-characteristic-polynomial) e $r^n$ è una soluzione esattamente quando $r$ è una radice (@prop:rec-geometric-solution). Con $k$ radici distinte le soluzioni sono $b_1 r_1^n + \dots + b_k r_k^n$ (@thm:distinct-roots-solution); le radici possono essere complesse.
- Una radice $r$ di molteplicità $m$ contribuisce con $q(n) r^n$, dove $q$ è un polinomio di grado inferiore a $m$ (@thm:repeated-roots-solution). La dimostrazione stacca una radice alla volta con $(\Delta_r a)_n = a_{n+1} - r a_n$ (@lem:rec-peel, @lem:rec-step).
- Con un termine aggiuntivo $f(n)$, ogni soluzione è una soluzione particolare più una soluzione omogenea (@thm:inhomogeneous-solution). Per $f(n) = Q(n) s^n$ si prova con $n^m q(n) s^n$, dove $m$ è la molteplicità di $s$ come radice (@prop:rec-particular). I valori iniziali si impongono per ultimi.
- Il rapporto aureo $\phi = (1 + \sqrt{5})/2$ e $\psi = (1 - \sqrt{5})/2$ sono le radici di $x^2 - x - 1$ (@def:golden-ratio). La formula di Binet dice $F_n = (\phi^n - \psi^n)/\sqrt{5}$ (@thm:binet), quindi $F_n$ è l'intero più vicino a $\phi^n/\sqrt{5}$ e $F_{n+1}/F_n - \phi = \psi^n / F_n$.
- Il raddoppio veloce calcola $F_n$ in circa $\log_2 n$ passi a partire da $F_{2k} = F_k(2F_{k+1} - F_k)$ e $F_{2k+1} = F_k^2 + F_{k+1}^2$ (@prop:rec-doubling, @alg:fast-doubling). La formula di Binet in `float64` sbaglia per la prima volta a $n = 76$.
- Alcune regole non lineari diventano lineari dopo un cambiamento della successione, come $b_n = \log a_n$ oppure $b_n = 1/a_n$, oppure dell'indice, come $n = 2^j$ per divide et impera. Una congettura basata sui primi termini richiede una dimostrazione (@pit:rec-guess).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\phi$ | il rapporto aureo $(1 + \sqrt{5})/2$ | @sec:binet |
| $\psi$ | l'altra radice $(1 - \sqrt{5})/2$ di $x^2 - x - 1$ | @sec:binet |
