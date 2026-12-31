---
title: Il campo di funzioni
source: content/G6-riemann-surfaces/08-algebraic-curves/02-acrv-function-field.md
source_hash: "3a407a62"
translator: agent
reviewed_by: ""
---

## Un campo di funzioni

::: definition def:acrv-function-field (Campo di funzioni)
Sia $X$ una superficie di Riemann compatta. Il **campo di funzioni di una superficie di Riemann** $X$ è l'insieme $\mathcal{M}(X)$ delle funzioni meromorfe su $X$ con la somma e il prodotto delle funzioni.
:::

::: lean def:acrv-function-field
:::

È un campo. Se $f \neq 0$, gli zeri di $f$ sono isolati per la @prop:rsurf-identity, quindi $1/f$ è una funzione meromorfa. Le costanti formano un sottocampo $\mathbb{C}$ di $\mathcal{M}(X)$. Per la @prop:rsurf-sphere-functions, $\mathcal{M}(\mathbb{P}^1) = \mathbb{C}(z)$, il campo delle frazioni di $\mathbb{C}[z]$ (@def:idom-field-of-fractions).

Sia $f \in \mathcal{M}(X)$ non costante. Assume ogni valore in $\mathbb{C}$ (@prop:rsurf-onto), quindi $q(f) \neq 0$ per ogni polinomio non nullo $q$. Quindi $r \mapsto r(f)$ è un omomorfismo iniettivo da $\mathbb{C}(t)$ a $\mathcal{M}(X)$. La sua immagine è il campo $\mathbb{C}(f)$ delle espressioni razionali in $f$. Confrontiamo $\mathcal{M}(X)$ con $\mathbb{C}(f)$.

La funzione $f$ è un'applicazione olomorfa $X \to \mathbb{P}^1$ di un certo grado $n$. Tutte tranne un numero finito di fibre hanno $n$ punti distinti (@thm:brc-degree). Una seconda funzione $h$ ha $n$ valori su una fibra di questo tipo. Il loro ordine non è determinato, ma lo sono le funzioni simmetriche dei valori (@fig:acrv-fibre).

::: figure fig:acrv-fibre {fig=g6-acrv-fibre width=0.72}
Una funzione $f$ di grado $3$. I tre punti $p_1, p_2, p_3$ sopra $t$ sono segnati sulla superficie in alto, e $h$ ha un valore in ognuno. La somma e le altre funzioni simmetriche dei tre valori dipendono solo da $t$. Nel punto di diramazione $t_0$ due fogli si incontrano.
:::

::: lemma lem:acrv-symmetric (Funzioni simmetriche di una fibra) {lean="none: the proof uses the fibres of a holomorphic map of degree n, and Mathlib has no degree of such a map"}
Sia $X$ una superficie di Riemann compatta, sia $f \in \mathcal{M}(X)$ di grado $n \geq 1$ e sia $h \in \mathcal{M}(X)$. Per $t \in \mathbb{C}$ fuori da un insieme finito, sia $c_j(t)$ la $j$-esima funzione simmetrica elementare dei valori $h(p_1), \dots, h(p_n)$ nei punti di $f^{-1}(t)$.

1. Ogni $c_j$ è una funzione razionale di $t$, e in $\mathcal{M}(X)$
$$ h^n - c_1(f) \, h^{n - 1} + c_2(f) \, h^{n - 2} - \dots + (-1)^n c_n(f) = 0 . $$ {#eq:acrv-characteristic}
2. Se ogni polo di $h$ è un polo di $f$, allora ogni $c_j$ è un polinomio. Se inoltre $h/f$ è limitata nei poli di $f$, allora $\deg c_j \leq j$.
:::

::: proof
Sia $B \subset \mathbb{P}^1$ l'insieme finito formato da $\infty$, i punti di diramazione di $f$ e le immagini dei poli di $h$. Sia $t_1 \notin B$. Per il @thm:rsurf-local-normal-form, $f$ ha un inverso olomorfo $s_i$ da un disco attorno a $t_1$ a un intorno di ognuno degli $n$ punti $p_i$ sopra $t_1$. Per $t$ vicino a $t_1$ i punti $s_i(t)$ sono distinti, quindi sono tutta la fibra. Quindi $c_j$ è un polinomio nelle funzioni olomorfe $h \circ s_i$, ed è olomorfo su $\mathbb{P}^1 \setminus B$.

*Punti finiti di $B$.* Sia $t_0 \in B$, $t_0 \neq \infty$. Per un certo $N \geq 0$ la funzione $(f - t_0)^N h$ è limitata da un numero $M$ su un intorno $U$ di $f^{-1}(t_0)$. L'insieme $f(X \setminus U)$ è compatto e non contiene $t_0$. Quindi per $t$ vicino a $t_0$ tutta la fibra sta in $U$, e $|h(p_i)| \leq M |t - t_0|^{-N}$ lì. Quindi $|c_j(t)| \leq \binom{n}{j} M^j |t - t_0|^{-jN}$. Per il @thm:laur-riemann-removable $c_j$ ha al più un polo in $t_0$.

*Il punto $\infty$.* Allo stesso modo $h/f^N$ è limitata nei poli di $f$ per un certo $N \geq 0$, e $|c_j(t)| \leq \binom{n}{j} M^j |t|^{jN}$ per $|t|$ grande. Quindi $c_j$ è meromorfa su $\mathbb{P}^1$, ed è razionale (@prop:rsurf-sphere-functions). In un punto $p$ con $f(p) \notin B$ il numero $h(p)$ è una radice di $\prod_i (T - h(p_i))$, che è l'@eq:acrv-characteristic in $p$. Il primo membro dell'@eq:acrv-characteristic è una funzione meromorfa che si annulla fuori da un insieme finito, quindi è identicamente $0$.

*Parte 2.* Se $h$ non ha poli sopra $t_0 \in \mathbb{C}$, possiamo prendere $N = 0$, e $c_j$ è limitata vicino a $t_0$. Quindi $c_j$ non ha poli in $\mathbb{C}$ ed è un polinomio. Se $h/f$ è limitata nei poli di $f$, allora $N = 1$ funziona in $\infty$, e $|c_j(t)| \leq \binom{n}{j} M^j |t|^j$ dà $\deg c_j \leq j$.
:::

Quindi ogni $h$ soddisfa un'equazione polinomiale di grado $n$ sopra $\mathbb{C}(f)$. Questo non limita ancora la dimensione di $\mathcal{M}(X)$ sopra $\mathbb{C}(f)$, poiché le potenze di un dato $h$ possono non generare il campo. Per questo serve una funzione che assuma $n$ valori distinti su una fibra.

::: lemma lem:acrv-values (Valori distinti in punti assegnati) {lean="none: the proof needs meromorphic functions that separate points, which come from the Hodge decomposition that Mathlib does not have"}
Siano $p_1, \dots, p_m$ punti distinti di una superficie di Riemann compatta $X$. Esiste una $w \in \mathcal{M}(X)$ olomorfa in tutti i $p_i$, che lì assume $m$ valori distinti.
:::

::: proof
Sia $g$ il genere di $X$. Prendi un punto $q$ diverso dai $p_i$, e sia $D = (2g + 1) q$. Le funzioni in $L(D)$ sono olomorfe nei $p_i$. Per $i \neq j$, la parte 3 della @prop:rroc-large-degree dà $l(D - p_i - p_j) = l(D) - 2$. Togliere un punto abbassa la dimensione di al più $1$, quindi $l(D - p_j) = l(D) - 1$. Quindi esiste una funzione in $L(D)$ che si annulla in $p_j$ e non in $p_i$. Quindi $\ell_{ij}(w) = w(p_i) - w(p_j)$ è una forma lineare su $L(D)$ non identicamente nulla. Il prodotto delle forme $\ell_{ij}$, che sono in numero finito, con $i < j$ è un prodotto di polinomi non nulli nelle coordinate di $L(D)$. È un polinomio non nullo, quindi non è $0$ in qualche $w \in L(D)$. Questa $w$ ha i valori richiesti.
:::

Useremo ancora l'ultimo passo: date forme lineari non nulle, in numero finito, su uno spazio vettoriale su $\mathbb{C}$ di dimensione finita, esiste un punto in cui nessuna si annulla.

## Il grado dell'estensione

::: theorem thm:acrv-finite-extension (Il campo di funzioni è un'estensione finita) {lean="none: the proof uses the degree of a holomorphic map and functions that separate points, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta e sia $f \in \mathcal{M}(X)$ di grado $n \geq 1$. Allora $[\mathcal{M}(X) : \mathbb{C}(f)] = n$. Se $w \in \mathcal{M}(X)$ assume $n$ valori finiti distinti nei punti di una fibra $f^{-1}(t_1)$ con $t_1 \in \mathbb{C}$, allora $1, w, \dots, w^{n - 1}$ è una base. Una $w$ di questo tipo esiste.
:::

::: proof
*Esistenza.* Sia $t_1 \in \mathbb{C}$ non punto di diramazione, e applica il @lem:acrv-values alla sua fibra.

*Indipendenza.* Sia $w$ come nel teorema. Gli $n$ punti sopra $t_1$ sono distinti, quindi $f$ è una coordinata locale in ognuno di essi. Per $t$ vicino a $t_1$ gli $n$ valori di $w$ su $f^{-1}(t)$ sono ancora distinti, per continuità. Sia $\sum_{k < n} b_k(f) w^k = 0$, dove i $b_k \in \mathbb{C}(t)$ non sono tutti $0$. Per qualche $t$ vicino a $t_1$ i numeri $b_k(t)$ sono finiti e non tutti $0$. Il polinomio $\sum_k b_k(t) T^k$ ha grado minore di $n$ e si annulla in $n$ numeri distinti: una contraddizione.

*Le potenze generano.* Sia $h \in \mathcal{M}(X)$. Per $t$ fuori da un insieme finito, con $f^{-1}(t) = \{ p_1, \dots, p_n \}$, poni
$$ T_k(t) = \sum_{i = 1}^n w(p_i)^k , \qquad S_k(t) = \sum_{i = 1}^n h(p_i) \, w(p_i)^k . $$
Queste sono le funzioni $c_1$ del @lem:acrv-symmetric per $w^k$ e $h w^k$, quindi sono razionali. Cerchiamo funzioni razionali $b_0, \dots, b_{n - 1}$ di $t$ tali che
$$ \sum_{k = 0}^{n - 1} T_{j + k} \, b_k = S_j , \qquad j = 0, \dots, n - 1 . $$ {#eq:acrv-cramer}
La matrice è $V^T V$ con $V = (w(p_i)^k)$. Quindi il suo determinante è il quadrato di un determinante di Vandermonde, $\prod_{i < j} (w(p_i) - w(p_j))^2$, che non è $0$ per $t$ vicino a $t_1$. Perciò l'@eq:acrv-cramer ha una soluzione in $\mathbb{C}(t)$. Fuori da un insieme finito di valori di $t$, poni $r_i = \sum_k b_k(t) w(p_i)^k - h(p_i)$. Allora l'@eq:acrv-cramer dice che $\sum_i r_i w(p_i)^j = 0$ per ogni $j < n$, cioè $V^T r = 0$. Quindi $r = 0$, e $h = \sum_k b_k(f) w^k$ fuori da un insieme finito, quindi su tutto $X$.
:::

Qui il grado è la dimensione della @def:fld-extension-degree. Quindi il numero dei fogli di $f$ è un grado di campi.

::: theorem thm:acrv-primitive (Due funzioni e un'equazione) {lean="none: the proof uses that the function field is a finite extension, which rests on the degree of a holomorphic map that Mathlib does not have"}
Siano $f$, $n$ e $w$ come nel @thm:acrv-finite-extension. Allora $\mathcal{M}(X) = \mathbb{C}(f, w)$. Esiste un polinomio irriducibile $P \in \mathbb{C}[x, y]$, unico a meno di un fattore costante, tale che $P(f, w) = 0$. Ha grado $n$ in $y$. Ogni $R \in \mathbb{C}[x, y]$ con $R(f, w) = 0$ è un multiplo di $P$, e $x \mapsto f$, $y \mapsto w$ induce un isomorfismo
$$ \mathbb{C}(x)[y]/(P) \cong \mathcal{M}(X) . $$ {#eq:acrv-field-quotient}
:::

::: proof
La prima affermazione segue dalla base. Per l'@eq:acrv-characteristic con $h = w$ esiste un $Q \in \mathbb{C}(x)[y]$ con termine principale $y^n$ e $Q(f, w) = 0$. Se $Q = AB$ con fattori di grado minore di $n$ in $y$, allora $A(f, w) B(f, w) = 0$ in un campo, quindi un fattore è $0$. Questo contraddice l'indipendenza di $1, \dots, w^{n - 1}$. Quindi $Q$ è irriducibile in $\mathbb{C}(x)[y]$. Per la @prop:pring-content-fraction, $Q = c P$ con $c \in \mathbb{C}(x)$ e $P$ primitivo in $\mathbb{C}[x][y]$, e $P$ è irriducibile in $\mathbb{C}[x, y]$ per la @prop:pring-irreducible-over-fraction-field.

Sia $R \in \mathbb{C}[x, y]$ con $R(f, w) = 0$. La divisione per $Q$ in $\mathbb{C}(x)[y]$ lascia un resto di grado minore di $n$ che si annulla in $(f, w)$, quindi il resto è $0$. Quindi $P$ divide $R$ in $\mathbb{C}(x)[y]$, e in $\mathbb{C}[x, y]$ per il @lem:pring-divides-primitive. Se $R$ è irriducibile, è una costante per $P$. La stessa divisione mostra che il nucleo di $\mathbb{C}(x)[y] \to \mathcal{M}(X)$ è $(P)$, e l'applicazione è suriettiva per la base.
:::

::: example ex:acrv-fields (I tre campi)
Su $y^2 = x^5 - 1$ la funzione $x$ ha grado $2$, e $y$ assume i due valori $\pm \sqrt{t^5 - 1}$ sopra un $t$ generico. Quindi $\mathcal{M}(X) = \mathbb{C}(x) + \mathbb{C}(x) \, y$. Su $\mathbb{C}/\Lambda$ prendi $f = \wp$ e $w = \wp'$, che è dispari: questo dà di nuovo il @thm:ell-rational-in-wp. Sulla quartica di Klein $1, y, y^2$ è una base di $\mathcal{M}(X)$ sopra $\mathbb{C}(x)$.
:::

La funzione $w$ deve separare una fibra. Su $y^2 = x^5 - 1$ le funzioni $f = x$ e $w = x^2$ soddisfano $w = f^2$, e generano solo $\mathbb{C}(x)$.

## Trovare l'equazione

Se $f$ e $w$ hanno i loro poli in un solo punto, l'equazione si può trovare con l'algebra lineare, come nei primi due esempi della Sezione 8.1.

::: algorithm alg:acrv-relation (Le relazioni di due funzioni con un polo) {lean="none: the proof that the method is correct is a long argument on the pole orders of truncated Laurent expansions, and it is not in Mathlib"}
In ingresso: un intero $N \geq 0$, e funzioni $f$ e $w$ su una superficie di Riemann compatta con poli di ordine $a, b \geq 1$ in $p$ e nessun altro polo. Sono date dai primi $N + 1$ coefficienti delle loro serie di Laurent in una carta centrata in $p$, a partire da $z^{-a}$ e $z^{-b}$.

In uscita: i monomi $f^i w^j$ con $a i + b j \leq N$, e una base delle relazioni lineari fra loro.

1. Elenca i monomi $f^i w^j$ con $a i + b j \leq N$ per ordine di polo.
2. Per ogni monomio calcola i coefficienti di $z^{-N}, \dots, z^{-1}, z^0$ nella sua serie di Laurent.
3. Sia $A$ la matrice con una colonna di $N + 1$ coefficienti per ogni monomio. Produci una base del nucleo di $A$ con la riduzione per righe.
:::

*Correttezza.* La serie $z^{ai + bj} f^i w^j$ è nota fino al termine $z^N$, quindi i coefficienti del passo 2 sono esatti. Una relazione lineare dà un vettore nel nucleo. Viceversa, sia $h$ la combinazione dei monomi con i coefficienti di un vettore del nucleo. Il suo polo in $p$ ha ordine al più $N$, e i coefficienti fino al termine costante sono $0$. Quindi $h$ è olomorfa su $X$ con $h(p) = 0$, e $h = 0$ per il @thm:rsurf-compact-constant. La funzione `Relations` lavora con numeri razionali esatti. Un `Series` contiene l'ordine del polo e i coefficienti, e `Monomials` esegue il passo 1.

```go file=examples/G6/curves/curves.go region=relation
// Relations returns the monomials of pole order at most n and a basis of the
// linear relations between them. Each series needs n + 1 coefficients.
func Relations(f, g Series, n int) ([]Monomial, [][]*big.Rat, error) {
    if f.Pole < 1 || g.Pole < 1 || len(f.C) <= n || len(g.C) <= n {
        return nil, nil, errors.New("curves: no pole or too few coefficients")
    }
    ms := Monomials(f.Pole, g.Pole, n)
    rows := make([][]*big.Rat, n+1) // rows[k] holds the coefficients of z^(k-n)
    for k := range rows {
        rows[k] = make([]*big.Rat, len(ms))
    }
    for c, m := range ms {
        s := power(f.C, m.I, power(g.C, m.J, one(n)))
        shift := n - f.Pole*m.I - g.Pole*m.J
        for k := range rows {
            rows[k][c] = new(big.Rat)
            if k >= shift {
                rows[k][c].Set(s[k-shift])
            }
        }
    }
    return ms, kernel(rows, len(ms)), nil
}
```

Per $\wp$ e $\wp'$ abbiamo $a = 2$, $b = 3$, $N = 6$, e la @prop:ell-wp-laurent dà i sette coefficienti di ogni serie:
$$ \wp = z^{-2} (1 + 3 G_4 z^4 + 5 G_6 z^6 + \cdots) , \qquad \wp' = z^{-3} (-2 + 6 G_4 z^4 + 20 G_6 z^6 + \cdots) . $$ {#eq:acrv-wp-series}
Il nucleo ha dimensione $1$, e l'output è $\wp'^2 - 4 \wp^3 + 60 G_4 \wp + 140 G_6 = 0$. Per $G_4 = \frac{1}{15}$ e $G_6 = 0$ questa è $\wp'^2 = 4 \wp^3 - 4 \wp$. Su $y^2 = x^5 - 1$ esiste una carta $s$ in $\infty$ con $x = s^{-2}$ e $y = s^{-5} (1 - s^{10})^{1/2} = s^{-5} (1 - \frac{1}{2} s^{10} - \cdots)$. Con $N = 10$ l'output è l'unica relazione $y^2 - x^5 + 1 = 0$. Con $N = 9$ non ce n'è nessuna.

::: check chk:acrv-function-field
1. Trova $c_1$ e $c_2$ del @lem:acrv-symmetric per $f = x$ e $h = x + y$ su $y^2 = x^5 - 1$.
2. Sia $X = \mathbb{P}^1$ e $f = z^2$. Trova $[\mathcal{M}(X) : \mathbb{C}(f)]$, una funzione $w$ e il polinomio $P$ corrispondente.
3. Su $y^2 = x^5 - 1$, quanto vale $[\mathcal{M}(X) : \mathbb{C}(y)]$?
:::
