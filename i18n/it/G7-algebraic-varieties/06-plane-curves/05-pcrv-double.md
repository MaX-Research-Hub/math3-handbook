---
title: Punti doppi
source: content/G7-algebraic-varieties/06-plane-curves/05-pcrv-double.md
source_hash: "8d7514c2"
translator: agent
reviewed_by: ""
---

## Coordinate date da serie di potenze

Il nodo $y^2 = x^2 + x^3$ e la coppia di rette $y^2 = x^2$ dovrebbero avere la stessa singolarità nell'origine. Se $\operatorname{char} k \ne 2$, allora $1 + x$ ha una radice quadrata in $k[[x]]$. Con $X = x\sqrt{1 + x}$ l'equazione del nodo diventa $y^2 = X^2$. Quindi ammettiamo le serie di potenze come coordinate.

Sia $M = (x, y)$ l'ideale massimale di $k[[x, y]]$. Le unità sono le serie di potenze con termine costante diverso da $0$. Siano $X, Y \in M$ con parti lineari linearmente indipendenti. Allora la sostituzione $\varphi(g) = g(X, Y)$ è un automorfismo dell'anello $k[[x, y]]$. Infatti per la @prop:pcrv-invariant, la cui terza parte ha la stessa dimostrazione per le serie di potenze, $\varphi$ conserva l'ordine di ogni $g$, quindi è iniettiva. È suriettiva: dato $h$ di ordine almeno $j$, una combinazione lineare $g$ di monomi di grado $j$ soddisfa $h - \varphi(g) \in M^{j + 1}$, perché le parti lineari di $X$ e $Y$ sono indipendenti. Ripetiamo questa operazione e sommiamo i termini $g$. Anche l'inversa conserva l'ordine, quindi è una sostituzione anche lei. Chiamiamo $\varphi$ un *cambiamento formale di coordinate*.

::: definition def:pcrv-equivalent (Equivalenza formale)
Siano $f$ e $g$ polinomi non nulli con $f(p) = 0$ e $g(q) = 0$. Porta $p$ e $q$ nell'origine. I punti $p$ di $f$ e $q$ di $g$ sono **singolarità formalmente equivalenti** se esiste un cambiamento formale di coordinate $\varphi$ e un'unità $u \in k[[x, y]]$ tali che $\varphi(f) = ug$.
:::

::: lean def:pcrv-equivalent
:::

È una relazione di equivalenza, poiché i cambiamenti formali di coordinate si possono comporre e invertire. Per la @prop:pcrv-invariant punti formalmente equivalenti hanno la stessa molteplicità, e le parti più basse differiscono per un cambiamento lineare e un fattore costante. Quindi hanno lo stesso numero di rette tangenti.

## Completamento del quadrato

Sia $\operatorname{char} k \ne 2$ e sia $f$ di molteplicità $2$ nell'origine. In $y^2 + by + c$ la sostituzione $y = u - b/2$ elimina il termine lineare, e $-b/2$ è lo zero della derivata. Facciamo lo stesso con coefficienti in $k[[x]]$.

::: lemma lem:pcrv-square (Completamento del quadrato) {lean="none: the solution a of f_y(x, a(x)) = 0 needs the implicit function theorem for formal power series, which Mathlib does not have"}
Sia $\operatorname{char} k \ne 2$ e sia $f \in k[x, y]$ di molteplicità $2$ nell'origine, con un termine $cy^2$, $c \ne 0$. Esiste esattamente un $a \in k[[x]]$ con $a(0) = 0$ e $f_y(x, a(x)) = 0$, dove $f_y = \partial f/\partial y$. Con questo $a$,
$$ f(x, a(x) + u) = g(x) + e(x, u)\,u^2 , \qquad g(x) = f(x, a(x)) , $$ {#eq:pcrv-square}
dove $g \in k[[x]]$ è $0$ oppure ha ordine almeno $2$, ed $e$ è un'unità di $k[[x, u]]$.
:::

::: proof
L'anello $A = k[[x]]$ è un anello locale completo con ideale massimale $(x)$ (@prop:acmp-power-series e @prop:acmp-local). Considera $f_y$ come un polinomio in $y$ sopra $A$. Poiché $f$ ha molteplicità $2$, la sua derivata $f_y$ non ha termine costante, quindi $f_y(x, 0) \in (x)$. La derivata di $f_y$ rispetto a $y$ vale nell'origine $2c \ne 0$. Quindi la @prop:acmp-hensel dà esattamente un $a \in A$ con $f_y(x, a) = 0$ e $a \in (x)$.

Sviluppa il polinomio $f(x, a + u) \in A[u]$ in potenze di $u$. Il termine costante è $g = f(x, a)$ e il coefficiente di $u$ è $f_y(x, a) = 0$. Quindi l'@eq:pcrv-square vale con $e \in A[u]$. Tutti i termini di $f$ hanno grado almeno $2$, e $a \in (x)$, quindi $g \in (x^2)$. Modulo $x$ si ha $a = 0$, quindi $f(0, u) = g(0) + e(0, u)u^2$, e il coefficiente di $u^2$ dà $e(0, 0) = c$. Quindi $e$ è un'unità.
:::

::: theorem thm:pcrv-double-points (Punti doppi) {lean="none: Mathlib has no formal implicit function theorem and no Weierstrass preparation in two variables, which the normal forms of double points need"}
Sia $\operatorname{char} k \ne 2$, sia $f \in k[x, y]$ non nullo e sia $p$ un punto con $m_p(f) = 2$.

1. Se nessun fattore ripetuto di $f$ si annulla in $p$, allora esiste esattamente un $n \ge 1$ tale che $p$ è formalmente equivalente all'origine su $y^2 = x^{n + 1}$.
2. Se un fattore ripetuto di $f$ si annulla in $p$, allora $p$ è formalmente equivalente all'origine su $y^2 = 0$, e non è equivalente all'origine su nessuna delle curve $y^2 = x^{n + 1}$ con $n \ge 1$.
:::

::: definition def:pcrv-type (I tipi $A_n$)
Nel primo caso del teorema $p$ è un **punto doppio di tipo $A_n$**, oppure un punto $A_n$ di $f$. Un punto di tipo $A_2$ è detto *cuspide*, e un punto di tipo $A_3$ un *tacnodo*.
:::

::: lean def:pcrv-type
:::

La @fig:pcrv-double mostra i primi quattro tipi.

::: figure fig:pcrv-double {fig=g7-pcrv-double width=0.95}
Le curve $y^2 = x^{n + 1}$ per $n = 1, 2, 3, 4$. Per $n$ dispari ci sono due rami, $y = x^{(n + 1)/2}$ e $y = -x^{(n + 1)/2}$. Per $n$ pari ce n'è uno solo.
:::

::: proof
Porta $p$ nell'origine. La parte più bassa $f_2$ è una forma quadratica non nulla. Dopo un cambiamento lineare di coordinate il suo coefficiente di $y^2$ non è $0$. Prendi $a$, $g$ ed $e$ dal @lem:pcrv-square.

*Passo 1: forme normali.* La sostituzione di $x$ e $a(x) + y$ è un cambiamento formale di coordinate, che trasforma $f$ in $g(x) + e(x, y)y^2$. Se $g = 0$, questa è un'unità per $y^2$. Se $g \ne 0$, sia $n + 1 \ge 2$ il suo ordine e scrivi $g = -wx^{n + 1}$ con un'unità $w \in k[[x]]$. Allora
$$ g + ey^2 = w\,(s^2y^2 - x^{n + 1}) , \qquad s^2 = \frac{e}{w} . $$ {#eq:pcrv-normal}
L'unità $e/w$ ha una radice quadrata $s$ in $k[[x, y]]$: il suo termine costante ha una radice quadrata in $k$, e la @prop:acmp-hensel solleva questa radice semplice di $T^2 - e/w$, perché $2 \ne 0$. La sostituzione di $x$ e $sy$ è un cambiamento formale di coordinate che trasforma $y^2 - x^{n + 1}$ in $s^2y^2 - x^{n + 1}$. Quindi $p$ è formalmente equivalente all'origine su $y^2 = x^{n + 1}$.

*Passo 2: $n$ è determinato.* Sia $q = y^2 - x^r$ con $r \ge 2$. Mostriamo che $r$ è il più grande numero $j$ tale che
$$ q \in (v^2) + M^j \qquad \text{per qualche } v \in M \setminus M^2 . $$ {#eq:pcrv-invariant-n}
Questo numero è lo stesso per punti formalmente equivalenti, poiché le unità e i cambiamenti formali di coordinate conservano gli insiemi $M^j$ e $M \setminus M^2$. Per $j = r$ prendi $v = y$. Ora supponi che $q = cv^2 + h$ con $h \in M^{r + 1}$ e un $c \in k[[x, y]]$. La derivata rispetto a $y$ è
$$ 2y = v\,(2c\,v_y + c_y\,v) + h_y , \qquad h_y \in M^r . $$
Quindi $y = bv + h'$ con $h' \in M^r$ e un qualche $b$. Poiché $r \ge 2$, la parte lineare $y$ del primo membro è $b(0)$ per la parte lineare di $v$. Quindi $b$ è un'unità e $v = b^{-1}(y - h')$. Allora $v^2 - b^{-2}y^2 \in M^{r + 1}$, perché $yh'$ e $h'^2$ ci stanno. Ne segue che $y^2 - x^r - cb^{-2}y^2 \in M^{r + 1}$. Ma il termine $x^r$ del primo membro non può annullarsi. Questa è una contraddizione.

*Passo 3: fattori ripetuti.* Prima sia $h$ un fattore ripetuto di $f$ con $h(p) = 0$, e supponi che $g \ne 0$. Per il passo 1 un cambiamento formale di coordinate e una moltiplicazione per un'unità trasformano $f$ in $q = y^2 - x^r$ con $r \geq 2$. Trasformano $h$ in un qualche $H \in M$ con $q = H^2t$. La derivata rispetto a $y$ mostra che $H$ divide $2y$. Quindi $2y = Hb$. L'ordine di $y$ è $1$ e quello di $H$ è almeno $1$, quindi $b$ è un'unità. Quindi $y^2$ divide $q$, e ponendo $y = 0$ ottieni $x^r = 0$, una contraddizione. Quindi $g = 0$, e $p$ è formalmente equivalente all'origine su $y^2 = 0$. Non è equivalente all'origine su nessuna $y^2 = x^r$: per $y^2$ la condizione dell'@eq:pcrv-invariant-n vale per ogni $j$.

Ora supponi che nessun fattore ripetuto di $f$ si annulli in $p$. Dobbiamo mostrare che $g \ne 0$. Sia $f_0$ il prodotto dei fattori irriducibili di $f$ che si annullano in $p$. Allora $f = f_0f_1$ con $f_1(p) \ne 0$, e $f_0$ non ha fattori ripetuti. Per la @prop:pcrv-finite-singular i polinomi $f_0$, $\partial f_0/\partial x$, $\partial f_0/\partial y$ hanno solo un numero finito di zeri comuni. Sia $J$ l'ideale che generano. Scegli un polinomio $c$ con $c(p) \ne 0$ che si annulli negli zeri comuni diversi da $p$. Allora $cx$ e $cy$ si annullano su $V(J)$. Per il Nullstellensatz (@thm:nlst-strong) esiste un $N$ con $(cx)^N, (cy)^N \in J$. Poiché $c$ è un'unità di $k[[x, y]]$, $x^N$ e $y^N$ stanno in $J\,k[[x, y]]$.

Supponi che $g = 0$. Allora il passo 1 dà $f_0 = tv^2$ con un'unità $t$ e un elemento $v \in M \setminus M^2$. Quindi $v$ divide $f_0$ e le sue due derivate, e perciò $x^N$ e $y^N$. Un cambiamento formale di coordinate trasforma $y$ in $v$. Quindi $k[[x, y]]/(v)$ è isomorfo a $k[[x, y]]/(y) \cong k[[x]]$, che è un dominio. In questo dominio $x^N$ e $y^N$ sono $0$, quindi $x$ e $y$ sono $0$. Questo significa $M = (v)$, ma $M/M^2$ ha dimensione $2$. Questa contraddizione dimostra che $g \neq 0$.
:::

Ci è servita una radice quadrata e nessun'altra radice. Quindi il teorema vale anche quando la caratteristica divide $n + 1$.

## Leggere il tipo

Un nodo è un punto di tipo $A_1$, perché il numero delle tangenti è un invariante. Per $n \ge 2$ c'è una sola retta tangente, e $y^2 = x^{n + 1}$ ha la tangente $y = 0$ due volte.

::: example ex:pcrv-tacnode (Un punto di tipo $A_3$)
Sia $\operatorname{char} k \ne 2$ e $f = y^2 - x^4 - x^5$. Qui $f_y = 2y$, quindi $a = 0$ e $g = -x^4(1 + x)$ ha ordine $4$. L'origine è un punto di tipo $A_3$, un tacnodo. In $k[[x, y]]$ l'equazione si spezza in $(y - x^2\sqrt{1 + x})(y + x^2\sqrt{1 + x})$. Sono due rami lisci con la stessa tangente, benché $f$ sia irriducibile in $k[x, y]$.

Per il polinomio $f = (y - x^2)^2 + y^3$ dell'@ex:pcrv-hidden ottieni $f_y = 2(y - x^2) + 3y^2$. Lo zero è $a = x^2 - \frac{3}{2}x^4 + \cdots$. Allora $g = (a - x^2)^2 + a^3 = x^6 + \cdots$, e il tipo è $A_5$.
:::

Su $\mathbb{R}$ l'unità $e/w$ può essere negativa, e allora non ha radice quadrata. Quindi ci sono due forme reali per $n$ dispari: $y^2 = x^{n + 1}$ e $y^2 = -x^{n + 1}$. La seconda ha un punto reale isolato, come nella @fig:pcrv-real-node.

::: figure fig:pcrv-real-node {fig=g7-pcrv-real-node width=0.8}
I nodi di $y^2 = x^3 + x^2$ e $y^2 = x^3 - x^2$. Le tangenti della seconda sono $y = \pm ix$, e il disegno reale mostra solo un punto isolato. Su $\mathbb{C}$ tutti e due i punti hanno tipo $A_1$.
:::

## Un programma per il tipo

Il lemma è anche un algoritmo, se calcoliamo modulo $x^N$. Sia $\tilde{a} \in (x)$ concorde con $a$ modulo $x^j$. Poiché $f_y(x, y) - f_y(x, a)$ è $y - a$ per una serie di potenze con termine costante $2c$, la serie $\tilde{a} - f_y(x, \tilde{a})/(2c)$ è concorde con $a$ modulo $x^{j + 1}$.

::: algorithm alg:pcrv-double-type (Tipo di un punto doppio)
*Input:* $f \in k[x, y]$ di molteplicità $2$ nell'origine, $\operatorname{char} k \ne 2$, e un numero $N \geq 3$. *Output:* il numero $n$ se $n + 1 < N$. Altrimenti la risposta è $0$, cioè $n + 1 \ge N$ oppure un fattore ripetuto si annulla nell'origine.

1. Se il coefficiente di $y^2$ è $0$, sostituisci $x$ con $x + ty$ per un $t \in k$ che lo renda diverso da $0$. Sia $c$ questo coefficiente.
2. Parti con $a = 0$ e sostituisci $a$ con $a - f_y(x, a)/(2c)$ modulo $x^N$, per $N$ volte.
3. Calcola $g = f(x, a)$ modulo $x^N$. Se $g \ne 0$, restituisci $\operatorname{ord}(g) - 1$, altrimenti $0$.
:::

```go file=examples/G7/curves/curves.go region=type
half := inverse(2*f.at(0, 2), p) // f has a term c y^2 with c != 0
fy := f.derivativeY(p)
a := make([]int, prec) // the power series a(x) modulo x^prec
for range prec {
    for i, c := range fy.series(a, p) { // the coefficients of f_y(x, a(x))
        a[i] = mod(a[i]-half*c, p)
    }
}
for i, c := range f.series(a, p) { // the coefficients of f(x, a(x))
    if c != 0 {
        return i - 1
    }
}
return 0
```

Per $f = (y - x^2)^2 + y^3$ su $\mathbb{F}_7$ il programma trova $a = x^2 + 2x^4 + \cdots$ e il tipo $A_5$. Questo è in accordo con il calcolo a mano, poiché $-\frac{3}{2} = 2$ in $\mathbb{F}_7$.

::: check chk:pcrv-double
1. Trova il tipo dell'origine su $y^2 = x^2y + x^3$ e su $y^2 = 2x^3y$, dove $\operatorname{char} k \ne 2$.
2. Perché l'unità $u$ nella @def:pcrv-equivalent è utile nella dimostrazione del teorema?
3. Sia $\operatorname{char} k = 2$. Dimostra che l'origine su $xy = 0$ non è formalmente equivalente all'origine su nessuna curva $y^2 = x^{n + 1}$ con $n \ge 1$. Quale passo della dimostrazione del teorema non funziona?
:::
