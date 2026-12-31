---
title: Esercizi
source: content/D1-discrete-mathematics/06-recurrence-relations/exercises.md
source_hash: "3e732e47"
translator: agent
reviewed_by: ""
---

::: exercise exr:rec-solve-distinct {level=1}
Risolvi ciascuna ricorrenza per $n \ge 2$ con i valori iniziali dati, e verifica la tua formula per $a_2$ e $a_3$.

1. $a_n = 5a_{n-1} - 6a_{n-2}$, con $a_0 = 1$ e $a_1 = 4$.
2. $a_n = a_{n-1} + 2a_{n-2}$, con $a_0 = 2$ e $a_1 = 1$.
3. $a_n = 9a_{n-2}$, con $a_0 = 0$ e $a_1 = 6$.
:::

::: exercise exr:rec-characteristic {level=1}
Scrivi il polinomio caratteristico di ciascuna ricorrenza, trova le sue radici con le rispettive molteplicità, e scrivi la forma di tutte le soluzioni che il @thm:repeated-roots-solution fornisce.

1. $a_n = 2a_{n-1} + 3a_{n-2}$.
2. $a_n = 6a_{n-1} - 11a_{n-2} + 6a_{n-3}$. (Suggerimento: 1 è una radice.)
3. $a_n = 2a_{n-1} - a_{n-2}$.
4. $a_n = a_{n-1} + a_{n-2} - a_{n-3}$.
:::

::: exercise exr:rec-first-order {level=1}
Risolvi ciascuna ricorrenza per $n \ge 1$ mediante il @thm:inhomogeneous-solution, e verifica i primi tre termini.

1. $a_n = 3a_{n-1} + 2$, con $a_0 = 0$.
2. $a_n = a_{n-1} + 2n - 1$, con $a_0 = 0$.
3. $a_n = -a_{n-1} + 4$, con $a_0 = 1$.
:::

::: exercise exr:rec-hanoi-count {level=1}
Numera i dischi della torre di Hanoi $1, \dots, n$ dal più piccolo al più grande, e segui la soluzione della @prop:hanoi-moves.

1. Dimostra che il disco $n$ si muove una volta e il disco $n - 1$ si muove due volte. Quante volte si muove il disco $j$? Verifica che i conteggi diano $2^n - 1$.
2. Quante mosse richiede la soluzione per 10 dischi, e quante volte si muove il disco più piccolo?
3. In quali mosse si muove il disco più piccolo? Confronta con la @fig:rec-hanoi.
:::

::: exercise exr:rec-domino-strip {level=2}
Sia $d_n$ il numero di ricoprimenti a domino di una striscia di $2 \times n$ celle, come nella @fig:rec-dominoes, con $d_0 = 1$.

1. Dimostra che $d_n = d_{n-1} + d_{n-2}$ per $n \ge 2$, e deduci che $d_n = F_{n+1}$. (Guarda le celle della prima colonna.)
2. Trova una biiezione tra i ricoprimenti a domino della striscia $2 \times n$ e i ricoprimenti della striscia $1 \times n$ con quadrati e domino della @prop:rec-square-domino.
:::

::: exercise exr:rec-no-adjacent-ones {level=2}
Sia $w_n$ il numero di [[word|parole]] di lunghezza $n$ su $\{0, 1\}$ senza due 1 consecutivi. Per esempio $w_3 = 5$: 000, 001, 010, 100 e 101.

1. Dimostra che $w_n = w_{n-1} + w_{n-2}$ per $n \ge 2$, e che $w_n = F_{n+2}$.
2. Deduci il numero di sottoinsiemi di $[n]$ che non contengono due numeri consecutivi. Quanti sottoinsiemi di $[10]$ sono di questo tipo?
3. Trova il numero di parole di lunghezza $n$ su $\{0, 1, 2\}$ in cui non ci sono due lettere non nulle vicine, impostando e risolvendo una ricorrenza.
:::

::: exercise exr:rec-hanoi-adjacent {level=2}
In una variante della torre di Hanoi, i pioli sono disposti in fila. Un disco può muoversi solo tra pioli vicini: dal piolo 1 al piolo 2, dal piolo 2 al piolo 3, o al contrario. La torre deve passare dal piolo 1 al piolo 3.

1. Dimostra che il numero minimo di mosse $a_n$ soddisfa $a_n = 3a_{n-1} + 2$, con $a_0 = 0$.
2. Risolvi la ricorrenza.
3. Dimostra che questa soluzione attraversa ogni configurazione degli $n$ dischi sui tre pioli in cui nessun disco sta sopra un disco più piccolo. (Esistono $3^n$ configurazioni di questo tipo.)
:::

::: exercise exr:rec-inhomogeneous {level=2}
Usa la @prop:rec-particular per trovare una soluzione particolare, e poi risolvi ciascuna ricorrenza per $n \ge 1$.

1. $a_n = 2a_{n-1} + n$, con $a_0 = 0$.
2. $a_n = 2a_{n-1} + 2^n$, con $a_0 = 1$.
3. $a_n = 4a_{n-1} - 4a_{n-2} + 2^n$, per $n \ge 2$, con $a_0 = a_1 = 0$.
:::

::: exercise exr:rec-divide-conquer {level=2}
Un algoritmo moltiplica due numeri di $n$ cifre mediante tre moltiplicazioni di numeri di $n/2$ cifre, e alcune addizioni. Sia $K(n)$ il numero di passi, per $n$ potenza di 2, con
$$ K(n) = 3K(n/2) + n , \qquad K(1) = 1 . $$
Poni $n = 2^j$ e risolvi la ricorrenza per $k_j = K(2^j)$. Scrivi la risposta in termini di $n$, con $3^j = n^{\log_2 3}$, e confrontala con gli $n^2$ passi della moltiplicazione in colonna.
:::

::: exercise exr:rec-fibonacci-compute {level=2 compute=true}
Scrivi un programma che calcoli $F_n$ in tre modi: con il ciclo dell'@alg:fib-iter usando interi a 64 bit, con l'@alg:fast-doubling usando interi grandi, e con la @prop:rec-fib-nearest in virgola mobile a doppia precisione.

1. Trova il più piccolo $n$ per cui il valore in virgola mobile è sbagliato, e il più piccolo $n$ per cui il ciclo a 64 bit va in *overflow*.
2. Confronta i tempi di esecuzione del ciclo con interi grandi e del raddoppio veloce per $n = 10^4$, $10^5$ e $10^6$.
3. Verifica l'identità di Cassini $F_{n+1} F_{n-1} - F_n^2 = (-1)^n$ per $n \le 1000$.
:::

::: exercise exr:rec-binet-lean {level=2 lean=true}
In Lean con Mathlib, `Real.goldenRatio` è $\phi$ e `Real.goldenConj` è $\psi$; i simboli `φ` e `ψ` funzionano dopo `open scoped goldenRatio`. Il teorema `Real.goldenRatio_sq` dice `φ ^ 2 = φ + 1`, e `Real.coe_fib_eq` dice che per ogni `n : ℕ`, `(Nat.fib n : ℝ) = (φ ^ n - ψ ^ n) / √5`.

1. Enuncia il @thm:binet per $n = 10$ in Lean, e dimostralo da `Real.coe_fib_eq`.
2. Dimostra `φ ^ 3 = 2 * φ + 1` da `Real.goldenRatio_sq` con `ring` o `linear_combination`.
3. Usa `Nat.fib_add_two` per dimostrare `Nat.fib 12 = 144` passo per passo, e confronta con `decide`.
:::

::: lean exr:rec-binet-lean
:::

::: exercise exr:rec-repeated-root {level=3}
1. Risolvi $a_n = 4a_{n-1} - 4a_{n-2}$ con $a_0 = 1$ e $a_1 = 4$.
2. Sia $s_n = 0^2 + 1^2 + \dots + n^2$. Dimostra che $(s_n)$ soddisfa il polinomio $(x - 1)^4$, nel senso della Sezione 3. Deduci che $s_n$ è un polinomio in $n$ di grado al più 3, e trovailo da $s_0, s_1, s_2, s_3$.
3. Dimostra più in generale che $n^j r^n$ soddisfa $(x - r)^m$ ogni volta che $j < m$, senza il @thm:repeated-roots-solution: usa il @lem:rec-peel e il @lem:rec-step.
:::

::: exercise exr:rec-binet-identities {level=3}
Usa il @thm:binet e l'@eq:rec-phi-facts per dimostrare, per ogni $n \ge 1$:

1. L'identità di Cassini $F_{n+1} F_{n-1} - F_n^2 = (-1)^n$.
2. $F_n^2 + F_{n+1}^2 = F_{2n+1}$.
3. Sia $L_n = \phi^n + \psi^n$. Dimostra che $L_0 = 2$, $L_1 = 1$ e $L_n = L_{n-1} + L_{n-2}$, quindi ogni $L_n$ è un intero. Questi sono i numeri di Lucas. Poi dimostra che $L_n = F_{n-1} + F_{n+1}$ e $F_{2n} = F_n L_n$.
:::

::: exercise exr:rec-fibonacci-gcd {level=3}
1. Dimostra che $\gcd(F_n, F_{n+1}) = 1$ per ogni $n \ge 0$.
2. Usa la @prop:rec-doubling per dimostrare che $F_m$ divide $F_{km}$ per tutti $k, m \ge 1$.
3. Dimostra che $\gcd(F_m, F_n) = F_{\gcd(m, n)}$. (Suggerimento: dimostra che $\gcd(F_{m+n}, F_m) = \gcd(F_n, F_m)$, e segui i passi dell'algoritmo di Euclide su $m$ e $n$.)
:::

::: exercise exr:rec-regions-space {level=3}
1. Disegna $n$ circonferenze nel piano in modo che due qualsiasi si taglino in due punti e non ce ne siano tre passanti per uno stesso punto. Imposta una ricorrenza per il numero di regioni, e dimostra che è $n^2 - n + 2$ per $n \ge 1$.
2. Alcuni piani nello spazio sono in posizione generale quando tre qualsiasi si incontrano in un solo punto, non ce ne sono quattro passanti per uno stesso punto e non ce ne sono due paralleli. Dimostra che $n$ piani di questo tipo dividono lo spazio in $P_n = P_{n-1} + L_{n-1}$ regioni, dove $L_{n-1}$ è il conteggio della @prop:lines-regions. Deduci $P_n = \frac{n^3 + 5n + 6}{6}$.
:::

::: exercise exr:rec-squaring-lucas {level=3}
Sia $a_0 = 3$ e $a_{n+1} = a_n^2 - 2$.

1. Calcola $a_1$, $a_2$ e $a_3$.
2. Sia $x = \phi^2$. Dimostra che $x + 1/x = 3$, e dimostra per induzione che $a_n = x^{2^n} + x^{-2^n}$.
3. Deduci che $a_n = L_{2^{n+1}}$, con i numeri di Lucas dell'@exr:rec-binet-identities, e dimostra che $a_n$ è l'intero più vicino a $\phi^{2^{n+1}}$.
:::

::: exercise exr:rec-pisano {level=4 source=wall1960}
Sia $m \ge 2$. Questo esercizio studia i resti dei numeri di Fibonacci nella divisione per $m$, come fece D. D. Wall nel 1960 [@wall1960].

1. Dimostra che le coppie $(F_n \bmod m, F_{n+1} \bmod m)$ per $n \ge 0$ assumono al più $m^2$ valori, quindi due di esse sono uguali. Usa la regola a ritroso, $F_{n-1} = F_{n+1} - F_n$, per dimostrare che la successione $(F_n \bmod m)$ è periodica fin dall'inizio: esiste un $p \ge 1$ tale che $F_{n+p} \equiv F_n \pmod m$ per ogni $n$. Sia $\pi(m)$ il più piccolo di tali $p$.
2. Dimostra che $\pi(2) = 3$ e $\pi(5) = 20$.
3. Dimostra che $\pi(10)$ è il minimo comune multiplo di $\pi(2)$ e $\pi(5)$, e deduci che $\pi(10) = 60$. Quindi le ultime cifre dei numeri di Fibonacci si ripetono con periodo 60.
4. Dimostra che $F_{\pi(m)} \equiv 0$ e $F_{\pi(m)+1} \equiv 1 \pmod m$, e che $\pi(m) \le m^2$.
:::

## Parliamone

- In ciascun problema della Sezione 1 abbiamo spezzato un oggetto di grandezza $n$ in un oggetto più piccolo e una parte piccola. Scegli un problema di conteggio del Capitolo 1 o 2 e trova con un compagno un taglio di questo tipo.
- La formula di Binet contiene radici quadrate di 5, e il suo valore è sempre un intero. Discuti perché non si tratta di una contraddizione, e che ruolo svolge $\psi^n$ nella formula.
- I teoremi delle Sezioni 2 e 3 riducono una questione su successioni infinite a una questione su un polinomio di grado $k$. Discuti quale parte del lavoro resta difficile in pratica.
- Quando una formula per $F_n$ è più utile di un programma veloce, e quando vale il contrario? Usa il risultato del programma Go nella Sezione 5.
- Una congettura basata sui primi termini può essere sbagliata, come nel @pit:rec-guess. Discuti che cosa ti induce a fidarti di una congettura e che cosa ti spinge a dimostrarla.
