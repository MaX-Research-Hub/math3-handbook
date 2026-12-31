---
title: Il genere di una curva singolare
source: content/G7-algebraic-varieties/09-blowing-up/06-blw-genus.md
source_hash: "632c91c6"
translator: agent
reviewed_by: ""
---

## Correzione di una formula

Una curva piana liscia di grado $d$ ha genere $(d - 1)(d - 2)/2$ (@thm:cdiv-plane-genus).

::: definition def:blw-genus (Genere geometrico) {lean="none: Mathlib has no smooth projective model of a plane curve with its genus, so the geometric genus has no statement there"}
Il **genere geometrico di una curva piana** irriducibile è il genere del suo modello proiettivo liscio.
:::

Ogni punto singolare abbassa il genere, di una quantità determinata dai punti infinitamente vicini.

::: theorem thm:blw-genus (Genere di una curva piana singolare) {lean="none: Mathlib has no geometric genus of a plane curve and no infinitely near points, so this genus formula has no statement there"}
Sia $\operatorname{char} k = 0$ e sia $F$ una curva irriducibile di grado $d$ in $\mathbb{P}^2$. Il suo genere geometrico è
$$ g = \frac{(d - 1)(d - 2)}{2} - \sum_q \frac{m_q(m_q - 1)}{2} , $$ {#eq:blw-genus}
dove $q$ varia tra i punti singolari di $F$ e i loro punti infinitamente vicini, e $m_q = m_q(F)$.
:::

Per il @thm:blw-resolution la somma è $\sum_p\delta(p)$ sui punti singolari $p$.

::: proof
Per $d = 1$ la curva è una retta e $g = 0$. Sia $d \ge 2$ e sia $\nu : C' \to V(F)$ la risoluzione. Scegli le coordinate in modo che nessun punto singolare stia sulla retta $z = 0$. Sia $f = F(x, y, 1)$. Poiché $F$ è irriducibile di grado almeno $2$ e $\operatorname{char} k = 0$, le derivate $f_x$ e $f_y$ non sono nulle sulla curva. Quindi
$$ \omega = \frac{dx}{f_y} = -\frac{dy}{f_x} $$
è un differenziale razionale non nullo su $C'$. Calcoliamo il grado del suo divisore.

*Punti lisci.* La dimostrazione della @prop:cdiv-plane-differentials usa solo il fatto che il punto in questione sia liscio su $F$. Quindi $\omega$ ha ordine $0$ nei punti lisci del piano affine. In un punto $P$ con $z = 0$ il suo ordine è $(d - 3)i_P(F, z)$. Per il teorema di Bézout questi ordini hanno somma $(d - 3)d$.

*Due regole.* Sia $h$ un'equazione irriducibile della curva in un piano con coordinate $x, y$, e scrivi $\omega_h = dx/h_y = -dy/h_x$. Un cambio affine di coordinate moltiplica $\omega_h$ per una costante: se $x = \alpha x' + \beta y'$ e $y = \gamma x' + \varepsilon y'$ con determinante $D$, allora
$$ D\,dx' = \varepsilon\,dx - \beta\,dy = (\varepsilon h_y + \beta h_x)\,\omega_h = h_{y'}\,\omega_h . $$
Ora sia l'origine di molteplicità $m$ e sia $h(x, xy_1) = x^mh_1(x, y_1)$. La derivata rispetto a $y_1$ dà $xh_y = x^m(h_1)_{y_1}$, e quindi
$$ \omega_h = \frac{dx}{h_y} = x^{-(m - 1)}\,\frac{dx}{(h_1)_{y_1}} = x^{-(m - 1)}\,\omega_{h_1} . $$ {#eq:blw-omega}

*Punti singolari.* Sia $p$ un punto singolare. Scoppiamo $p$ e poi i punti singolari $q$ sopra $p$, finché la curva non è liscia. In ogni $q$ scegli le coordinate in modo che $x_q = 0$ non sia una retta tangente. In un punto $P$ di $C'$ sopra $p$ l'ultimo differenziale ha ordine $0$. Quindi per l'@eq:blw-omega
$$ \operatorname{ord}_P\omega = -\sum_q (m_q - 1)\operatorname{ord}_Px_q , $$
dove $q$ varia tra i punti della catena sotto $P$ che sono stati scoppiati. Ora somma su tutti i $P$ sopra $p$. Per la parte 4 del @lem:blw-ring, applicata a $q$ e a tutti i punti successivi, $\sum_P\operatorname{ord}_Px_q$ è la dimensione di $\mathcal{O}_q/x_q\mathcal{O}_q$. Questa dimensione è $m_q$, perché $x_q = 0$ non è una retta tangente in $q$. Quindi i punti sopra $p$ contribuiscono con $-\sum_q m_q(m_q - 1)$.

*Il grado.* In caratteristica $0$ il divisore di $\omega$ è un divisore canonico (@prop:cdiv-canonical) e il suo grado è $2g - 2$ (@cor:cdiv-canonical-degree). Perciò
$$ 2g - 2 = d(d - 3) - \sum_q m_q(m_q - 1) , $$
e $d(d - 3) + 2 = (d - 1)(d - 2)$ dà la formula.
:::

La caratteristica $0$ serve per le derivate e per l'ultimo passaggio. Una curva di genere $0$ è isomorfa a $\mathbb{P}^1$ (@prop:cdiv-low-genus). Quindi $F$ è razionale esattamente quando la somma nell'@eq:blw-genus è $(d - 1)(d - 2)/2$.

::: example ex:blw-genus (Tre curve)
Sia $\operatorname{char} k = 0$. Le prime due curve sono irriducibili, perché $x^5$ e $x^5 - 1$ non sono quadrati in $k(x)$.

1. $y^2z^3 = x^5$. In $[0 : 0 : 1]$ l'equazione è $y^2 = x^5$, con le molteplicità $2, 2$ e poi $1$. In $[0 : 1 : 0]$ è $z^3 = x^5$. Questo è il punto triplo dell'@ex:blw-e8, con le molteplicità $3, 2$ e poi $1$ (@fig:blw-near). Quindi $g = 6 - (1 + 1 + 3 + 1) = 0$. Infatti $t \mapsto [t^2 : t^5 : 1]$ descrive la curva.
2. $y^2z^3 = x^5 - z^5$. La curva affine $y^2 = x^5 - 1$ è liscia. In $[0 : 1 : 0]$ abbiamo $z^3 = x^5 - z^5$. La retta tangente è $z = 0$, e $z = xz_1$ dà $z_1^3 = x^2 - x^2z_1^5$, un punto doppio con parte più bassa $-x^2$. Il passo successivo dà un punto liscio. Quindi $g = 6 - (3 + 1) = 2$.
3. $x^2y^2 + y^2z^2 + z^2x^2 = 0$. Come polinomio in $z$ è $(x^2 + y^2)z^2 + x^2y^2$. È irriducibile, perché $-(x^2 + y^2)$ non è un quadrato in $k(x, y)$. Il punto $[0 : 0 : 1]$ ha parte più bassa $x^2 + y^2$, quindi è un nodo, e per simmetria anche gli altri due punti coordinati sono nodi. Quindi $g \le 3 - 3 = 0$, e non ci sono altri punti singolari.
:::

::: figure fig:blw-near {fig=g7-blw-near width=0.85}
I punti singolari della curva $y^2z^3 = x^5$ e i loro punti infinitamente vicini. Il numero in ogni cerchio è la molteplicità $m$, e il numero sopra è $m(m - 1)/2$. La somma è $6 = (5 - 1)(5 - 2)/2$.
:::

## Il calcolo

L'albero nella @fig:blw-near si può calcolare. Una radice semplice di $f_m(1, y_1)$ dà un punto liscio (@prop:blw-strict), quindi contano solo le radici multiple.

::: algorithm alg:blw-resolve (Molteplicità dei punti infinitamente vicini)
*Input:* $f \in k[x, y]$ senza fattori ripetuti, $f(0, 0) = 0$. *Output:* la molteplicità $m$ dell'origine, e gli stessi dati per ogni punto infinitamente vicino che può essere singolare.

1. Trova la molteplicità $m$ e la parte più bassa $f_m$. Se $m = 1$, fermati.
2. Per ogni radice multipla $c$ di $f_m(1, y_1)$ dividi $f(x, x(c + v))$ per $x^m$ e applica l'algoritmo al risultato, un polinomio in $x$ e $v$.
3. Se $x^2$ divide $f_m$, dividi $f(x_1y, y)$ per $y^m$ e applica l'algoritmo al risultato.
:::

```go file=examples/G7/blowup/blowup.go region=resolve
m, low := f.Lowest()
node := &Node{Mult: m}
if m <= 1 {
    return node, nil
}
roots, err := low.MultipleRoots() // directions y = cx
if err != nil {
    return nil, err
}
for _, c := range roots {
    next, err := Resolve(f.Chart(c, m))
    if err != nil {
        return nil, err
    }
    node.Near = append(node.Near, next)
}
if low.VerticalOrder() >= 2 { // the direction x = 0
    next, err := Resolve(f.Swap().Chart(new(big.Rat), m))
    if err != nil {
        return nil, err
    }
    node.Near = append(node.Near, next)
}
return node, nil
```

Il processo termina per il @thm:blw-resolution. Il programma lavora con numeri razionali e si ferma con un errore se una radice multipla non è razionale.

::: algorithm alg:blw-genus (Genere di una curva piana irriducibile)
*Input:* una forma irriducibile $F$ di grado $d$ su un campo di caratteristica $0$, e l'elenco dei suoi punti singolari. *Output:* il genere geometrico.

1. Parti da $g = (d - 1)(d - 2)/2$.
2. Per ogni punto singolare portalo nell'origine di un piano affine e applica l'@alg:blw-resolve.
3. Per ogni molteplicità $m$ nel risultato sottrai $m(m - 1)/2$ da $g$.
:::

::: check chk:blw-genus
1. In tutte e tre le domande sia $\operatorname{char} k = 0$. Una quartica irriducibile ha un punto di tipo $A_3$ e nessun altro punto singolare. Qual è il suo genere geometrico?
2. Perché una quartica irriducibile non può avere un punto triplo e un punto doppio? Dai due motivi.
3. Trova il genere geometrico di $y^2z = x^3$ con l'@eq:blw-genus.
:::
