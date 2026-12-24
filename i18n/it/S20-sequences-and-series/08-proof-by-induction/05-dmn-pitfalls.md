---
title: "Catene spezzate e passi più forti"
source: content/S20-sequences-and-series/08-proof-by-induction/05-dmn-pitfalls.md
source_hash: "a70d66f4"
translator: agent
reviewed_by: ""
---

Una dimostrazione per induzione ha bisogno di tutte e due le parti. Questa sezione mostra che cosa succede quando una parte manca o è falsa. Poi presenta una forma più forte del passo, con due esempi: i fattori primi e i numeri di Fibonacci.

## Un passo senza base

Sia $P(n)$ l'enunciato «$n^2 + n$ è dispari». Il passo funziona. Se $n^2 + n$ è dispari, allora
$$ (n + 1)^2 + (n + 1) = (n^2 + n) + 2(n + 1) $$
è un numero dispari più un numero pari, quindi è dispari. Ma $P(1)$ dice «2 è dispari», che è falso. Infatti $n^2 + n = n(n + 1)$ è sempre pari, perché uno tra due numeri consecutivi è pari. È il caso (b) della @fig:dmn-dominoes: la fila è pronta, ma nessun domino cade.

Il difetto opposto è una base senza passo. L'espressione di Eulero $n^2 + n + 41$ della @sec:dmn-patterns ha 40 casi veri e nessun passo, e la caduta si ferma a $n = 40$.

## Tutti i cavalli hanno lo stesso colore

Ecco una famosa dimostrazione sbagliata, con i gruppi di cavalli della @fig:dmn-horses. Trova l'errore prima di continuare.

«Enunciato: in ogni gruppo di $n \ge 1$ cavalli, tutti i cavalli hanno lo stesso colore. Passo base: un gruppo di un solo cavallo ha un solo colore. Passo induttivo: supponiamo l'enunciato per gruppi di $n$ cavalli e prendiamo un gruppo di $n + 1$ cavalli. Togliamo l'ultimo cavallo: i primi $n$ cavalli hanno un solo colore, per l'ipotesi induttiva. Togliamo il primo cavallo: gli ultimi $n$ cavalli hanno anche loro un solo colore. I cavalli in mezzo appartengono a entrambi i gruppi, quindi i due colori coincidono, e tutti gli $n + 1$ cavalli hanno un solo colore.»

::: figure fig:dmn-horses {fig=s20-dmn-horses width=1}
(a) Per $n + 1 = 5$ cavalli, i primi quattro e gli ultimi quattro hanno in comune i tre cavalli centrali, quindi i due colori coincidono. (b) Per $n + 1 = 2$ cavalli, il primo gruppo e l'ultimo gruppo non hanno nessun cavallo in comune, e il ragionamento non funziona.
:::

::: pitfall pit:dmn-horses (Il passo deve funzionare per ogni n)
Il passo usa un cavallo che appartiene a entrambi i gruppi. La @fig:dmn-horses (b) mostra che per $n = 1$ un cavallo così non esiste: i gruppi sono il primo cavallo e il secondo cavallo. Quindi $P(1)$ non implica $P(2)$, e la catena si spezza alla prima freccia. Un passo induttivo deve funzionare per ogni $n$ a partire dal valore iniziale, anche per il più piccolo $n$.
:::

## Un passo più forte

A volte $P(n + 1)$ non si ricava da $P(n)$, ma si ricava da enunciati precedenti. Per esempio, $360 = 8 \cdot 45$. Per scomporre 360 in fattori primi, scomponiamo 8 e 45, che sono lontani da 359.

::: theorem thm:dmn-strong (Induzione con tutti i casi precedenti)
Sia $P(n)$ un enunciato per ogni numero intero $n \ge m$. Supponiamo che $P(m)$ sia vero e che per ogni $n \ge m$, se $P(m), P(m + 1), \dots, P(n)$ sono tutti veri, allora $P(n + 1)$ è vero. Allora $P(n)$ è vero per ogni $n \ge m$.
:::

::: proof
Sia $Q(n)$ l'enunciato «$P(m), P(m + 1), \dots, P(n)$ sono tutti veri». Allora $Q(m)$ è $P(m)$, che è vero. Se $Q(n)$ è vero, allora $P(n + 1)$ è vero per ipotesi, quindi $Q(n + 1)$ è vero. Per il @thm:dmn-from-m, $Q(n)$ è vero per ogni $n \ge m$, e così anche $P(n)$.
:::

Questa forma si chiama induzione forte. Non dimostra di più, ma la sua ipotesi mette a disposizione più materiale.

::: proposition prop:dmn-primes (Ogni numero è un prodotto di primi)
Ogni numero intero $n \ge 2$ è un [[prime-number|numero primo]] o un prodotto di primi.
:::

::: proof
Usiamo il @thm:dmn-strong con $m = 2$. Passo base: 2 è un numero primo. Passo induttivo: supponiamo che ogni numero da 2 a $n$ sia un numero primo o un prodotto di primi, e consideriamo $n + 1$. Se $n + 1$ è primo, abbiamo finito. Altrimenti $n + 1 = ab$ con $a$ e $b$ numeri interi da 2 a $n$. Per l'ipotesi, $a$ e $b$ sono numeri primi o prodotti di primi, quindi $ab$ è un prodotto di primi.
:::

La @fig:dmn-primes mostra la dimostrazione come un albero. Ogni numero che non è primo si spezza in due fattori più piccoli, e le foglie sono numeri primi. Questo dimostra che esiste una [[factorization-into-primes|scomposizione in fattori primi]]. Che sia unica è un teorema più difficile, dimostrato in F1, *Dimostrazioni*.

::: figure fig:dmn-primes {fig=s20-dmn-primes width=0.55}
Un albero dei fattori di $360$. Il numero si spezza in $8 \cdot 45$, poi $8 = 2 \cdot 4$, $4 = 2 \cdot 2$ e $45 = 5 \cdot 9$, $9 = 3 \cdot 3$. Le foglie danno $360 = 2 \cdot 2 \cdot 2 \cdot 3 \cdot 3 \cdot 5$.
:::

## Due passi base: i numeri di Fibonacci

La [[fibonacci-sequence|successione di Fibonacci]] del Capitolo 7 ha la [[recursive-rule|regola ricorsiva]] $F_1 = 1$, $F_2 = 1$ e $F_{n + 2} = F_{n + 1} + F_n$ (@def:rcs-fibonacci). Ogni termine dipende dai due termini che lo precedono. Perciò una dimostrazione su $F_n$ richiede spesso due passi base, $n = 1$ e $n = 2$, e un passo che usa $P(n)$ e $P(n + 1)$ per dimostrare $P(n + 2)$. Questo è un caso particolare del @thm:dmn-strong.

Il Capitolo 7 ha già usato l'induzione senza nominarla. La dimostrazione della @prop:rcs-same-start è una dimostrazione per induzione: il passo base è $a_1 = b_1$, e il passo è «se $a_n = b_n$, allora $a_{n + 1} = b_{n + 1}$». La @sec:dmn-sums ha letto in questo modo il rompicapo delle torri. La dimostrazione della formula di Binet nel @thm:rcs-binet è un'induzione con due passi base. I suoi passi base sono $G_1 = F_1$ e $G_2 = F_2$, e il suo passo è $G_{n + 2} = G_{n + 1} + G_n = F_{n + 1} + F_n = F_{n + 2}$.

Il Capitolo 7 ha verificato l'identità di Cassini in una tabella e ha lasciato la dimostrazione a questo capitolo (@thm:rcs-cassini). Con $F_0 = 0$, ecco la dimostrazione.

::: theorem thm:dmn-cassini (Identità di Cassini)
Per ogni numero intero $n \ge 1$, $F_{n + 1} F_{n - 1} - F_n^2 = (-1)^n$.
:::

::: proof
Passo base. Per $n = 1$, $F_2 F_0 - F_1^2 = 1 \cdot 0 - 1 = -1$.

Passo induttivo. Supponiamo che $F_{n + 1} F_{n - 1} - F_n^2 = (-1)^n$ per un certo $n \ge 1$. Dobbiamo dimostrare che $F_{n + 2} F_n - F_{n + 1}^2 = (-1)^{n + 1}$. Sostituiamo $F_{n + 2}$ con $F_{n + 1} + F_n$:
$$ F_{n + 2} F_n - F_{n + 1}^2 = F_{n + 1} F_n + F_n^2 - F_{n + 1}^2 = F_n^2 - F_{n + 1}(F_{n + 1} - F_n). $$
Per la regola, $F_{n + 1} - F_n = F_{n - 1}$. Quindi il primo membro è $F_n^2 - F_{n + 1} F_{n - 1} = -(-1)^n = (-1)^{n + 1}$, per l'ipotesi induttiva.

Per induzione, l'identità è vera per ogni $n \ge 1$.
:::

Il passo trasforma l'enunciato per $n$ in quello per $n + 1$ con il segno opposto. Per questo il segno cambia nella tabella del Capitolo 7.

::: check chk:dmn-pitfalls
1. Sia $P(n)$ l'enunciato «$n = n + 1$». Dimostra che $P(n)$ implica $P(n + 1)$. Perché $P(n)$ è comunque falso?
2. Nella dimostrazione sui cavalli, per quali $n$ il passo funziona?
3. Disegna un albero dei fattori di 84.
4. Verifica l'identità di Cassini per $n = 9$ con $F_8 = 21$, $F_9 = 34$ e $F_{10} = 55$.
:::
