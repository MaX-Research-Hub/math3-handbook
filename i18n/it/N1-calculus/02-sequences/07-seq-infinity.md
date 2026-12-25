---
title: Tendere all'infinito
source: content/N1-calculus/02-sequences/07-seq-infinity.md
source_hash: "66c009a9"
translator: agent
reviewed_by: ""
---

Le successioni divergenti non hanno limite, ma non si comportano tutte allo stesso modo. La @fig:seq-divergent-gallery ne mostra tre. La successione $(-1)^n$ resta limitata e oscilla tra due valori. La successione che vale $n$ per $n$ pari e 0 per $n$ dispari non è limitata, ma torna infinite volte a 0. La successione $\sqrt{n}$ supera ogni altezza e vi resta sopra. Solo l'ultima tende all'infinito, nel senso che ora precisiamo.

::: figure fig:seq-divergent-gallery {fig=n1-divergent-gallery width=1}
Tre successioni divergenti da $n = 1$ a 20. (a) $(-1)^n$ è limitata e non ha limite. (b) La successione che vale $n$ per $n$ pari e 0 per $n$ dispari non è limitata, ma non tende all'infinito. (c) $\sqrt{n}$ tende all'infinito: per $M = 3$ (linea tratteggiata) tutti i termini con $n > 9$ stanno sopra $M$.
:::

## La definizione

::: definition def:tends-to-infinity (Tendere all'infinito)
Una successione $(a_n)$ **tende all'infinito** se per ogni $M \in \mathbb{R}$ esiste un $N$ tale che $a_n > M$ per ogni $n \ge N$. Scriviamo $a_n \to \infty$ oppure $\lim_{n \to \infty} a_n = \infty$. La successione tende a $-\infty$ se $-a_n \to \infty$.
:::

La definizione ha la stessa forma della @def:sequence-limit. La fascia $\lvert a_n - L \rvert < \varepsilon$ diventa la semiretta $a_n > M$, e ora lo sfidante sceglie un'altezza $M$ invece di un'ampiezza $\varepsilon$. Una successione che tende all'infinito non è limitata, quindi diverge per la @prop:convergent-bounded. La notazione $\lim a_n = \infty$ non fa di $\infty$ un numero reale; è un modo breve per dire di quale tipo di divergenza si tratta.

::: example ex:seq-infinity-proofs (Dimostrazioni con le altezze)
1. $\sqrt{n} \to \infty$. Dato $M$, prendi $N > M^2$ (e $N \ge 1$). Per $n \ge N$ e $M \ge 0$ si ha $\sqrt{n} \ge \sqrt{N} > M$; per $M < 0$ ogni termine sta sopra $M$. Per $M = 3$ il più piccolo $N$ è 10, come nel pannello (c).
2. $(n^2 + 1)/(n + 5) \to \infty$. Per $n \ge 5$ si ha $n + 5 \le 2n$, quindi $(n^2 + 1)/(n + 5) > n^2/(2n) = n/2$. Dato $M$, prendi $N > \max(5, 2M)$.
3. $r^n \to \infty$ per $r > 1$. La dimostrazione della @prop:geometric-sequence-limit dà $r^n \ge 1 + nh$ con $h = r - 1$, che supera $M$ per $n > M/h$.
:::

::: pitfall pit:seq-unbounded-not-infinity (Non limitato non significa tendere all'infinito)
Una successione non limitata ha termini sopra ogni $M$, ma solo alcuni di essi. Tendere all'infinito richiede che tutti i termini da un certo $N$ in poi stiano sopra $M$. La successione del pannello (b) della @fig:seq-divergent-gallery ha termini sopra ogni altezza, ma anche infiniti termini uguali a 0. Non tende all'infinito.
:::

## Regole

::: proposition prop:seq-reciprocal-infinity (Reciproci)
1. Se $a_n \to \infty$, allora $1/a_n \to 0$.
2. Se $a_n \to 0$ e $a_n > 0$ per ogni $n$, allora $1/a_n \to \infty$.
:::

::: proof
1. Sia $\varepsilon > 0$. Prendiamo $N$ tale che $a_n > 1/\varepsilon$ per $n \ge N$. Allora $0 < 1/a_n < \varepsilon$ per $n \ge N$.
2. Sia $M > 0$. Prendiamo $N$ tale che $\lvert a_n \rvert < 1/M$ per $n \ge N$. Allora $0 < a_n < 1/M$, quindi $1/a_n > M$ per $n \ge N$. Per $M \le 0$ ogni termine $1/a_n$ sta sopra $M$.
:::

::: lean prop:seq-reciprocal-infinity
:::

La condizione $a_n > 0$ nella parte 2 è necessaria. La successione $(-1)^n/n$ tende a 0, ma $1/a_n = (-1)^n n$ assume valori positivi e negativi grandi quanto si vuole in valore assoluto, e non tende né a $\infty$ né a $-\infty$.

::: proposition prop:seq-infinity-rules (Regole per i limiti infiniti)
Sia $a_n \to \infty$.

1. Se $(b_n)$ è limitata inferiormente, allora $a_n + b_n \to \infty$. In particolare ciò vale se $b_n \to \infty$ o se $(b_n)$ converge.
2. Se esistono $c > 0$ e $N_0$ con $b_n \ge c$ per $n \ge N_0$, allora $a_n b_n \to \infty$. In particolare ciò vale se $b_n \to b > 0$ o $b_n \to \infty$.
3. Se $b_n \ge a_n$ per ogni $n$, allora $b_n \to \infty$.
:::

::: proof
1. Sia $b_n \ge K$ per ogni $n$. Dato $M$, prendiamo $N$ tale che $a_n > M - K$ per $n \ge N$. Allora $a_n + b_n > M$ per $n \ge N$. Una successione convergente è limitata (@prop:convergent-bounded), e una successione che tende all'infinito ha solo un numero finito di termini minori di 0, quindi in entrambi i casi $(b_n)$ è limitata inferiormente.
2. Dato $M > 0$, prendiamo $N \ge N_0$ tale che $a_n > M/c$ per $n \ge N$. Allora $a_n b_n > (M/c) c = M$. Se $b_n \to b > 0$, prendiamo $\varepsilon = b/2$; da un certo $N_0$ in poi si ha $b_n > b/2 = c$.
3. Dato $M$, l'$N$ che funziona per $(a_n)$ funziona anche per $(b_n)$.
:::

Non esiste una regola per $\infty - \infty$ né per $0 \cdot \infty$. Con $a_n = n$ le differenze $(n + c) - n = c$, $n^2 - n$ e $n - n^2$ tendono rispettivamente a $c$, a $\infty$ e a $-\infty$. I prodotti $(1/n) \cdot n^2$, $(1/n^2) \cdot n$ e $(c/n) \cdot n$ tendono rispettivamente a $\infty$, a 0 e a $c$. Queste forme si dicono indeterminate: i limiti delle parti non determinano il limite del risultato.

::: check chk:seq-infinity
1. Dimostra dalla definizione che $n^2 - 10n \to \infty$.
2. Dai un esempio di due successioni $a_n \to \infty$ e $b_n \to \infty$ tali che $a_n - b_n$ non abbia limite, né finito né infinito.
3. (Usa $\sin$ e $\pi$ come a scuola; il Capitolo 16 le definisce.) $n \sin(n\pi/2)$ tende all'infinito? È limitata?
:::
