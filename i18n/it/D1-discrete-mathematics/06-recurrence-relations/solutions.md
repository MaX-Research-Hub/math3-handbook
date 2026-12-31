---
title: Soluzioni
source: content/D1-discrete-mathematics/06-recurrence-relations/solutions.md
source_hash: "c917853c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rec-first-examples
1. $2^{10} - 1 = 1023$ mosse.
2. In entrambi i casi 6 regioni, una in meno delle 7 di tre rette in posizione generale. Due rette parallele formano 3 strisce, e la terza retta le attraversa tutte e tre. Tre rette per un punto formano 6 angoli attorno a esso.
3. $1 + 1 + 1 + 1$, $1 + 1 + 2$, $1 + 2 + 1$, $2 + 1 + 1$ e $2 + 2$.
:::

::: answer chk:rec-distinct
1. $x^2 - 7x + 12 = (x - 3)(x - 4)$, con radici 3 e 4.
2. $a_n = b_1 3^n + b_2 4^n$ con $b_1 + b_2 = 2$ e $3b_1 + 4b_2 = 7$, quindi $b_1 = b_2 = 1$ e $a_n = 3^n + 4^n$.
3. Il polinomio caratteristico è $x^2 - 4$, quindi $r = 2$ e $r = -2$.
:::

::: answer chk:rec-repeated
1. $a_n = (b_1 + b_2 n) 2^n$ con $b_1 = 0$ e $2b_2 = 2$, quindi $a_n = n 2^n$.
2. $a_n = b_1 + b_2 n + b_3 (-2)^n$.
3. No. La radice 2 ha molteplicità 2, quindi il polinomio davanti a $2^n$ deve avere grado al più 1. Direttamente: $n^2 - 2(n-1)^2 + (n-2)^2 = 2$, quindi $a_n - 4a_{n-1} + 4a_{n-2} = 2 \cdot 2^n \ne 0$.
:::

::: answer chk:rec-inhomogeneous
1. Il termine aggiuntivo è $3 = 3 \cdot 1^n$ e 1 non è radice di $x - 5$. Quindi una costante $c$ funziona: $c = 5c + 3$ dà $c = -\frac34$.
2. Il termine aggiuntivo è $n^2 \cdot 1^n$ e 1 è radice di $x - 1$ con $m = 1$. Quindi la forma è $n(\alpha n^2 + \beta n + \gamma)$. Con un polinomio $u$ di grado 2, $u_n - u_{n-1}$ ha grado al più 1 (@lem:rec-step), quindi non può essere $n^2$.
3. Una soluzione particolare costante $c = 2c + 3$ dà $c = -3$. Allora $a_n = b 2^n - 3$ e $a_0 = 1$ dà $b = 4$: $a_n = 2^{n+2} - 3$.
:::

::: answer chk:rec-binet
1. $\phi^3 = \phi^2 + \phi = 2\phi + 1$ e $\phi^4 = 2\phi^2 + \phi = 3\phi + 2$.
2. $122.99 / \sqrt{5} \approx 55.004$, quindi $F_{10} = 55$.
3. $F_{10} = 5(16 - 5) = 55$, $F_{11} = 25 + 64 = 89$, $F_{20} = 55(178 - 55) = 6765$ e $F_{21} = 55^2 + 89^2 = 10946$.
:::

::: answer chk:rec-nonlinear
1. Con $b_n = \log_2 a_n$, si ha $b_{n+1} = 3b_n$ e $b_0 = 1$, quindi $a_n = 2^{3^n}$.
2. $b_{n+1} = b_n + 2$ e $b_0 = 1$, quindi $b_n = 2n + 1$ e $a_n = \frac{1}{2n+1}$.
3. Con $m_j = M(2^j)$, si ha $m_j = 2m_{j-1} + 1$ e $m_0 = 0$, quindi $m_j = 2^j - 1$ e $M(n) = n - 1$.
:::

## Esercizi

::: solution exr:rec-solve-distinct
1. Le radici di $x^2 - 5x + 6$ sono 2 e 3. Da $b_1 + b_2 = 1$ e $2b_1 + 3b_2 = 4$ ottieni $b_2 = 2$ e $b_1 = -1$, quindi $a_n = 2 \cdot 3^n - 2^n$. Verifica: $a_2 = 20 - 6 = 14 = 18 - 4$ e $a_3 = 70 - 24 = 46 = 54 - 8$.
2. Le radici di $x^2 - x - 2$ sono 2 e $-1$. Da $b_1 + b_2 = 2$ e $2b_1 - b_2 = 1$ ottieni $b_1 = b_2 = 1$, quindi $a_n = 2^n + (-1)^n$. Verifica: $a_2 = 1 + 4 = 5$ e $a_3 = 5 + 2 = 7 = 8 - 1$.
3. Le radici di $x^2 - 9$ sono 3 e $-3$. Da $b_1 + b_2 = 0$ e $3b_1 - 3b_2 = 6$ ottieni $b_1 = 1$ e $b_2 = -1$, quindi $a_n = 3^n - (-3)^n$, che vale 0 per $n$ pari e $2 \cdot 3^n$ per $n$ dispari. Verifica: $a_2 = 0$ e $a_3 = 54 = 9 \cdot 6$.
:::

::: solution exr:rec-characteristic
1. $x^2 - 2x - 3 = (x - 3)(x + 1)$, con radici semplici 3 e $-1$. Le soluzioni sono $b_1 3^n + b_2 (-1)^n$.
2. $x^3 - 6x^2 + 11x - 6 = (x - 1)(x - 2)(x - 3)$, con tre radici semplici. Le soluzioni sono $b_1 + b_2 2^n + b_3 3^n$.
3. $x^2 - 2x + 1 = (x - 1)^2$, con la radice 1 di molteplicità 2. Le soluzioni sono $b_1 + b_2 n$: le progressioni aritmetiche.
4. $x^3 - x^2 - x + 1 = (x - 1)^2 (x + 1)$. Le soluzioni sono $b_1 + b_2 n + b_3 (-1)^n$.
:::

::: solution exr:rec-first-order
1. Una costante $c = 3c + 2$ dà $c = -1$, quindi $a_n = b 3^n - 1$, e $a_0 = 0$ dà $a_n = 3^n - 1$. I termini sono 0, 2, 8.
2. Il termine aggiuntivo $2n - 1$ è un polinomio di grado 1 moltiplicato per $1^n$, e 1 è una radice di $x - 1$, quindi proviamo con $n(\alpha n + \beta)$. La regola richiede $\alpha(2n - 1) + \beta = 2n - 1$, quindi $\alpha = 1$ e $\beta = 0$. Con $a_0 = 0$, si ha $a_n = n^2$. I termini sono 0, 1, 4: la somma dei primi $n$ numeri dispari è $n^2$.
3. Una costante $c = -c + 4$ dà $c = 2$, quindi $a_n = 2 + b(-1)^n$, e $a_0 = 1$ dà $b = -1$: $a_n = 2 - (-1)^n$. I termini sono 1, 3, 1.
:::

::: solution exr:rec-hanoi-count
1. Nella soluzione, il disco $n$ si muove una volta, al centro. Ogni altra mossa appartiene a una delle due soluzioni per gli $n - 1$ dischi superiori. Quindi se $c_j(n)$ è il numero di mosse del disco $j$, si ha $c_n(n) = 1$ e $c_j(n) = 2 c_j(n-1)$ per $j < n$. Questo dà $c_j(n) = 2^{n-j}$, e $2^{n-1} + 2^{n-2} + \dots + 1 = 2^n - 1$.
2. $2^{10} - 1 = 1023$ mosse, di cui $2^9 = 512$ muovono il disco più piccolo.
3. Nelle mosse dispari 1, 3, 5 e così via. La dimostrazione è per induzione su $n$. Il primo blocco di $2^{n-1} - 1$ mosse ha il disco più piccolo nelle sue mosse dispari. La mossa $2^{n-1}$ è il disco più grande, una mossa pari per $n \ge 2$. Il secondo blocco è spostato di $2^{n-1}$, un numero pari. Nella @fig:rec-hanoi il disco più piccolo si muove nelle mosse 1, 3, 5 e 7.
:::

::: solution exr:rec-domino-strip
1. La cella superiore della prima colonna appartiene a un domino verticale o a uno orizzontale. Se il domino è verticale, riempie la prima colonna, e il resto è un ricoprimento della striscia $2 \times (n-1)$. Se è orizzontale, riempie la parte superiore delle prime due colonne, e la cella inferiore della prima colonna deve allora appartenere a un domino orizzontale sotto di esso. Questi due domino riempiono le prime due colonne, e il resto è un ricoprimento della striscia $2 \times (n-2)$. Quindi $d_n = d_{n-1} + d_{n-2}$, con $d_0 = 1 = F_1$ e $d_1 = 1 = F_2$, e $d_n = F_{n+1}$ per induzione forte.
2. Leggi il ricoprimento da sinistra a destra. Sostituisci ogni domino verticale con un quadrato, e ogni coppia di domino orizzontali uno sopra l'altro con un domino. Per la parte 1, questa è una biiezione tra i due tipi di ricoprimento, poiché entrambi sono costruiti nello stesso modo a partire dal primo pezzo.
:::

::: solution exr:rec-no-adjacent-ones
1. Considera una parola di lunghezza $n \ge 2$ senza due 1 consecutivi. Se termina con 0, prima dello 0 c'è una qualsiasi parola buona di lunghezza $n - 1$. Se termina con 1, allora termina con 01, e prima di 01 c'è una qualsiasi parola buona di lunghezza $n - 2$. Quindi $w_n = w_{n-1} + w_{n-2}$. Poiché $w_0 = 1 = F_2$ e $w_1 = 2 = F_3$, si ha $w_n = F_{n+2}$ per induzione forte.
2. Un sottoinsieme $S$ di $[n]$ corrisponde alla parola con un 1 in posizione $i$ esattamente quando $i \in S$ (Capitolo 1). Non avere due numeri consecutivi significa non avere due 1 consecutivi. Quindi questi sottoinsiemi sono $F_{n+2}$, e $F_{12} = 144$ per $n = 10$.
3. Sia $v_n$ il conteggio. Una parola buona termina con 0 dopo una parola buona di lunghezza $n - 1$, oppure con 01 o 02 dopo una parola buona di lunghezza $n - 2$. Quindi $v_n = v_{n-1} + 2v_{n-2}$ con $v_0 = 1$ e $v_1 = 3$. Le radici sono 2 e $-1$, e $b_1 + b_2 = 1$, $2b_1 - b_2 = 3$ danno $b_1 = \frac43$ e $b_2 = -\frac13$. Quindi $v_n = \frac{2^{n+2} - (-1)^n}{3}$. Verifica: $v_2 = 5$, da 00, 01, 02, 10 e 20.
:::

::: solution exr:rec-hanoi-adjacent
1. Il disco più grande deve andare dal piolo 1 al piolo 2 e poi dal piolo 2 al piolo 3. Quando si muove da 1 a 2, gli altri dischi devono essere tutti sul piolo 3, e quando si muove da 2 a 3, devono essere tutti sul piolo 1. Quindi una soluzione muove gli $n - 1$ dischi superiori dal piolo 1 al piolo 3, poi il disco più grande, poi gli $n - 1$ dischi di nuovo sul piolo 1. Poi muove di nuovo il disco più grande e gli $n - 1$ dischi sul piolo 3. Ognuno dei tre trasferimenti di $n - 1$ dischi richiede almeno $a_{n-1}$ mosse, secondo le stesse regole. Quindi $a_n = 3a_{n-1} + 2$, e questo numero di mosse è sufficiente.
2. Una costante $c = 3c + 2$ dà $c = -1$, e $a_0 = 0$ dà $a_n = 3^n - 1$.
3. La soluzione passa per $3^n - 1 + 1 = 3^n$ disposizioni, contando quella iniziale. Sono tutte distinte. Per induzione, i tre trasferimenti degli $n - 1$ dischi più piccoli passano per disposizioni distinte di quei dischi. Nei tre trasferimenti il disco più grande si trova sul piolo 1, sul piolo 2 e sul piolo 3. Quindi la soluzione visita $3^n$ disposizioni distinte. Una disposizione in cui nessun disco sta sopra uno più piccolo è determinata dal piolo di ciascun disco, quindi ce ne sono esattamente $3^n$, e la soluzione le visita tutte.
:::

::: solution exr:rec-inhomogeneous
1. Qui $s = 1$ non è una radice di $x - 2$, e $d = 1$, quindi si prova $u_n = \alpha n + \beta$. La regola richiede $\alpha n + \beta = 2\alpha(n - 1) + 2\beta + n$, quindi $\alpha = 2\alpha + 1$ e $\beta = -2\alpha + 2\beta$. Così $\alpha = -1$, $\beta = -2$, e $a_n = b 2^n - n - 2$. Con $a_0 = 0$, si ha $b = 2$ e $a_n = 2^{n+1} - n - 2$. Verifica: $a_1 = 1$ e $a_2 = 4$.
2. Ora $s = 2$ è una radice di $x - 2$ con $m = 1$, quindi si prova $u_n = c n 2^n$. La regola richiede $c n = c(n - 1) + 1$, quindi $c = 1$. Allora $a_n = (b + n) 2^n$, e $a_0 = 1$ dà $a_n = (n + 1) 2^n$. Verifica: $a_1 = 2 + 2 = 4$.
3. Ora $s = 2$ è una radice di $(x - 2)^2$ con $m = 2$, quindi si prova $u_n = c n^2 2^n$. Dopo la divisione per $2^n$, la regola richiede $c n^2 = 2c(n - 1)^2 - c(n - 2)^2 + 1 = c(n^2 - 2) + 1$, quindi $c = \frac12$. Allora $a_n = (b_1 + b_2 n) 2^n + n^2 2^{n-1}$. Da $a_0 = 0$, $b_1 = 0$, e da $a_1 = 0$, $2b_2 + 1 = 0$. Quindi $a_n = (n^2 - n) 2^{n-1} = n(n-1) 2^{n-1}$. Verifica: $a_2 = 4$ e $a_3 = 4 \cdot 4 + 8 = 24 = 3 \cdot 2 \cdot 4$.
:::

::: solution exr:rec-divide-conquer
Con $n = 2^j$, $k_j = 3k_{j-1} + 2^j$ e $k_0 = 1$. Poiché 2 non è una radice di $x - 3$, si prova $c 2^j$: $c = \frac32 c + 1$ dà $c = -2$. Quindi $k_j = b 3^j - 2^{j+1}$, e $k_0 = 1$ dà $b = 3$: $k_j = 3^{j+1} - 2^{j+1}$. Verifica: $k_1 = 3 + 2 = 5 = 9 - 4$. In termini di $n$,
$$ K(n) = 3 n^{\log_2 3} - 2n , $$
con $\log_2 3 \approx 1.585$. Per $n = 1024$ questo è circa $3 \cdot 59049 \approx 1.8 \cdot 10^5$ passi contro $n^2 \approx 10^6$, e il vantaggio cresce con $n$. Questo è il metodo di A. Karatsuba.
:::

::: solution exr:rec-fibonacci-compute
Il pacchetto `examples/D1/fibonacci` contiene le parti 1 e 3. I suoi test danno il primo fallimento in virgola mobile a $n = 76$, come mostra la Sezione 5. Il ciclo con `uint64` è corretto fino a $F_{93} = 12200160415121876738$, e $F_{94}$ va in *overflow*, come in F1, Capitolo 7. Per la parte 2, il ciclo con numeri interi grandi esegue $n$ addizioni di numeri di circa $0.7n$ bit, quindi il suo tempo cresce come $n^2$. Il raddoppio veloce esegue circa $\log_2 n$ giri, e il suo tempo è determinato dalle ultime moltiplicazioni di numeri di circa $0.7n$ bit. Quindi per $n = 10^6$ il ciclo è molto più lento del raddoppio veloce. L'identità di Cassini vale per ogni $n$, come verifica il test `TestCassini` per $n \le 300$.
:::

::: solution exr:rec-binet-lean
Una dimostrazione delle parti 1 e 2 è la seguente.

```lean
import Mathlib

open Real
open scoped goldenRatio

example : (Nat.fib 10 : ℝ) = (φ ^ 10 - ψ ^ 10) / √5 :=
  Real.coe_fib_eq 10

example : φ ^ 3 = 2 * φ + 1 := by
  linear_combination (φ + 1) * Real.goldenRatio_sq
```

La seconda dimostrazione funziona poiché i due membri differiscono di $(\phi + 1)(\phi^2 - \phi - 1)$. Per la parte 3, riscrivi con `Nat.fib_add_two` dieci volte, partendo da `Nat.fib 0 = 0` e `Nat.fib 1 = 1`, oppure lascia che `simp [Nat.fib_add_two]` lo faccia. La tattica `decide` valuta direttamente `Nat.fib 12`. Entrambi danno 144.
:::

::: solution exr:rec-repeated-root
1. Suggerimento: $a_n = (b_1 + b_2 n) 2^n$ con $b_1 = 1$ e $2(1 + b_2) = 4$. La risposta è $a_n = (n + 1) 2^n$.
2. Suggerimento: $(\Delta_1 s)_n = s_{n+1} - s_n = (n + 1)^2$, un polinomio di grado 2. Per il @lem:rec-step, altri tre passi $\Delta_1$ danno zero, e per il @lem:rec-peel, $L_{(x-1)^4} s = \Delta_1 \Delta_1 \Delta_1 \Delta_1 s = 0$. Quindi il @thm:repeated-roots-solution dà un polinomio di grado al più 3. Adattando $0, 1, 5, 14$ ottieni $s_n = \frac{n(n+1)(2n+1)}{6}$.
3. Suggerimento: per il @lem:rec-peel, $L_{(x-r)^m} a$ è $\Delta_r$ applicato $m$ volte ad $a$. Per la parte 2 del @lem:rec-step ogni passo abbassa il grado del polinomio davanti a $r^n$.
:::

::: solution exr:rec-binet-identities
1. Suggerimento: sviluppa $(\phi^{n+1} - \psi^{n+1})(\phi^{n-1} - \psi^{n-1}) - (\phi^n - \psi^n)^2$. I termini $\phi^{2n}$ e $\psi^{2n}$ si cancellano, e ciò che resta è $(\phi\psi)^{n-1} \bigl( 2\phi\psi - \phi^2 - \psi^2 \bigr) = -(\phi\psi)^{n-1} (\phi - \psi)^2 = (-1)^n \cdot 5$.
2. Suggerimento: i termini misti danno $-2(\phi\psi)^n - 2(\phi\psi)^{n+1} = 0$. Poi usa $1 + \phi^2 = \phi(\phi - \psi) = \sqrt{5}\phi$ e $1 + \psi^2 = -\sqrt{5}\psi$.
3. Suggerimento: $\phi^n + \psi^n$ soddisfa la regola di Fibonacci per la @prop:rec-geometric-solution, con $L_0 = 2$ e $L_1 = \phi + \psi = 1$. Per $L_n = F_{n-1} + F_{n+1}$ usa $\phi + \phi^{-1} = \phi - \psi = \sqrt{5}$ e $\psi + \psi^{-1} = -\sqrt{5}$. L'ultima identità è $(\phi^n - \psi^n)(\phi^n + \psi^n) = \phi^{2n} - \psi^{2n}$.
:::

::: solution exr:rec-fibonacci-gcd
1. Suggerimento: un divisore comune di $F_n$ e $F_{n+1}$ divide $F_{n-1} = F_{n+1} - F_n$; scendi fino a $F_1 = 1$.
2. Suggerimento: induzione su $k$, con $F_{(k+1)m} = F_{km} F_{m+1} + F_{km-1} F_m$ dalla @prop:rec-doubling.
3. Suggerimento: $F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$, e $\gcd(F_m, F_{m-1}) = 1$ per la parte 1, quindi un numero divide $F_{m+n}$ e $F_m$ esattamente quando divide $F_n$ e $F_m$. Quindi $\gcd(F_a, F_b)$ non cambia quando $a - b$ prende il posto di $a$, come nell'algoritmo di Euclide di F1, Capitolo 8, che termina con $\gcd(F_g, F_0) = F_g$ con $g = \gcd(m, n)$. In Mathlib questo è `Nat.fib_gcd`.
:::

::: solution exr:rec-regions-space
1. Suggerimento: la circonferenza numero $n$ interseca le altre $n - 1$ circonferenze in $2(n - 1)$ punti, che la dividono in $2(n - 1)$ archi per $n \ge 2$. Ciascun arco divide una regione in due, quindi $c_n = c_{n-1} + 2(n - 1)$, con $c_1 = 2$.
2. Suggerimento: gli altri $n - 1$ piani intersecano l'ultimo piano in $n - 1$ rette in posizione generale su quel piano, che lo dividono in $L_{n-1}$ regioni. Ciascuna di esse divide una regione dello spazio in due. Con $P_0 = 1$, $P_n = 1 + \sum_{j=0}^{n-1} \bigl( 1 + \binom{j+1}{2} \bigr) = 1 + n + \binom{n+1}{3}$, per l'identità della mazza da hockey del Capitolo 3, e questo è uguale a $\frac{n^3 + 5n + 6}{6}$.
:::

::: solution exr:rec-squaring-lucas
1. $a_1 = 7$, $a_2 = 47$ e $a_3 = 2207$.
2. Suggerimento: $1/\phi^2 = \psi^2$, poiché $\phi\psi = -1$, quindi $x + 1/x = \phi^2 + \psi^2 = (\phi + \psi)^2 - 2\phi\psi = 3$. Per il passo, $(y + 1/y)^2 - 2 = y^2 + 1/y^2$ con $y = x^{2^n}$.
3. Suggerimento: $x^{2^n} = \phi^{2^{n+1}}$ e $x^{-2^n} = \psi^{2^{n+1}}$, che è compreso tra 0 e $\frac12$.
:::

::: solution exr:rec-pisano
1. Suggerimento: se le coppie in $i < j$ sono uguali, la regola in avanti dà $F_{n + (j - i)} \equiv F_n$ per $n \ge i$. La regola all'indietro, che vale anche modulo $m$, estende questa congruenza a tutti gli $n \ge 0$.
2. Suggerimento: elenca i resti. Modulo 2 sono $0, 1, 1, 0, 1, 1, \dots$. Modulo 5 la lista ha 20 termini prima che $0, 1$ riappaia; gli zeri sono in $n = 0, 5, 10, 15$.
3. Suggerimento: $F_{n+p} \equiv F_n \pmod{10}$ per ogni $n$ se e solo se vale anche modulo 2 e modulo 5, per il teorema cinese dei resti di F1, Capitolo 9. I periodi $p$ modulo $m$ sono esattamente i multipli di $\pi(m)$.
4. Suggerimento: $F_{\pi(m)} \equiv F_0$ e $F_{\pi(m)+1} \equiv F_1$. La coppia $(0, 0)$ non si presenta mai, poiché allora tutti i termini sarebbero $\equiv 0$, contro $F_1 = 1$, quindi il periodo è al più $m^2 - 1$. Wall [@wall1960] studia anche $\pi(m)$ per le potenze di un primo e per i prodotti.
:::
