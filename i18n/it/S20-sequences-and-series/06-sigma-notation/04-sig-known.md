---
title: "Somme che già conosci"
source: content/S20-sequences-and-series/06-sigma-notation/04-sig-known.md
source_hash: "b2c8c79d"
translator: agent
reviewed_by: ""
---

Nei Capitoli 3 e 5 e in S18 abbiamo trovato le formule di alcune somme. Con il simbolo $\sum$ diventano righe brevi, e con le regole della @sec:sig-rules danno molte altre somme.

## Una breve tabella

| somma | valore | dove |
|---|---|---|
| $\displaystyle\sum_{k=1}^{n} 1$ | $n$ | @prop:sig-constant |
| $\displaystyle\sum_{k=1}^{n} k$ | $\dfrac{n(n + 1)}{2}$ | @prop:gau-first-n |
| $\displaystyle\sum_{k=1}^{n} (2k - 1)$ | $n^2$ | @prop:gau-odd |
| $\displaystyle\sum_{k=0}^{n-1} r^k$, $r \ne 1$ | $\dfrac{r^n - 1}{r - 1}$ | @prop:cmpd-sum |

L'ultima riga è la somma di potenze di S18. Il Capitolo 5 chiama una somma di questo tipo [[geometric-sum|serie geometrica]] (@thm:gsm-sum) e la usa per i risparmi e i prestiti. Per $r = 2$ dà $\sum_{k=0}^{n-1} 2^k = 2^n - 1$, la somma dei raddoppi della @prop:dbl-sum. Nota da dove inizia l'indice. La somma $\sum_{k=0}^{n-1} r^k$ ha gli $n$ termini $1, r, \dots, r^{n-1}$. La somma $\sum_{k=1}^{n} r^k$ ha gli $n$ termini $r, r^2, \dots, r^n$, ed è $r$ volte la prima somma.

## Termini lineari

Ogni termine di una [[arithmetic-sequence|progressione aritmetica]] è $a_k = a_1 + (k - 1)d$. Quindi le regole danno una terza dimostrazione del @thm:gau-sum:
$$ \sum_{k=1}^{n} \left(a_1 + (k - 1)d\right) = n a_1 + d \sum_{k=1}^{n} (k - 1) = n a_1 + d \cdot \frac{(n - 1)n}{2}. $$
Qui $\sum_{k=1}^{n} (k - 1) = \sum_{j=0}^{n-1} j$ per uno spostamento dell'indice, e il termine $j = 0$ non aggiunge niente. Con le regole non c'è bisogno di ricordare la formula per una serie aritmetica. Spezziamo il termine in una parte costante e una parte con $k$, come nella @fig:sig-linear.

::: figure fig:sig-linear {fig=s20-sig-linear width=0.65}
I termini $3k + 2$ da $k = 1$ a 5 come barre. Ogni barra ha una base chiara di altezza 2 e una parte scura di altezza $3k$. Le basi formano un rettangolo di $5 \cdot 2 = 10$, e le parti scure formano tre scale di $1 + 2 + 3 + 4 + 5 = 15$. Il totale è $10 + 45 = 55$.
:::

::: example ex:sig-arith-again (File di posti)
Una sala ha 25 file. La fila $k$ ha $14 + 2k$ posti. In tutto i posti sono
$$ \sum_{k=1}^{25} (14 + 2k) = 25 \cdot 14 + 2 \cdot \frac{25 \cdot 26}{2} = 350 + 650 = 1000. $$
:::

## Termini misti

Un termine può mescolare i tipi della tabella. Dividilo in parti e usa una riga della tabella per ogni parte.

::: example ex:sig-mixed (Potenze e numeri interi)
Calcola $\sum_{k=1}^{10} \left(2^k + 4k\right)$. Per la @prop:sig-add,
$$ \sum_{k=1}^{10} 2^k + 4\sum_{k=1}^{10} k. $$
La prima somma è $2 + 4 + \dots + 1024 = 2\sum_{k=0}^{9} 2^k = 2(2^{10} - 1) = 2046$. La seconda parte è $4 \cdot 55 = 220$. Il totale è 2266.
:::

## Somme con una risposta di secondo grado

Nel Capitolo 3, la @prop:gau-quadratic ha mostrato che le somme di una progressione aritmetica seguono una regola $S_n = pn^2 + qn$. Con le regole lo si ritrova in una riga. Se $a_k = ck + e$, allora
$$ \sum_{k=1}^{n} (ck + e) = c \cdot \frac{n(n + 1)}{2} + en = \frac{c}{2} n^2 + \left(\frac{c}{2} + e\right) n. $$

::: example ex:sig-find-n (Quanti termini?)
Per quale $n$ si ha $\sum_{k=1}^{n} (2k + 3) = 165$? Per le regole, la somma è $n(n + 1) + 3n = n^2 + 4n$. Quindi $n^2 + 4n - 165 = 0$, cioè $(n - 11)(n + 15) = 0$. Solo $n = 11$ è un numero intero maggiore o uguale a 1. Verifica: i termini $5, 7, \dots, 25$ danno $\frac{11(5 + 25)}{2} = 165$.

Per la somma 160 l'equazione è $n^2 + 4n - 160 = 0$, con le soluzioni $-2 \pm \sqrt{164}$. Non sono numeri interi, quindi nessun $n$ dà la somma 160. Le somme passano da 140 per $n = 10$ a 165 per $n = 11$.
:::

La tabella non ha ancora una riga per $\sum k^2$ o $\sum k^3$. Il Capitolo 9 trova queste somme. Allora le regole danno la somma di ogni polinomio in $k$.

::: check chk:sig-known
1. Calcola $\sum_{k=1}^{40} (5k - 2)$.
2. Calcola $\sum_{k=0}^{7} 3^k$.
3. Calcola $\sum_{k=1}^{6} \left(2^{k-1} - k\right)$.
4. Per quale $n$ si ha $\sum_{k=1}^{n} (2k + 3) = 96$?
:::
