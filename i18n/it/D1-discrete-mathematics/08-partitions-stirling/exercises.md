---
title: Esercizi
source: content/D1-discrete-mathematics/08-partitions-stirling/exercises.md
source_hash: "95df497a"
translator: agent
reviewed_by: ""
---

::: exercise exr:ptn-small-stirling {level=1}
1. Elenca le 7 partizioni di $[4]$ in due blocchi e le 6 partizioni in tre blocchi, come parole con barre. Confronta con la @fig:ptn-set-partitions.
2. Calcola la riga 8 della @fig:ptn-stirling-triangle e verifica che la sua somma sia $B_8 = 4140$.
:::

::: exercise exr:ptn-small-bell {level=1}
1. Calcola la riga 7 del triangolo di Bell e ricava $B_7$ e $B_8$.
2. Calcola $B_6$ dall'@eq:ptn-bell-rule e da $B_0, \dots, B_5$.
3. Quanti schemi di rime ha una poesia di cinque versi? Quanti di essi usano esattamente due rime?
:::

::: exercise exr:ptn-cycle-notation {level=1}
1. Scrivi le permutazioni $2\,3\,1\,5\,4$ e $6\,5\,4\,3\,2\,1$ in cicli, nella forma standard.
2. Scrivi la permutazione $(1\,5\,2)(3\,6)(4)$ di $[6]$ come parola.
3. Per la $\sigma$ della @fig:ptn-cycles, scrivi $\sigma^{-1}$ e $\sigma^2$ come parole e in cicli.
:::

::: exercise exr:ptn-conjugates {level=1}
1. Trova le coniugate di $6 + 4 + 1$, $3 + 3 + 3$ e $5 + 1 + 1 + 1 + 1$.
2. Trova tutte le partizioni di 6 e di 9 autoconiugate.
:::

::: exercise exr:ptn-falling-powers {level=2}
1. Scrivi $x^4$ come somma di fattoriali decrescenti con l'@eq:ptn-powers.
2. Usa il @thm:hockey-stick per trovare $\sum_{j=0}^{m-1} j^4$ come somma di fattoriali decrescenti di $m$. Verifica il risultato per $m = 4$.
3. Dimostra l'@eq:ptn-powers di nuovo per induzione su $n$, a partire dall'@eq:ptn-second-rule e da $x \cdot x^{\underline{k}} = x^{\underline{k+1}} + k \, x^{\underline{k}}$.
:::

::: exercise exr:ptn-one-cycle {level=2}
1. Dimostra che $c(n, 1) = (n - 1)!$ per $n \ge 1$ in due modi: con l'@eq:ptn-first-rule e contando i modi di scrivere un ciclo di lunghezza $n$ nella forma standard.
2. Dimostra che $c(n, n - 1) = \binom{n}{2}$ e $S(n, n - 1) = \binom{n}{2}$ per $n \ge 1$, per conteggio.
3. Dimostra che $c(n, n - 2) = 2\binom{n}{3} + 3\binom{n}{4}$ per $n \ge 2$.
:::

::: exercise exr:ptn-second-column {level=2}
1. Dimostra $S(n, 2) = 2^{n-1} - 1$ per $n \ge 1$ per induzione con l'@eq:ptn-second-rule.
2. Dimostra $c(n, 2) = (n - 1)! \bigl( 1 + \frac12 + \dots + \frac{1}{n-1} \bigr)$ per $n \ge 2$. Dividi l'@eq:ptn-first-rule per $(n - 1)!$.
3. Verifica entrambe le formule con le tabelle per $n = 5$.
:::

::: exercise exr:ptn-parts-small {level=2}
1. Dimostra che $p_{n-1}(n) = 1$ per $n \ge 2$ e $p_{n-2}(n) = 2$ per $n \ge 4$.
2. Dimostra che $p_{n-m}(n) = p(m)$ quando $n \ge 2m$. Togli una cella da ogni riga del diagramma.
3. Usa l'@eq:ptn-parts-rule per calcolare $p_3(n)$ per $n \le 12$ e confronta con l'intero più vicino a $n^2/12$.
:::

::: exercise exr:ptn-no-singletons {level=2}
Sia $N_n$ il numero di partizioni di $[n]$ senza blocchi di un solo elemento, con $N_0 = 1$.

1. Calcola $N_n$ per $n \le 5$ elencando le dimensioni dei blocchi. Una poesia ha cinque versi, ognuno dei quali fa rima con almeno un altro verso. Quanti schemi di rime può avere?
2. Dimostra che $B_n = \sum_{j=0}^{n} \binom{n}{j} N_{n-j}$. Scegli prima i blocchi di un solo elemento.
:::

::: exercise exr:ptn-compute {level=2 compute=true}
Usa il pacchetto `examples/D1/stirling`, oppure scrivi il tuo programma con numeri interi grandi.

1. Stampa i triangoli di $S(n, k)$ e $c(n, k)$ per $n \le 10$. Verifica che le somme delle righe siano $B_n$ e $n!$.
2. Trova il più piccolo $n$ tale che $B_n \ge 2^{64}$ e il più piccolo $n$ tale che $c(n, 2) \ge 2^{64}$.
3. Calcola $B_n$ modulo 2 e modulo 3 per $n \le 100$. Trova il periodo più piccolo di ciascuna successione.
:::

::: exercise exr:ptn-lean {level=2 lean=true}
In Mathlib una permutazione di un tipo finito `α` è `σ : Equiv.Perm α`, e `σ.cycleType : Multiset ℕ` è il multinsieme delle lunghezze dei cicli di `σ` di lunghezza almeno 2. Mathlib omette i punti fissi. I numeri $S(n, k)$ e $c(n, k)$ sono `Nat.stirlingSecond n k` e `Nat.stirlingFirst n k`.

1. Il teorema `Equiv.Perm.card_fixedPoints` dice `Fintype.card (Function.fixedPoints σ) = Fintype.card α - σ.cycleType.sum`. Spiega come ottenere il tipo di ciclo di questo capitolo da `σ.cycleType` e `Fintype.card α`. Fallo per la $\sigma$ della @fig:ptn-cycles.
2. Dimostra `(1 : Equiv.Perm (Fin 5)).cycleType = 0` con `Equiv.Perm.cycleType_one` e di' che cosa significa.
3. Enuncia il @thm:stirling-second-recurrence in Lean con `Nat.stirlingSecond_succ_succ` e dimostra `Nat.stirlingSecond 6 3 = 90` e `Nat.stirlingFirst 5 2 = 50`.
4. Il teorema `Equiv.Perm.isConj_iff_cycleType_eq` dice che $\sigma$ e $\tau$ hanno lo stesso tipo di ciclo esattamente quando $\tau = \pi \sigma \pi^{-1}$ per qualche permutazione $\pi$. Dimostra una direzione su carta: se $\tau = \pi \sigma \pi^{-1}$ e $(a_1 \; \cdots \; a_\ell)$ è un ciclo di $\sigma$, allora $(\pi(a_1) \; \cdots \; \pi(a_\ell))$ è un ciclo di $\tau$.
:::

::: lean exr:ptn-lean
:::

::: exercise exr:ptn-stirling-binomial {level=3}
1. Dimostra $S(n + 1, k + 1) = \sum_{j=0}^{n} \binom{n}{j} S(j, k)$ per conteggio. Considera il blocco contenente $n + 1$.
2. Dimostra $c(n + 1, k + 1) = \sum_{j=0}^{n} \binom{n}{j} (n - j)! \, c(j, k)$ nello stesso modo.
3. Somma la prima identità su $k$ e confronta con l'@eq:ptn-bell-rule.
:::

::: exercise exr:ptn-at-most {level=3}
1. Dai una biiezione tra le partizioni di $n$ in esattamente $k$ parti e le partizioni di $n - k$ in al più $k$ parti.
2. Ricava l'@eq:ptn-parts-series di nuovo da questa biiezione, dalla parte 3 del @thm:conjugate-partition e dall'@eq:gf-partitions-at-most.
3. Dimostra che le partizioni di $n$ in $k$ parti distinte sono tante quante le partizioni di $n - \binom{k}{2}$ in $k$ parti.
:::

::: exercise exr:ptn-self-conjugate {level=3}
Dimostra che le partizioni di $n$ autoconiugate sono tante quante le partizioni di $n$ in parti dispari distinte. Usa gli uncini dell'@ex:ptn-self-conjugate: l'uncino della cella $(i, i)$ di un diagramma simmetrico è l'insieme delle celle $(i, j)$ con $j \ge i$ e delle celle $(j, i)$ con $j \ge i$. Verifica il risultato per $n = 8$ e $n = 12$.
:::

::: exercise exr:ptn-cycle-types {level=3}
Siano $m_1, m_2, \dots, m_n \ge 0$ con $\sum_i i \, m_i = n$.

1. Dimostra che le permutazioni di $[n]$ con $m_i$ cicli di lunghezza $i$ per ogni $i$ sono in numero
$$ \frac{n!}{\prod_{i} i^{m_i} \, m_i!} . $$
Fissa uno schema di parentesi per i cicli e riempilo con una parola di lunghezza $n$.
2. Elenca i cinque tipi di ciclo per $n = 4$, conta ciascuno e verifica che i conteggi diano $4! = 24$.
3. Una dismutazione (vedi la @def:derangement) è una permutazione con $m_1 = 0$. Somma i conteggi della parte 1 su questi tipi per $n = 4$ e verifica che la somma sia $D_4 = 9$.
:::

::: exercise exr:ptn-dobinski {level=4 source=dobinski1877}
Questo esercizio dimostra la formula di G. Dobiński [@dobinski1877]
$$ B_n = \frac{1}{e} \sum_{m \ge 0} \frac{m^n}{m!} . $$
Usa la serie $e = \sum_{m \ge 0} \frac{1}{m!}$ di N1, e il fatto che due serie convergenti possono essere sommate termine a termine.

1. Dimostra che $\sum_{m \ge 0} \frac{m^{\underline{k}}}{m!} = e$ per ogni $k \ge 0$.
2. Poni $x = m$ nell'@eq:ptn-powers, dividi per $m!$ e somma su $m$. Dimostra che il risultato è $e \sum_k S(n, k)$.
3. Verifica la formula numericamente per $n = 5$ con 30 termini della serie.
4. Dimostra che $B_n$ è l'$n$-esimo momento $\sum_m m^n \, \frac{e^{-1}}{m!}$ della legge di Poisson con media 1. Trova i momenti di ordine 1 e 2 di questa legge dalla formula.
:::

## Parliamone

- Le ricorrenze per $S(n, k)$, $c(n, k)$ e $p_k(n)$ derivano tutte da una stessa domanda: che cosa succede all'ultimo elemento, o alla parte più piccola? Trova un quarto conteggio che conduca alla stessa domanda.
- Una partizione di un insieme $[n]$ ha una lista di dimensioni dei blocchi, che è una partizione di un intero, cioè di $n$. Quali partizioni di $n$ provengono dal maggior numero di partizioni di insiemi? Prova con $n = 6$.
- La dimostrazione della @prop:powers-by-falling-factorials verifica un'identità polinomiale solo sugli interi positivi. Dove altro in matematica un enunciato su tutti i numeri segue dal caso degli interi?
- Nel metodo dei dodici modi, quali caselle hanno una formula chiusa e quali solo una ricorrenza o una tabella? Questo dice qualcosa sulle domande?
- Un negozio vende scatole senza etichette. Trova una domanda di tutti i giorni per ciascuna delle quattro caselle di questo capitolo.
