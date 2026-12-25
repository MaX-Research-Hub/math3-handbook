---
title: La funzione esponenziale
source: content/N1-calculus/16-elementary-functions/01-elem-exp.md
source_hash: "eea83312"
translator: agent
reviewed_by: ""
---

A scuola $e^x$ è «il numero $e$ moltiplicato per sé stesso $x$ volte». Questo ha senso per $x = 3$, e con le radici per $x = \tfrac23$, ma non per $x = \sqrt 2$. Noi partiamo dall'altro capo. Definiamo una funzione con una serie che converge per ogni $x$ reale, e deduciamo le sue regole dalla serie. Solo dopo dimostriamo che coincide con $e^x$ dove $e^x$ ha già un significato.

::: definition def:exp (La funzione esponenziale)
La **funzione esponenziale** $\exp : \mathbb{R} \to \mathbb{R}$ è
$$ \exp x = \sum_{n=0}^\infty \frac{x^n}{n!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \frac{x^4}{24} + \cdots . $$ {#eq:elem-exp-series}
:::

La serie converge assolutamente per ogni $x$. Per $x = 0$ si ha $1 + 0 + 0 + \cdots = 1$. Per $x \ne 0$, i termini $a_n = |x|^n/n!$ hanno rapporto $a_{n+1}/a_n = |x|/(n + 1) \to 0$, quindi $\sum a_n$ converge per il @thm:ratio-test. Quindi $\exp$ è definita su tutto $\mathbb{R}$, e $\exp 0 = 1$.

Le somme parziali $P_n(x) = \sum_{k=0}^n x^k/k!$ sono polinomi. La @fig:elem-exp-partial-sums mostra come si avvicinano a $\exp$. Vicino a 0 pochi termini bastano. Lontano da 0 ce ne vogliono molti, perché i termini $|x|^k/k!$ prima crescono e cominciano a calare solo quando $k > |x|$.

::: figure fig:elem-exp-partial-sums {fig=n1-exp-partial-sums width=1}
Le somme parziali $P_1, P_2, P_3$ e $P_6$ della serie esponenziale (nero) e $\exp$ (colore) su $[-4, 3]$. Vicino a 0 coincidono tutte con $\exp$. $P_6$ è vicina a $\exp$ sulla maggior parte della finestra, ma in $x = -4$ vale $2.16$, mentre $\exp(-4) = 0.018$.
:::

## La regola di addizione

La proprietà principale di $\exp$ trasforma una somma in un prodotto. Il Capitolo 4 ha già fatto il lavoro nell'@ex:ser-cauchy-exp, con il prodotto di Cauchy.

::: theorem thm:exp-add (Regola di addizione)
Per ogni $x$ e $y$ reali,
$$ \exp(x + y) = \exp x \cdot \exp y . $$ {#eq:elem-exp-add}
:::

::: proof
Entrambe le serie convergono assolutamente, quindi per il @thm:cauchy-product il loro prodotto è la somma del prodotto di Cauchy $\sum c_n$, con
$$ c_n = \sum_{k=0}^n \frac{x^k}{k!} \cdot \frac{y^{n-k}}{(n-k)!} = \frac{1}{n!} \sum_{k=0}^n \binom{n}{k} x^k y^{n-k} = \frac{(x + y)^n}{n!} , $$
per il teorema del binomio. La somma di questi $c_n$ è $\exp(x + y)$.
:::

::: lean thm:exp-add
:::

Dall'@eq:elem-exp-add, e da nient'altro, seguono molti fatti.

::: proposition prop:elem-exp-positive (Segno e ordine)
1. $\exp x \cdot \exp(-x) = 1$, quindi $\exp x \ne 0$ e $\exp(-x) = 1/\exp x$.
2. $\exp x > 0$ per ogni $x$, e $\exp x \ge 1 + x$ per ogni $x$.
3. $\exp$ è strettamente crescente su $\mathbb{R}$.
4. $\exp(n x) = (\exp x)^n$ per ogni intero $n$.
:::

::: proof
1. Per il @thm:exp-add, $\exp x \cdot \exp(-x) = \exp 0 = 1$.
2. Per $x \ge 0$ tutti i termini della serie sono almeno 0, quindi $\exp x \ge 1 + x \ge 1 > 0$. Per $x < 0$, $\exp x = 1/\exp(-x) > 0$. Per la disuguaglianza con $x < 0$: se $x \le -1$, allora $1 + x \le 0 < \exp x$. Se $-1 < x < 0$, i termini dopo $1 + x$ sono $x^2/2 + x^3/6 + \cdots$, una serie a segni alterni i cui termini decrescono in valore assoluto. Per il @thm:alternating-series-test la sua somma sta tra le somme parziali $x^2/2$ e $x^2/2 + x^3/6 = \tfrac{x^2}{6}(3 + x) > 0$, quindi è positiva.
3. Sia $h > 0$. Allora $\exp h \ge 1 + h > 1$, quindi $\exp(x + h) = \exp x \cdot \exp h > \exp x$, poiché $\exp x > 0$.
4. Per $n \ge 0$ si procede per induzione su $n$ con il @thm:exp-add. Per $n < 0$ si usa il punto 1.
:::

## Il valore in 1 è e

Il Capitolo 3 ha definito il numero di Eulero come $e = \lim (1 + 1/n)^n$ (@def:euler-number). La serie dà lo stesso numero, e molto più rapidamente.

::: proposition prop:elem-exp-one (exp 1 = e)
$$ \exp 1 = \sum_{k=0}^\infty \frac{1}{k!} = e . $$
:::

::: proof
Sia $e_n = (1 + 1/n)^n$. Il teorema del binomio dà
$$ e_n = \sum_{k=0}^n \binom{n}{k} \frac{1}{n^k} = \sum_{k=0}^n \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n - 1}{n} \cdots \frac{n - k + 1}{n} = \sum_{k=0}^n \frac{1}{k!} \Bigl(1 - \frac1n\Bigr) \cdots \Bigl(1 - \frac{k - 1}{n}\Bigr) . $$ {#eq:elem-en-binomial}
Ogni fattore $1 - j/n$ sta in $[0, 1]$, quindi $e_n \le \sum_{k=0}^n 1/k! \le \exp 1$. Passando al limite, $e \le \exp 1$.

Per l'altro verso fissiamo $m$. Per $n \ge m$, togliamo dall'@eq:elem-en-binomial i termini con $k > m$, che sono almeno 0. Quindi
$$ e_n \ge \sum_{k=0}^m \frac{1}{k!} \Bigl(1 - \frac1n\Bigr) \cdots \Bigl(1 - \frac{k - 1}{n}\Bigr) . $$
Il membro di destra è una somma finita, e ogni fattore tende a 1 al crescere di $n$. Per il @thm:limit-algebra, e poiché i limiti preservano le disuguaglianze non strette, $e \ge \sum_{k=0}^m 1/k!$. Ciò vale per ogni $m$, quindi $e \ge \exp 1$.
:::

Le somme parziali di $\sum 1/k!$ si avvicinano in fretta a $e$. La somma fino a $k = 5$ è $2.716667$, con un errore di $1.6 \times 10^{-3}$; fino a $k = 10$ è $2.7182818011$, con un errore di $2.7 \times 10^{-8}$; fino a $k = 14$ l'errore è $8.2 \times 10^{-13}$. Confronta $e_{1000} = 2.71692$, che ha solo due cifre decimali esatte.

Ora $\exp$ coincide con le potenze di $e$ che si definiscono a scuola. Per il punto 4 della @prop:elem-exp-positive, $\exp n = e^n$ per ogni intero $n$. Per un razionale $p/q$ con $q \ge 1$, il punto 4 dà $(\exp(p/q))^q = \exp p = e^p$. Quindi $\exp(p/q)$ è un numero positivo la cui $q$-esima potenza è $e^p$. Per il @thm:reals-nth-root esiste un solo tale numero, $e^{p/q}$. Quindi
$$ \exp r = e^r \quad\text{per ogni razionale } r . $$ {#eq:elem-exp-rational}
Per $x$ irrazionale non esiste un significato precedente di $e^x$, e noi prendiamo $\exp x$ come sua definizione. D'ora in poi $e^x$ e $\exp x$ sono due nomi per un'unica funzione. La Sezione 3 estende tutto a basi qualsiasi.

## La derivata

::: theorem thm:exp-derivative (La derivata di exp)
$\exp$ è derivabile su $\mathbb{R}$, e $\exp' = \exp$.
:::

::: proof
Prima in 0. Per $0 < |h| \le 1$,
$$ |\exp h - 1 - h| = \Bigl| \sum_{k=2}^\infty \frac{h^k}{k!} \Bigr| \le h^2 \sum_{k=2}^\infty \frac{|h|^{k-2}}{k!} \le h^2 \sum_{k=2}^\infty \frac{1}{k!} = h^2 (e - 2) < h^2 , $$ {#eq:elem-exp-near-zero}
per la @prop:elem-exp-one e $e < 3$ dall'@eq:cpl-e-bounds. Dividendo per $|h|$: $|(\exp h - 1)/h - 1| < |h|$, quindi $(\exp h - 1)/h \to 1$ per $h \to 0$. In un punto $x$ qualsiasi, il @thm:exp-add dà
$$ \frac{\exp(x + h) - \exp x}{h} = \exp x \cdot \frac{\exp h - 1}{h} \to \exp x . $$
:::

Lo stesso risultato segue dal @thm:power-series-differentiable del Capitolo 15, che deriva una serie di potenze termine a termine: la derivata di $\sum x^n/n!$ è $\sum n x^{n-1}/n! = \sum x^{n-1}/(n-1)!$, la stessa serie. La dimostrazione diretta qui sopra mostra l'idea in un solo caso. Poiché una funzione derivabile è continua, $\exp$ è continua.

::: proposition prop:elem-exp-image (L'immagine di exp)
$\exp x \to \infty$ per $x \to \infty$, e $\exp x \to 0$ per $x \to -\infty$. L'immagine di $\exp$ è $(0, \infty)$.
:::

::: proof
$\exp x \ge 1 + x$ dà il primo limite, e $\exp x = 1/\exp(-x)$ dà il secondo. L'immagine è un intervallo per il @cor:int-image-interval, è contenuta in $(0, \infty)$ e contiene numeri grandi quanto si vuole e vicini a 0 quanto si vuole. Quindi è $(0, \infty)$.
:::

::: check chk:elem-exp
1. Calcola $P_4(1)$ e $P_4(-1)$, e confrontali con $e = 2.71828$ e $1/e = 0.36788$.
2. Usa il @thm:exp-add per dimostrare che $\exp(x - y) = \exp x / \exp y$.
3. Trova la derivata di $\exp(3x^2)$ e di' quale regola usi.
:::
