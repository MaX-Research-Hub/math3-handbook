---
title: Quattro operatori
source: content/N7-functional-analysis/03-bounded-operators/01-bop-examples.md
source_hash: "54a228c4"
translator: agent
reviewed_by: ""
---

N3 ha definito un'applicazione lineare limitata $T \colon X \to Y$ tra spazi normati con una costante $\lVert T x \rVert \le C \lVert x \rVert$ (@def:nsp-bounded-operator). Lo chiamiamo anche operatore limitato e scriviamo $B(X, Y)$ per lo spazio di queste applicazioni e $B(X)$ per $B(X, X)$. N3 lo indicava con $L(X, Y)$. Questa sezione definisce i quattro operatori del libro e li calcola su alcune funzioni e successioni.

## Operatori integrali

Molti operatori dell'analisi integrano una funzione contro una funzione di due variabili.

::: definition def:bop-integral-operator (Operatore integrale)
Siano $I$ e $J$ intervalli e sia $k$ una funzione misurabile su $J \times I$. Supponi che per ogni $f \in L^2(I)$ l'integrale
$$ (T_k f)(x) = \int_I k(x, y) \, f(y) \, dy $$
converga assolutamente per quasi ogni $x \in J$, e che $T_k$ sia un operatore limitato da $L^2(I)$ a $L^2(J)$. Allora $T_k$ è l'**operatore integrale** con nucleo $k$.
:::

::: lean def:bop-integral-operator
:::

La parola «nucleo» ha due significati in questo capitolo. Il nucleo di un operatore integrale è la funzione $k$, e il nucleo di un'applicazione lineare $T$ è il sottospazio $\ker T = \{ x : T x = 0 \}$. La Sezione 3.2 mostra che ogni $k \in L^2([0, 1]^2)$ determina un operatore integrale su $L^2[0, 1]$ (@prop:bop-kernel-bound).

::: definition def:bop-volterra (Operatore di Volterra)
L'**operatore di Volterra** è l'operatore $V$ su $L^2[0, 1]$ dato da
$$ (V f)(x) = \int_0^x f(y) \, dy . $$
È l'operatore integrale con nucleo $k(x, y) = 1$ per $y < x$ e $k(x, y) = 0$ per $y \ge x$.
:::

::: lean def:bop-volterra
:::

Per la disuguaglianza di Cauchy-Schwarz, $|V f(x)| \le \sqrt{x} \, \lVert f \rVert$, quindi $V f$ è una funzione continua con $V f(0) = 0$. Ogni applicazione di $V$ alza di uno il grado di un monomio:
$$ V 1 = x , \qquad V^2 1 = \frac{x^2}{2} , \qquad V^n 1 = \frac{x^n}{n!} . $$
Le funzioni $V^n 1$ tendono a $0$ più rapidamente di $\lambda^n$ per ogni $\lambda > 0$. La Sezione 3.3 mostra che questo decadimento vale per $V^n f$ con ogni $f$ e lo usa per invertire $I - V$.

L'operatore della corda è l'operatore integrale $K$ su $L^2[0, 1]$ con nucleo
$$ k(x, y) = \min(x, y) - x y = \begin{cases} y (1 - x), & y \le x, \\ x (1 - y), & y > x . \end{cases} $$
Il nucleo è $0$ sui lati del quadrato, è simmetrico e raggiunge il suo valore massimo nel punto $(\frac12, \frac12)$, dove vale $\frac14$. La @fig:bop-kernel mostra le sue curve di livello. Ognuna è formata da due archi di iperbole, $y (1 - x) = c$ sotto la diagonale e $x (1 - y) = c$ sopra.

::: figure fig:bop-kernel {fig=n7-bop-kernel width=0.6}
Le curve di livello $\min(x, y) - x y = c$ del nucleo di $K$ sul quadrato unitario, per $c = 0.02, 0.06, \dots, 0.22$. Il nucleo è massimo in $(\frac12, \frac12)$, vale $0$ sui lati e ha una cresta lungo la diagonale.
:::

Per una funzione continua $f$, la funzione $u = K f$ è
$$ u(x) = (1 - x) \int_0^x y \, f(y) \, dy + x \int_x^1 (1 - y) \, f(y) \, dy . $$
Allora $u(0) = u(1) = 0$. Deriva due volte. In $u'$ i termini che vengono dagli estremi variabili si cancellano, e $u''(x) = -x f(x) - (1 - x) f(x) = -f(x)$. Quindi $u = K f$ risolve $-u'' = f$ con $u(0) = u(1) = 0$, il problema della corda. Per $f = 1$ si ha $K 1 = x (1 - x)/2$.

## Shift e moltiplicazioni

Gli operatori più semplici sulle successioni spostano i termini.

::: definition def:bop-shift (Operatore di shift)
Sia $1 \le p \le \infty$. La **shift a destra** $S$ e la **shift a sinistra** $S^*$ su $\ell^p$ sono
$$ S (x_1, x_2, x_3, \ldots) = (0, x_1, x_2, \ldots) , \qquad S^* (x_1, x_2, x_3, \ldots) = (x_2, x_3, x_4, \ldots) . $$
Ciascuno dei due è un **operatore di shift**.
:::

::: lean def:bop-shift
:::

Lo shift a destra conserva la norma, $\lVert S x \rVert_p = \lVert x \rVert_p$, mentre quello a sinistra può solo renderla più piccola. Le due applicazioni non sono inverse l'una dell'altra. $S^* S = I$, ma $S S^* x = (0, x_2, x_3, \ldots)$ sostituisce il primo termine con $0$. In $\ell^2$ le uguaglianze $\langle S x, y \rangle = \sum_k x_k y_{k+1} = \langle x, S^* y \rangle$ mostrano che $S^*$ è l'aggiunto di $S$, come per una matrice in A2 (@def:cip-adjoint). Questo spiega il simbolo.

::: example ex:bop-shift-geometric (Una successione e i suoi shift)
Sia $x = (1, \frac12, \frac14, \ldots)$, con $x_k = 2^{1-k}$. Allora $S x = (0, 1, \frac12, \ldots)$ e $S^* x = (\frac12, \frac14, \ldots) = \frac12 x$. Quindi $x$ è un autovettore di $S^*$ con autovalore $\frac12$. In $\ell^2$, $\lVert x \rVert_2^2 = \sum_{k \ge 0} 4^{-k} = \frac43$. La @fig:bop-shift mostra $x$, $S x$ e $S^* x$ come barre.
:::

::: figure fig:bop-shift {fig=n7-bop-shift width=0.8}
La successione $x_k = 2^{1-k}$ come barre in $k = 1, \dots, 8$, con il suo shift a destra $S x$ e il suo shift a sinistra $S^* x$. Lo shift a destra aggiunge uno $0$ davanti. Lo shift a sinistra elimina il primo termine e, qui, dimezza la successione.
:::

::: definition def:bop-multiplication (Operatore di moltiplicazione)
Sia $g \in L^\infty[0, 1]$. L'**operatore di moltiplicazione** $M_g$ su $L^2[0, 1]$ è $(M_g f)(x) = g(x) f(x)$. Scriviamo $M$ per $M_g$ con $g(x) = x$.
:::

::: lean def:bop-multiplication
:::

Poiché $|g f| \le \lVert g \rVert_\infty |f|$ quasi ovunque (@def:lsp-ess-sup), $\lVert M_g f \rVert \le \lVert g \rVert_\infty \lVert f \rVert$, e $M_g$ è limitato. Un operatore di moltiplicazione è l'analogo di una matrice diagonale, con i valori $g(x)$ al posto degli elementi diagonali.

## Le domande di questo capitolo

I quattro operatori sollevano cinque domande e ogni sezione ne risponde a una.

1. Qual è la norma di ciascun operatore? La Sezione 3.2 calcola le norme di $S$, $M$, $V$ e $K$ e dà il criterio di Schur per gli operatori integrali.
2. Quando un'equazione $T f = g$ ha una e una sola soluzione, con $f$ controllata da $g$? La Sezione 3.3 inverte $I - \lambda V$.
3. Com'è fatto un funzionale lineare limitato? Le Sezioni 3.4 e 3.5 rispondono per $\ell^p$, $c_0$ e $C[0, 1]$.
4. L'immagine di un operatore è chiusa? La Sezione 3.6 mostra che le immagini di $V$ e $M$ non lo sono.
5. Quando due spazi normati sono lo stesso spazio? La Sezione 3.7 mostra che è così per $\ell^2$ e $L^2[0, 1]$.

::: check chk:bop-examples
1. Calcola $V x^2$, $M x^2$ e $K x^2$.
2. Calcola $S^* S x$ e $S S^* x$ per $x = (1, 2, 3, 0, 0, \ldots)$.
3. Dimostra che $V f$ è continua per ogni $f \in L^2[0, 1]$ e che $|V f(x) - V f(y)| \le \sqrt{|x - y|} \, \lVert f \rVert$.
:::
