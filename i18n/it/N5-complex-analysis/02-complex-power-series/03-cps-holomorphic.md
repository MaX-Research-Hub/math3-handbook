---
title: Le serie di potenze sono olomorfe
source: content/N5-complex-analysis/02-complex-power-series/03-cps-holomorphic.md
source_hash: "603f8898"
translator: agent
reviewed_by: ""
---

Una funzione $f$ su un insieme aperto $U \subseteq \mathbb{C}$ è [[complex-differentiable|derivabile in senso complesso]] in $z \in U$ quando il rapporto incrementale $(f(z + h) - f(z))/h$ ha un limite quando il numero complesso $h \ne 0$ tende a $0$ (@def:hol-complex-differentiable). È una [[holomorphic-function|funzione olomorfa]] su $U$ quando è derivabile in senso complesso in ogni punto di $U$ (@def:hol-holomorphic). Questa sezione dimostra che la somma di una serie di potenze è olomorfa nel suo disco di convergenza. La sua derivata è la somma della serie derivata termine a termine, come per le serie di potenze reali in N1 (@thm:power-series-differentiable).

## La serie derivata

La serie $\sum_{n \ge 1} n a_n (z - c)^{n-1}$ è la serie derivata dell'@eq:cps-power-series. Il suo raggio è quello della serie originale.

::: lemma lem:cps-derived-radius (La serie derivata ha lo stesso raggio)
Le serie $\sum a_n (z - c)^n$, $\sum_{n \ge 1} n a_n (z - c)^{n-1}$ e $\sum_{n \ge 2} n(n - 1) a_n (z - c)^{n-2}$ hanno lo stesso raggio di convergenza.
:::

::: proof
Moltiplicare una serie per $z - c$ non cambia l'insieme dei punti $z \ne c$ in cui converge, quindi la serie derivata ha il raggio di $\sum n a_n (z - c)^n$. Poiché $n^{1/n} = e^{(\ln n)/n} \to 1$, si ottiene
$$ \limsup_{n \to \infty} |n a_n|^{1/n} = \limsup_{n \to \infty} n^{1/n} |a_n|^{1/n} = \limsup_{n \to \infty} |a_n|^{1/n} , $$
e il @thm:cps-cauchy-hadamard dà lo stesso raggio. La seconda serie derivata è la serie derivata della prima.
:::

::: lean lem:cps-derived-radius
:::

## Derivazione termine a termine

La dimostrazione per le serie reali in N1 usava il teorema di Lagrange, che non ha una forma con uguaglianza per le funzioni complesse. Usiamo al suo posto la formula binomiale.

::: theorem thm:cps-holomorphic (Le serie di potenze sono olomorfe)
Sia $f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n$ con raggio di convergenza $R > 0$. Allora $f$ è olomorfa nel disco $D(c, R)$ e
$$ f'(z) = \sum_{n=1}^{\infty} n a_n (z - c)^{n-1} \qquad \text{per } |z - c| < R . $$ {#eq:cps-derived}
:::

::: proof
Prendiamo $c = 0$ e sia $g(z)$ la somma della serie derivata, che converge su $D(0, R)$ per il @lem:cps-derived-radius. Fissa $z$ con $|z| < R$, scegli $r$ con $|z| < r < R$ e poni $0 < |h| \le r - |z|$. Per la formula binomiale,
$$ (z + h)^n - z^n - n z^{n-1} h = \sum_{k=2}^{n} \binom{n}{k} z^{n-k} h^k . $$
Per $k \ge 2$ si ha $\binom{n}{k} = \frac{n(n-1)}{k(k-1)} \binom{n-2}{k-2} \le \frac{n(n-1)}{2} \binom{n-2}{k-2}$. Quindi il modulo del secondo membro è al più
$$ \frac{n(n-1)}{2} |h|^2 \sum_{j=0}^{n-2} \binom{n-2}{j} |z|^{n-2-j} |h|^{j} = \frac{n(n-1)}{2} |h|^2 \big( |z| + |h| \big)^{n-2} \le \frac{n(n-1)}{2} |h|^2 r^{n-2} . $$
Moltiplica per $a_n$, somma su $n$ e dividi per $h$:
$$ \left| \frac{f(z + h) - f(z)}{h} - g(z) \right| \le \frac{|h|}{2} \sum_{n=2}^{\infty} n(n - 1) |a_n| r^{n-2} . $$
La somma a destra è finita, poiché la serie derivata seconda converge assolutamente in $r < R$ (@lem:cps-derived-radius). Quindi il primo membro tende a $0$ per $h \to 0$, e $f'(z) = g(z)$.
:::

::: lean thm:cps-holomorphic
:::

La serie derivata è a sua volta una serie di potenze con raggio $R$. Quindi possiamo applicare di nuovo il teorema, quante volte vogliamo.

::: corollary cor:cps-smooth (Tutte le derivate)
La somma $f$ di una serie di potenze con raggio $R > 0$ ha derivate complesse di ogni ordine su $D(c, R)$, e
$$ f^{(k)}(z) = \sum_{n=k}^{\infty} n(n - 1) \cdots (n - k + 1) \, a_n (z - c)^{n-k} . $$
:::

::: lean cor:cps-smooth
:::

I coefficienti sono i valori di queste derivate nel centro, divisi per i fattoriali, e quindi la somma determina i suoi coefficienti.

::: proposition prop:cps-coefficients (I coefficienti)
Sia $f(z) = \sum a_n (z - c)^n$ con raggio $R > 0$.

1. Per ogni $n$, $a_n = f^{(n)}(c)/n!$.
2. Sia $g(z) = \sum b_n (z - c)^n$ con raggio positivo. Supponi che $f(z_k) = g(z_k)$ per una successione di punti $z_k \ne c$ con $z_k \to c$. Allora $a_n = b_n$ per ogni $n$.
:::

::: proof
Poni $z = c$ nel @cor:cps-smooth. Tutti i termini con $n > k$ si annullano, e il termine con $n = k$ è $k! \, a_k$. Questo dimostra il punto 1.

Per il punto 2, poni $d_n = a_n - b_n$ e supponi che qualche $d_n$ non sia $0$. Sia $m$ il più piccolo di tali $n$. Intorno a $c$,
$$ f(z) - g(z) = (z - c)^m \, q(z) , \qquad q(z) = \sum_{n=m}^{\infty} d_n (z - c)^{n-m} . $$
La serie di potenze $q$ ha raggio positivo, quindi è continua in $c$, e $q(c) = d_m \ne 0$. Quindi $q(z) \ne 0$ per $z$ vicino a $c$. Per $z \ne c$ vicino a $c$ si ottiene $f(z) \ne g(z)$, il che contraddice $f(z_k) = g(z_k)$ per $k$ sufficientemente grande.
:::

::: lean prop:cps-coefficients
:::

Il punto 2 è più forte del teorema di unicità (@cor:ps-uniqueness). Il Capitolo 4 la estende alle regioni, come teorema d'identità.

::: pitfall pit:cps-real-series
Una serie di potenze reale con raggio $R$ è la restrizione di una serie di potenze complessa con gli stessi coefficienti, che converge nel disco $D(c, R)$. Quindi la somma reale si estende a una funzione olomorfa nel disco. La regolarità sulla retta reale non basta per una estensione di questo tipo. La funzione reale $e^{-1/x^2}$, con valore $0$ in $0$, è regolare ma non ammette in $0$ una serie di potenze che le sia uguale. La sua estensione $e^{-1/z^2}$ non è limitata vicino a $0$, poiché vale $e^{1/t^2}$ in $z = it$.
:::

::: check chk:cps-holomorphic
1. Trova la somma di $\sum_{n \ge 1} n z^{n-1}$ su $|z| < 1$ derivando la serie geometrica.
2. Sia $f(z) = \sum_{n \ge 0} z^{2n}/(2n)!$. Calcola $f''(z)$ come serie e confrontala con $f$.
3. Dimostra che $f(z) = \sum_{n \ge 0} z^n/2^n$ soddisfa $f^{(5)}(0) = 120/32$ senza calcolare la somma della serie.
:::
