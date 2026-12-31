---
title: La notazione O, Ω e Θ
source: content/D1-discrete-mathematics/16-asymptotics/02-big-o.md
source_hash: "817db619"
translator: agent
reviewed_by: ""
---

Supponi che un algoritmo richieda $T(n) = 3n^2 + 5n + 7$ passi. Su una macchina più veloce ogni passo dura meno e un altro compilatore potrebbe trasformare il 3 in un 2. Il termine $3n^2$ è quello che conta per $n$ grande: per $n = 1000$ vale 3 000 000, mentre $5n + 7$ vale 5007. Ciò che resta uguale su ogni macchina è che $T(n)$ cresce come $n^2$.

## O grande

In questa sezione $f$ e $g$ sono successioni di numeri reali, $f(n)$ e $g(n)$ per i numeri naturali $n$. Possono essere non definite o negative per qualche $n$ piccolo, come $\log_2 n$ per $n = 0$, poiché solo i valori grandi di $n$ contano.

::: definition def:big-o (O grande)
Scriviamo $f(n) = O(g(n))$ e diciamo che $f$ è **O grande** di $g$ se esistono un numero reale $C > 0$ e un numero naturale $n_0$ tali che
$$ |f(n)| \le C \, |g(n)| \qquad \text{per ogni } n \ge n_0 . $$ {#eq:asy-big-o}
:::

::: lean def:big-o
:::

La @fig:big-o-definition mostra l'idea. La costante $C$ assorbe le differenze tra le macchine e $n_0$ ci permette di ignorare gli input piccoli.

::: figure fig:big-o-definition {fig=d1-big-o-definition width=0.9}
Il significato di $f(n) = O(g(n))$. La successione $f$ (punti) può stare sopra $g$ per $n$ piccolo e anche sopra $Cg$. Da $n_0$ in poi resta sotto $Cg$ (la curva tratteggiata).
:::

Per dimostrare che $f(n) = O(g(n))$, trovi una coppia $C$, $n_0$ che funziona. Va bene qualsiasi coppia: non deve essere la migliore.

::: example ex:asy-quadratic (Un polinomio di secondo grado)
Sia $T(n) = 3n^2 + 5n + 7$. Per $n \ge 1$ si ha $n \le n^2$ e $1 \le n^2$, quindi
$$ T(n) \le 3n^2 + 5n^2 + 7n^2 = 15 n^2 . $$
Quindi $T(n) = O(n^2)$ con $C = 15$ e $n_0 = 1$. Una costante più piccola richiede un $n_0$ più grande. Per esempio, $T(n) \le 4n^2$ vale quando $n^2 \ge 5n + 7$, il che è vero per $n \ge 7$ ($49 \ge 42$) e falso per $n = 6$ ($36 < 37$). Quindi anche $C = 4$ e $n_0 = 7$ funzionano.
:::

Per dimostrare che $f(n) = O(g(n))$ è falso, mostri che nessuna coppia funziona.

::: example ex:asy-not-big-o (Il quadrato non è O(n))
Supponi che $n^2 \le C n$ per ogni $n \ge n_0$. Dividi per $n$: si ha $n \le C$ per ogni $n \ge n_0$. Questo è falso per $n = \max(n_0, \lceil C \rceil + 1)$. Quindi $n^2$ non è $O(n)$.
:::

Il segno $=$ in $f(n) = O(g(n))$ è una tradizione e non è un'uguaglianza. Vale $n = O(n^2)$ e $n^2 = O(n^2)$, ma non $n = n^2$. Leggi $O(g(n))$ come «una qualche funzione che è al più una costante per $|g(n)|$ per $n$ grande» e leggi il segno $=$ come «è». L'enunciato ha senso solo da sinistra a destra: $O(n) = n$ non si scrive. In questo libro $O$ per successioni si riferisce sempre a $n \to \infty$.

## Omega grande e Theta grande

La O grande dà una stima dall'alto. Altri due simboli danno una stima dal basso e le due stime insieme.

::: definition def:big-omega (Omega grande)
Scriviamo $f(n) = \Omega(g(n))$ e diciamo che $f$ è **Omega grande** di $g$ se esistono un numero reale $c > 0$ e un numero naturale $n_0$ tali che $|f(n)| \ge c \, |g(n)|$ per ogni $n \ge n_0$.
:::

::: lean def:big-omega
:::

::: definition def:big-theta (Theta grande)
Scriviamo $f(n) = \Theta(g(n))$ e diciamo che $f$ è **Theta grande** di $g$, se $f(n) = O(g(n))$ e $f(n) = \Omega(g(n))$. Esistono quindi $c > 0$, $C > 0$ e $n_0$ tali che
$$ c \, |g(n)| \le |f(n)| \le C \, |g(n)| \qquad \text{per ogni } n \ge n_0 . $$
:::

::: lean def:big-theta
:::

Quindi $f(n) = \Omega(g(n))$ esattamente quando $g(n) = O(f(n))$: prendi $C = 1/c$. E $f(n) = \Theta(g(n))$ dice che $f$ e $g$ hanno la stessa crescita, a meno di fattori costanti. Nell'@ex:asy-quadratic, $T(n) \ge 3n^2$ per ogni $n$, quindi $T(n) = \Theta(n^2)$.

::: pitfall pit:asy-big-o-is-not-theta (O è solo una stima dall'alto)
L'enunciato «l'ordinamento per inserimento richiede $O(n^2)$ passi» è vero, e lo è anche «la ricerca binaria richiede $O(n^2)$ passi». Il secondo enunciato è debole, poiché la ricerca binaria richiede $O(\log n)$ passi. Quando vuoi dire che un costo cresce esattamente come $g$, scrivi $\Theta(g)$.
:::

## Le regole

Con poche regole si ottiene la maggior parte dei risultati senza scrivere le costanti.

::: theorem thm:big-o-rules (Regole per O)
Siano $f_1(n) = O(g_1(n))$ e $f_2(n) = O(g_2(n))$ e sia $a$ un numero reale.

1. $a f_1(n) = O(g_1(n))$.
2. $f_1(n) + f_2(n) = O(|g_1(n)| + |g_2(n)|)$. Se $|g_1(n)| \le |g_2(n)|$ per ogni $n$ grande, allora $f_1(n) + f_2(n) = O(g_2(n))$.
3. $f_1(n) f_2(n) = O(g_1(n) g_2(n))$.
4. Se $g_1(n) = O(h(n))$, allora $f_1(n) = O(h(n))$.
5. Se $|u(k)| \le C v(k)$ per ogni $k \ge 1$, con una costante $C$, allora $\sum_{k=1}^{n} u(k) = O\bigl( \sum_{k=1}^{n} v(k) \bigr)$.
:::

::: proof
Lasciamo la dimostrazione all'@exr:asy-big-o-rules.
:::

::: lean thm:big-o-rules
:::

La regola 2 dice che in una somma il termine più grande prevale. La regola 5 ti permette di stimare un ciclo termine per termine, ma nota che la costante $C$ deve essere la stessa per ogni $k$.

::: corollary cor:asy-polynomial (Polinomi)
Sia $p(n) = a_d n^d + a_{d-1} n^{d-1} + \dots + a_0$ con coefficienti reali e $a_d > 0$. Allora $p(n) = \Theta(n^d)$.
:::

::: proof
Ogni termine soddisfa $a_k n^k = O(n^d)$, per la regola 1 e poiché $n^k \le n^d$ per $n \ge 1$. Per la regola 2, $p(n) = O(n^d)$. Per la stima dal basso, sia $A = |a_0| + \dots + |a_{d-1}|$. Per $n \ge 1$ si ha $|a_k n^k| \le |a_k| n^{d-1}$ quando $k < d$, quindi
$$ p(n) \ge a_d n^d - A n^{d-1} = n^{d-1} (a_d n - A) \ge \tfrac{a_d}{2} n^d $$
non appena $n \ge 2A / a_d$.
:::

::: lean cor:asy-polynomial
:::

## Somme

Nei cicli i costi si sommano, quindi spesso ci serve la crescita di una somma.

::: proposition prop:asy-power-sum (Somme di potenze)
Per ogni numero naturale $d$,
$$ \sum_{k=1}^{n} k^d = \Theta(n^{d+1}) . $$
:::

::: proof
Ognuno degli $n$ termini è al più $n^d$, quindi la somma è al più $n^{d+1}$. Per la stima dal basso, tieni solo i termini con $k \ge n/2$. Ce ne sono almeno $n/2$ e ciascuno è almeno $(n/2)^d$. Quindi la somma è almeno $(n/2)^{d+1} = 2^{-d-1} n^{d+1}$.
:::

::: lean prop:asy-power-sum
:::

Il trucco della stima dal basso, cioè tenere la metà superiore dei termini, funziona per molte somme. I valori esatti $\sum k = n(n+1)/2$ e $\sum k^2 = n(n+1)(2n+1)/6$ sono coerenti con la proposizione.

::: example ex:asy-all-pairs (Un doppio ciclo)
Un programma confronta ogni coppia $i < j$ di $n$ elementi:

```text
for i = 0, ..., n-1:
    for j = i+1, ..., n-1:
        compare item i with item j
```

Il ciclo interno viene eseguito $n - 1 - i$ volte, quindi il numero di confronti è $\sum_{i=0}^{n-1} (n - 1 - i) = \binom{n}{2} = \Theta(n^2)$. La regola 5 dà la stima dall'alto senza alcun calcolo: al più $n$ passaggi del ciclo interno per ciascuno degli $n$ valori di $i$.
:::

::: check chk:asy-big-o
1. Trova costanti $C$ e $n_0$ tali che $2n^3 + 10 n^2 \le C n^3$ per $n \ge n_0$. Trova una seconda coppia con $C < 3$.
2. È vero che $2^{n+1} = O(2^n)$? È vero che $2^{2n} = O(2^n)$?
3. Dimostra che $f(n) = \Theta(g(n))$ equivale a $g(n) = \Theta(f(n))$.
:::
