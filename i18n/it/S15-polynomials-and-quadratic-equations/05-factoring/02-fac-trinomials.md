---
title: "Trinomi $x^2 + bx + c$"
source: content/S15-polynomials-and-quadratic-equations/05-factoring/02-fac-trinomials.md
source_hash: "2940d195"
translator: agent
reviewed_by: ""
---

Nell'introduzione abbiamo trovato $x^2 + 5x + 6 = (x + 2)(x + 3)$ con le tessere. Le tessere sono lente e non funzionano bene con i numeri negativi. Scopriamo la regola che c'è sotto. Sviluppa un prodotto di due parentesi della forma $x + p$:
$$ (x + p)(x + q) = x^2 + qx + px + pq = x^2 + (p + q)x + pq. $$
Il coefficiente di $x$ è la somma $p + q$, e il termine noto è il prodotto $pq$. Nell'introduzione, $2 + 3 = 5$ e $2 \cdot 3 = 6$.

::: definition def:fac-quadratic-trinomial (Trinomio di secondo grado)
Un **trinomio di secondo grado** è un polinomio di secondo grado $ax^2 + bx + c$ con $a \ne 0$, visto come espressione con i suoi tre coefficienti $a$, $b$ e $c$. In questa sezione il coefficiente direttore è $a = 1$.
:::

Il nome trinomio significa tre termini. Lo usiamo anche quando $b$ o $c$ vale 0, ma il caso interessante è quello con tre termini.

## La regola della somma e del prodotto

::: proposition prop:fac-monic
Siano $b$, $c$, $p$ e $q$ numeri. Allora $x^2 + bx + c = (x + p)(x + q)$ per ogni numero $x$ se e solo se $p + q = b$ e $pq = c$.
:::

::: proof
Supponi prima che $p + q = b$ e $pq = c$. Lo sviluppo qui sopra dà $(x + p)(x + q) = x^2 + (p + q)x + pq = x^2 + bx + c$ per ogni $x$.

Ora supponi che $x^2 + bx + c = (x + p)(x + q)$ per ogni $x$. Per lo sviluppo, $x^2 + bx + c = x^2 + (p + q)x + pq$ per ogni $x$. Poni $x = 0$: questo dà $c = pq$. Poi sottrai $x^2 + c$ da entrambi i membri, e resta $bx = (p + q)x$ per ogni $x$. Poni $x = 1$: questo dà $b = p + q$.
:::

Quindi, per scomporre $x^2 + bx + c$, cerchiamo due numeri con prodotto $c$ e somma $b$. Tra i numeri interi ci sono solo poche coppie con un dato prodotto, così possiamo elencarle tutte.

::: example ex:fac-list
Scomponi $x^2 + 7x + 12$.

Servono $pq = 12$ e $p + q = 7$. Entrambi i numeri sono positivi, perché il loro prodotto e la loro somma sono positivi. Elenca le coppie con prodotto 12 e le loro somme:

| $p$ | $q$ | $p + q$ |
|---|---|---|
| 1 | 12 | 13 |
| 2 | 6 | 8 |
| 3 | 4 | 7 |

La coppia 3 e 4 ha somma 7. Quindi $x^2 + 7x + 12 = (x + 3)(x + 4)$. Verifica: $(x + 3)(x + 4) = x^2 + 4x + 3x + 12 = x^2 + 7x + 12$.
:::

La @fig:fac-pairs mostra le coppie come rettangoli di 12 quadratini. Ogni rettangolo corrisponde a una coppia, e il semiperimetro del rettangolo è la somma. La somma è massima per il rettangolo lungo e stretto e minima per il rettangolo più vicino a un quadrato.

::: figure fig:fac-pairs {fig=s15-fac-pairs width=0.9}
I tre rettangoli di area 12 con lati interi: 1 per 12, 2 per 6 e 3 per 4. Le somme dei lati sono 13, 8 e 7. Solo l'ultima va bene per $x^2 + 7x + 12$.
:::

## I segni di $p$ e $q$

Quando $b$ o $c$ è negativo, i segni ci dicono dove cercare.

1. Se $c > 0$, allora $p$ e $q$ hanno lo stesso segno, perché il loro prodotto è positivo. Il segno comune è quello di $b = p + q$.
2. Se $c < 0$, allora $p$ e $q$ hanno segni opposti. Il numero con valore assoluto maggiore ha il segno di $b$.

La @fig:fac-signs mette i quattro casi in una tabella.

::: figure fig:fac-signs {fig=s15-fac-signs width=0.75}
I segni di $p$ e $q$ in $x^2 + bx + c = (x + p)(x + q)$, dedotti dai segni di $b$ e $c$. Quando $c > 0$, entrambi i numeri hanno il segno di $b$. Quando $c < 0$, i segni sono diversi e il numero con valore assoluto maggiore ha il segno di $b$.
:::

::: example ex:fac-signs
(a) $x^2 - 9x + 20$. Qui $c = 20 > 0$ e $b = -9 < 0$, quindi entrambi i numeri sono negativi. Le coppie $(-1, -20)$, $(-2, -10)$, $(-4, -5)$ hanno somme $-21$, $-12$, $-9$. Quindi $x^2 - 9x + 20 = (x - 4)(x - 5)$.

(b) $x^2 + 2x - 15$. Qui $c < 0$, quindi i segni sono diversi e il numero con valore assoluto maggiore è positivo. La coppia $5$ e $-3$ ha somma 2. Quindi $x^2 + 2x - 15 = (x + 5)(x - 3)$.

(c) $x^2 - x - 12$. I segni sono diversi e il numero con valore assoluto maggiore è negativo. La coppia $-4$ e $3$ ha somma $-1$. Quindi $x^2 - x - 12 = (x - 4)(x + 3)$.

(d) $a^2 - 5ab + 6b^2$. Trattalo come un trinomio in $a$ con coefficienti $-5b$ e $6b^2$. Servono il prodotto $6b^2$ e la somma $-5b$: la coppia $-2b$ e $-3b$. Quindi $a^2 - 5ab + 6b^2 = (a - 2b)(a - 3b)$.
:::

::: pitfall pit:fac-sum-only
Una coppia con il prodotto giusto ma la somma sbagliata dà una risposta sbagliata. Per $x^2 + x - 12$ la coppia $4$ e $-3$ ha somma $1$, mentre la coppia $-4$ e $3$ ha somma $-1$. Entrambe hanno prodotto $-12$. Quindi $x^2 + x - 12 = (x + 4)(x - 3)$, e $(x - 4)(x + 3)$ è sbagliato. Controlla sempre la somma e il prodotto.
:::

## Un trinomio travestito

Alcuni polinomi diventano trinomi con una nuova lettera. In $x^4 - 5x^2 + 4$ compaiono solo potenze pari di $x$. Scrivi $t = x^2$: allora il polinomio è $t^2 - 5t + 4 = (t - 1)(t - 4)$. Rimetti $x^2$ al posto di $t$:
$$ x^4 - 5x^2 + 4 = \left(x^2 - 1\right)\left(x^2 - 4\right) = (x - 1)(x + 1)(x - 2)(x + 2). $$
L'ultimo passaggio usa due volte la differenza di quadrati. La stessa idea scompone $(x + 1)^2 + 3(x + 1) + 2$: con $t = x + 1$ si ha $t^2 + 3t + 2 = (t + 1)(t + 2) = (x + 2)(x + 3)$.

## Quando non esiste nessuna coppia

Non tutti i trinomi si scompongono con i numeri interi. Per $x^2 + 3x + 5$ le coppie con prodotto 5 sono $(1, 5)$ e $(-1, -5)$, con somme 6 e $-6$. Nessuna delle due somme è 3, quindi non esistono due numeri interi $p$ e $q$ adatti. L'elenco è finito, quindi questa è una dimostrazione. Nella Sezione 5 dimostriamo lo stesso per $x^2 + x + 1$, e il Capitolo 8 dà un criterio per ogni trinomio.

::: check chk:fac-trinomials
1. Scomponi $x^2 + 8x + 15$, $x^2 - 10x + 21$ e $x^2 + 4x - 21$.
2. Scomponi $y^2 - y - 30$ e $x^2 - 7xy + 12y^2$.
3. Scomponi completamente $x^4 - 10x^2 + 9$.
4. Per quali numeri interi $b$ l'espressione $x^2 + bx + 6$ si scompone con i numeri interi?
:::
