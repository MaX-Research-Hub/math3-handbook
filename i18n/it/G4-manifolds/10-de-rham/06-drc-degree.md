---
title: Il grado di un'applicazione
source: content/G4-manifolds/10-de-rham/06-drc-degree.md
source_hash: "d79c89ad"
translator: agent
reviewed_by: ""
---

L'applicazione $z \mapsto z^2$ della circonferenza unitaria la avvolge due volte su se stessa. L'angolo raddoppia: $F^*d\theta = 2 \, d\theta$. Quindi $\int_{S^1} F^*d\theta = 2 \int_{S^1} d\theta$. Un valore regolare ha due controimmagini e in tutte e due l'applicazione conserva il verso di rotazione. La @fig:drc-degree mostra i due conti. Questa sezione definisce il grado di un'applicazione con l'integrale e dimostra che è il conto con segno delle controimmagini.

::: figure fig:drc-degree {fig=g4-drc-degree width=1.0}
Un'applicazione della circonferenza di grado $2$. (a) Il grafico di un sollevamento $\theta \mapsto f(\theta)$ di un'applicazione $F \colon S^1 \to S^1$ con $f(2\pi) = f(0) + 4\pi$. Le rette orizzontali ai livelli $q$ e $q + 2\pi$ di un valore regolare incontrano il grafico quattro volte, tre volte salendo ($+1$) e una volta scendendo ($-1$). (b) La stessa applicazione disegnata sulla circonferenza, con le quattro controimmagini di $q$ e i loro segni, che hanno somma $2$.
:::

## Il grado con l'integrale

Siano $M$ e $N$ varietà compatte, connesse e orientate di dimensione $n \ge 1$ senza bordo, e sia $F \colon M \to N$ liscia. Per il @thm:drc-top-cohomology, gli integrali identificano $H^n(M)$ e $H^n(N)$ con $\mathbb{R}$. Allora $F^* \colon H^n(N) \to H^n(M)$ è un'applicazione lineare $\mathbb{R} \to \mathbb{R}$, ovvero la moltiplicazione per un numero.

::: definition def:drc-degree (Grado) {lean="none: the definition uses the integral of a form over a manifold, which this library has not defined yet"}
Il **grado di un'applicazione liscia** $F \colon M \to N$ come sopra è il numero reale $\deg F$ tale che
$$ \int_M F^*\omega = \deg F \int_N \omega \quad \text{per ogni }  n\text{-forma } \omega \text{ su } N . $$ {#eq:drc-degree}
:::

La definizione usa la parte 1 del @thm:drc-top-cohomology, incluso il passaggio che non abbiamo dimostrato. Per $M = N = S^n$ questo passaggio vale per il @thm:drc-spheres, quindi l'applicazione antipodale, il teorema della palla pelosa e il teorema fondamentale dell'algebra non ne dipendono. Tre proprietà vengono dalla definizione. Prima, $\deg(G \circ F) = \deg G \cdot \deg F$. Seconda, un diffeomorfismo ha grado $1$ se conserva l'orientamento e $-1$ se lo inverte, per il @thm:stk-integral-well-defined. Terza, applicazioni omotope in modo liscio hanno lo stesso grado, per il @thm:drc-homotopy-invariance.

## Il conto con segno

::: proposition prop:drc-degree-count (Grado come conto) {lean="none: the statement uses the degree of a smooth map, which this library has not defined yet"}
Sia $q \in N$ un valore regolare di $F$. Allora $F^{-1}(q)$ è finito e
$$ \deg F = \sum_{p \in F^{-1}(q)} \operatorname{sign} \det dF_p , $$ {#eq:drc-degree-count}
dove il segno è $+1$ se $dF_p$ manda basi positive in basi positive e $-1$ altrimenti. In particolare $\deg F$ è un intero, e $\deg F = 0$ se $F$ non è suriettiva.
:::

::: proof
In ogni $p \in F^{-1}(q)$ l'applicazione $dF_p$ è un isomorfismo, quindi $F$ è un diffeomorfismo intorno a $p$ per il teorema della funzione inversa. Quindi la controimmagine è discreta, ed è finita poiché è chiusa in $M$ compatta. Sia $F^{-1}(q) = \{p_1, \dots, p_m\}$. Come nel @lem:pou-stack, esiste un aperto connesso $V \ni q$ con $F^{-1}(V) = U_1 \sqcup \dots \sqcup U_m$, dove $F$ manda ogni $U_i$ in modo diffeomorfo su $V$. Restringi $V$ in modo che ogni $F|_{U_i}$ conservi o inverta l'orientamento, con il segno $\epsilon_i$ di $\det dF_{p_i}$. Prendi una $n$-forma $\omega$ con supporto in $V$ e $\int_N \omega = 1$, una funzione a gobba moltiplicata per una forma positiva di una carta. Allora $F^*\omega$ ha supporto in $F^{-1}(V)$ e per il @thm:stk-integral-well-defined
$$ \int_M F^*\omega = \sum_{i=1}^m \int_{U_i} (F|_{U_i})^*\omega = \sum_{i=1}^m \epsilon_i \int_V \omega = \sum_{i=1}^m \epsilon_i . $$
Se $F$ non è suriettiva, un punto esterno all'immagine è un valore regolare senza controimmagini.
:::

Per il teorema di Sard (@thm:pou-sard) esistono valori regolari. Quindi ogni applicazione liscia ha un grado intero, e la somma dell'@eq:drc-degree-count non dipende dal valore regolare. Il conto modulo $2$ è il grado modulo $2$ del Capitolo 4 (@def:pou-mod2-degree): $\deg_2 F \equiv \deg F \pmod 2$. Il grado conserva i segni che il conto modulo $2$ dimentica.

Per un'applicazione $F$ di $S^1$ in sé con un sollevamento $f \colon \mathbb{R} \to \mathbb{R}$, $F^*d\theta = f'(\theta) \, d\theta$, e $\deg F = \frac{1}{2\pi}(f(2\pi) - f(0))$. Questo è il grado di un'applicazione della circonferenza di N10. Su $S^2$, usa la carta stereografica dal polo nord per scrivere un'applicazione come funzione di una variabile complessa. L'applicazione $z \mapsto z^n$, con $\infty \mapsto \infty$, ha $n$ controimmagini di ogni valore $w \ne 0$. La sua derivata reale è la moltiplicazione per $n z^{n-1}$, con determinante $|n z^{n-1}|^2 > 0$. Quindi il suo grado è $n$. L'applicazione $z \mapsto \bar{z}^n$ ha grado $-n$.

::: algorithm alg:drc-degree (Il grado di un'applicazione di $S^2$ contando le controimmagini)
In ingresso: un'applicazione liscia $F$ di $S^2$ in sé, come funzione di $z$ nella carta stereografica; un valore regolare $w$ senza controimmagini nel polo nord.

1. Esegui il metodo di Newton per $F(z) = w$ in $\mathbb{R}^2$ a partire da una griglia di punti iniziali su circonferenze di raggi da $0.03$ a $40$.
2. Tieni le soluzioni che convergono, e conta due soluzioni come una quando coincidono a $10^{-7}$.
3. Per ogni soluzione, calcola $\det dF$ con differenze centrali, e aggiungi il suo segno.

In uscita: la somma dei segni, che è $\deg F$ per l'@eq:drc-degree-count, e l'elenco delle controimmagini.
:::

```go file=examples/G4/cohomology/cohomology.go region=degree
// Degree is the degree of a smooth map of S^2 to itself, given in the stereographic chart from the north pole as a
// map F of the complex plane. The value w must be regular, with no preimage at the pole. Newton's method runs from
// a polar grid of starting points; solutions closer than 1e-7 count once. Each solution adds the sign of det dF.
func Degree(F func(complex128) complex128, w complex128) (int, []complex128) {
    var roots []complex128
    for r := 0.03; r < 40; r *= 1.25 {
        for k := 0; k < 36; k++ {
            start := cmplx.Rect(r, 2*math.Pi*(float64(k)+0.5)/36)
            z, ok := newton(F, w, start)
            if ok && !near(roots, z) {
                roots = append(roots, z)
            }
        }
    }
    deg := 0
    for _, z := range roots {
        if JacobianDet(F, z) > 0 {
            deg++
        } else {
            deg--
        }
    }
    return deg, roots
}
```

La stessa carta si usa in partenza e in arrivo, quindi il suo segno si cancella, e il segno di $\det dF$ nella carta è il segno nell'@eq:drc-degree-count. I test verificano $z^n$ e $\bar{z}^n$ per $n \le 6$, un polinomio cubico, l'applicazione $z^2 + 1/z$ di grado $3$, e l'applicazione antipodale, $z \mapsto -1/\bar{z}$ nella carta. Il metodo di Newton potrebbe in linea di principio perdere una soluzione, quindi il metodo è una verifica, non una dimostrazione.

## L'applicazione antipodale e la palla pelosa

::: proposition prop:drc-antipodal (L'applicazione antipodale) {lean="none: the statement uses the degree of a smooth map, which this library has not defined yet"}
L'applicazione antipodale $a(x) = -x$ di $S^n$ ha grado $(-1)^{n+1}$.
:::

::: proof
La riflessione $r_i$ che cambia il segno della coordinata $x^i$ è un diffeomorfismo di $S^n$ che inverte l'orientamento. Prendi il valore regolare $q$ con $q^i > 0$ e la sua unica controimmagine $r_i(q)$. Quindi $\deg r_i = -1$. Poiché $a = r_1 \circ \dots \circ r_{n+1}$, la regola del prodotto dà $\deg a = (-1)^{n+1}$.
:::

::: proposition prop:drc-hairy-ball (Teorema della palla pelosa) {lean="none: Mathlib has no hairy ball theorem"}
La sfera $S^n$ ammette un campo vettoriale privo di zeri se e solo se $n$ è dispari.
:::

::: proof
Per $n = 2m - 1$ dispari, $X(x) = (-x^2, x^1, -x^4, x^3, \dots, -x^{2m}, x^{2m-1})$ è tangente a $S^n$, poiché $x \cdot X(x) = 0$, e $|X(x)| = 1$. Viceversa, sia $X$ un campo vettoriale su $S^n$ privo di zeri, e sia $v(x) = X(x)/|X(x)|$, un versore ortogonale a $x$. Allora
$$ H(x, t) = \cos(\pi t) \, x + \sin(\pi t) \, v(x) $$
ha $|H(x, t)| = 1$, quindi è un'omotopia liscia in $S^n$ dall'identità all'applicazione antipodale. Quindi $\deg a = \deg \mathrm{id} = 1$, e $(-1)^{n+1} = 1$ per la @prop:drc-antipodal. Quindi $n$ è dispari.
:::

Per $n = 2$ questo è il **teorema della palla pelosa per le sfere pari** nel primo caso: ogni campo vettoriale su $S^2$ ha uno zero. La @fig:drc-hairy-ball mostra un campo con un zero e l'omotopia che darebbe un campo privo di zeri. La dimostrazione non usa la teoria degli indici, a differenza della dimostrazione di G3 (@thm:ggb-hairy-ball).

::: figure fig:drc-hairy-ball {fig=g4-drc-hairy-ball width=1.0}
La palla pelosa. (a) L'immagine su $S^2$ di un campo costante del piano con l'inversa della proiezione stereografica dal polo nord. Le sue linee di flusso sono circonferenze per il polo nord, e si annulla solo lì, con indice $2$. (b) Su $S^1$ il campo unitario $v(x)$ non ha zeri, e gli archi $t \mapsto \cos(\pi t) \, x + \sin(\pi t) \, v(x)$ portano ogni punto nel suo antipodale. Su $S^2$ un'omotopia così renderebbe l'applicazione antipodale, di grado $-1$, omotopa all'identità.
:::

## Due applicazioni

::: proposition prop:drc-fundamental-algebra (Teorema fondamentale dell'algebra)
Ogni polinomio complesso $p(z) = z^n + c_{n-1} z^{n-1} + \dots + c_0$ con $n \ge 1$ ha una radice.
:::

::: proof
Per $t \in \mathbb{R}$ sia $p_t(z) = z^n + t(c_{n-1} z^{n-1} + \dots + c_0)$, con $p_t(\infty) = \infty$. Nella carta $u = 1/z$ vicino a $\infty$, in partenza e in arrivo, $p_t$ è $u \mapsto u^n / (1 + t c_{n-1} u + \dots + t c_0 u^n)$, che è liscia in $(u, t)$ vicino a $u = 0$. Quindi $(z, t) \mapsto p_t(z)$ è un'omotopia liscia di applicazioni di $S^2$ da $z^n$ a $p$, e $\deg p = n \ge 1$. Se $p$ non avesse radici, eviterebbe il valore $0$, e il suo grado sarebbe $0$ per la @prop:drc-degree-count.
:::

::: lean prop:drc-fundamental-algebra
:::

La seconda applicazione è l'applicazione di Gauss. Sia $M \subset \mathbb{R}^{n+1}$ un'ipersuperficie compatta e connessa con la normale esterna $N \colon M \to S^n$ (@thm:stk-jordan-brouwer). Il pullback della forma di volume di $S^n$ con $N$ è la curvatura di Gauss-Kronecker $K$ moltiplicata per la forma di volume di $M$. Quindi l'@eq:drc-degree dà
$$ \int_M K \, dV = \deg N \cdot \operatorname{Vol}(S^n) . $$ {#eq:drc-gauss-map}
La curvatura totale è un multiplo intero del volume della sfera. Per una superficie in $\mathbb{R}^3$, la @sec:drc-link-g3 identifica l'intero.

::: check chk:drc-degree
1. Trova il grado di $z \mapsto z^2 \bar{z}^3$ su $S^1$ con un sollevamento.
2. Dimostra che un'applicazione $S^n \to S^n$ di grado $2$ è suriettiva, e trova un'applicazione di grado $0$ che è suriettiva.
3. Usa l'@eq:drc-gauss-map per trovare $\deg N$ per la sfera unitaria $S^2 \subset \mathbb{R}^3$.
:::
