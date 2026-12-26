---
title: Polinomi simmetrici
source: content/A5-galois-theory/02-splitting-fields/07-splf-symmetric.md
source_hash: "b630643f"
translator: agent
reviewed_by: ""
---

Siano $\alpha$ e $\beta$ le radici di $x^2 + bx + c$. In S15 abbiamo visto che $\alpha + \beta = -b$ e $\alpha\beta = c$ ([[vieta-formulas|formule di Viète]], @thm:vieta-formulas). Abbiamo anche visto che ogni [[symmetric-expression|espressione simmetrica]] in $\alpha$ e $\beta$, come $\alpha^2 + \beta^2 = b^2 - 2c$, si può calcolare a partire da $b$ e $c$ (@prop:vieta-symmetric). Lagrange vide che lo stesso vale per un numero qualsiasi di radici, e ne fece il punto di partenza del suo studio delle equazioni. Poiché un $K$-automorfismo permuta le radici, un'espressione che non cambia sotto alcuna permutazione delle radici è un candidato naturale per essere un elemento di $K$. Questa sezione dimostra che è davvero così.

## Polinomi simmetrici e simmetrici elementari

Sia $R$ un anello commutativo e $R[x_1, \dots, x_n]$ l'anello dei polinomi in $n$ variabili (@sec:pring-several). Una permutazione $\pi \in S_n$ vi agisce permutando le variabili:
$$ (\pi p)(x_1, \dots, x_n) = p(x_{\pi(1)}, \dots, x_{\pi(n)}) . $$

::: definition def:splf-symmetric (Polinomi simmetrici)
Un polinomio $p \in R[x_1, \dots, x_n]$ è un **polinomio simmetrico** quando $\pi p = p$ per ogni $\pi \in S_n$. I **polinomi simmetrici elementari** sono
$$ e_k = \sum_{i_1 < i_2 < \dots < i_k} x_{i_1}x_{i_2}\cdots x_{i_k}, \qquad k = 1, \dots, n , $$
con $e_0 = 1$ e $e_k = 0$ per $k > n$. Le **somme di potenze** sono $p_k = x_1^k + x_2^k + \dots + x_n^k$ per $k \geq 1$.
:::

::: lean def:splf-symmetric
:::

Per $n = 3$, con variabili $x, y, z$:
$$ e_1 = x + y + z, \qquad e_2 = xy + xz + yz, \qquad e_3 = xyz . $$
Somme e prodotti di polinomi simmetrici sono simmetrici, quindi i polinomi simmetrici formano un sottoanello. Questo contiene ogni polinomio in $e_1, \dots, e_n$. I polinomi simmetrici elementari sono i coefficienti del polinomio con radici $x_1, \dots, x_n$. Sviluppando il prodotto si ottiene
$$ (t - x_1)(t - x_2)\cdots(t - x_n) = t^n - e_1t^{n-1} + e_2t^{n-2} - \dots + (-1)^n e_n , $$ {#eq:splf-vieta}
dato che il coefficiente di $t^{n-k}$ raccoglie un prodotto di $k$ tra gli $x_i$ per ogni scelta di $k$ fattori. Sono le formule di Viète per $n$ radici. Per un polinomio monico $f = x^n + a_{n-1}x^{n-1} + \dots + a_0$ che si spezza come $\prod(x - \alpha_i)$, dicono che $e_k(\alpha_1, \dots, \alpha_n) = (-1)^k a_{n-k}$.

## Il teorema fondamentale

La dimostrazione mette in ordine i monomi. Scrivi $x^a = x_1^{a_1}\cdots x_n^{a_n}$ per $a = (a_1, \dots, a_n)$. Ordina gli esponenti in ordine lessicografico: $a > b$ quando la prima componente non nulla di $a - b$ è positiva. Così $x^3 > x^2y^5 > x^2y > xyz$. È un ordine totale, e rispetta i prodotti: se $a > b$ allora $a + c > b + c$. Il termine direttore di un $p$ non nullo è il suo termine $c\,x^a$ con il più grande $a$. Il termine direttore di un prodotto è il prodotto dei termini direttori. Per questo il prodotto dei coefficienti direttori deve essere non nullo, e lo è quando $R$ è un dominio, o quando uno di essi è 1.

La dimostrazione si basa su due fatti sui termini direttori.

1. Se $p$ è simmetrico con termine direttore $c\,x^a$, allora $a_1 \geq a_2 \geq \dots \geq a_n$. Infatti, se $a_i < a_{i+1}$, scambiando $x_i$ e $x_{i+1}$ si ottiene il termine $c\,x^{a'}$ di $p$ con $a_i$ e $a_{i+1}$ scambiati. Allora $a' > a$, il che contraddice la scelta di $a$.
2. Il termine direttore di $e_k$ è $x_1x_2\cdots x_k$. Quindi il termine direttore di $e_1^{b_1}e_2^{b_2}\cdots e_n^{b_n}$ è
$$ x_1^{b_1 + b_2 + \dots + b_n}\, x_2^{b_2 + \dots + b_n} \cdots x_n^{b_n} . $$

Dato $a_1 \geq \dots \geq a_n$, la scelta $b_i = a_i - a_{i+1}$ (con $a_{n+1} = 0$) rende questo termine direttore $x^a$. Sottraendo quindi $c\,e_1^{b_1}\cdots e_n^{b_n}$ da $p$ si elimina il suo termine direttore.

::: theorem thm:splf-symmetric-fundamental (Il teorema fondamentale sui polinomi simmetrici)
Ogni polinomio simmetrico $p \in R[x_1, \dots, x_n]$ è un polinomio in $e_1, \dots, e_n$ con coefficienti in $R$: esiste $q \in R[y_1, \dots, y_n]$ tale che $p = q(e_1, \dots, e_n)$. Il polinomio $q$ è unico.
:::

::: proof
Esistenza. Sia $p \neq 0$ simmetrico di grado totale $d$, con termine direttore $c\,x^a$. Per il fatto 1, $a_1 \geq \dots \geq a_n$. Con $b_i = a_i - a_{i+1}$, poni $p' = p - c\,e_1^{b_1}\cdots e_n^{b_n}$. Per il fatto 2, $p'$ non ha il termine $x^a$, quindi è nullo oppure il suo esponente direttore è minore di $a$. È simmetrico e il suo grado totale è al più $d$, poiché $e_1^{b_1}\cdots e_n^{b_n}$ è omogeneo di grado $b_1 + 2b_2 + \dots + nb_n = a_1 + \dots + a_n \le d$. Esistono solo un numero finito di esponenti di grado totale al più $d$, quindi ripetendo il passo si raggiunge 0 dopo un numero finito di passi. Sommando i termini sottratti si scrive $p$ come polinomio negli $e_k$.

Unicità. Basta mostrare che $q(e_1, \dots, e_n) \neq 0$ per $q \neq 0$. Sia $q = \sum c_b\,y^b$. Per il fatto 2, $b \mapsto (b_1 + \dots + b_n, b_2 + \dots + b_n, \dots, b_n)$ è l'esponente direttore di $e^b = e_1^{b_1}\cdots e_n^{b_n}$, e questa applicazione è iniettiva. Quindi i prodotti $e^b$ con $c_b \neq 0$ hanno esponenti direttori distinti. Il più grande di essi compare in un solo $e^b$, con coefficiente $c_b \neq 0$, e nessun altro termine lo annulla.
:::

::: lean thm:splf-symmetric-fundamental
:::

La dimostrazione è un algoritmo. La @fig:splf-symmetric-reduction lo esegue su $x^3 + y^3 + z^3$.

::: algorithm alg:splf-symmetric-reduce (Scrivere un polinomio simmetrico con quelli elementari)
1. Poni $q = 0$
2. finché $p \neq 0$
3. | sia $c\,x^a$ il termine direttore di $p$, con $a_1 \geq \dots \geq a_n$
4. | poni $b_i = a_i - a_{i+1}$ per $i = 1, \dots, n$, con $a_{n+1} = 0$
5. | aggiungi $c\,y_1^{b_1}\cdots y_n^{b_n}$ a $q$, e sottrai $c\,e_1^{b_1}\cdots e_n^{b_n}$ da $p$
6. restituisci $q$
:::

::: example ex:splf-sum-cubes (La somma di tre cubi)
Sia $p = x^3 + y^3 + z^3$. Il suo termine direttore è $x^3$, con $a = (3, 0, 0)$ e $b = (3, 0, 0)$. Poiché $e_1^3 = p + 3\sum x^2y + 6xyz$, dove $\sum x^2y$ è la somma dei sei termini $x^2y, x^2z, y^2x, y^2z, z^2x, z^2y$,
$$ p - e_1^3 = -3\textstyle\sum x^2y - 6xyz . $$
Il suo termine direttore è $-3x^2y$, con $a = (2, 1, 0)$ e $b = (1, 1, 0)$. Poiché $e_1e_2 = \sum x^2y + 3xyz$,
$$ p - e_1^3 + 3e_1e_2 = 3xyz = 3e_3 . $$
Quindi $x^3 + y^3 + z^3 = e_1^3 - 3e_1e_2 + 3e_3$.
:::

::: figure fig:splf-symmetric-reduction {fig=a5-splf-symmetric-reduction width=0.95}
L'algoritmo del termine direttore su $x^3 + y^3 + z^3$. Gli esponenti $(a_1, a_2, a_3)$ di grado 3 con $a_1 \geq a_2 \geq a_3$ sono elencati in ordine lessicografico da sinistra a destra: $(3,0,0)$, $(2,1,0)$, $(1,1,1)$. Ogni passo elimina il termine direttore, e il termine direttore successivo è minore. I tre passi sottraggono $e_1^3$, $-3e_1e_2$ e $3e_3$.
:::

La funzione `Reduce` del pacchetto `symmetric` esegue l'algoritmo con coefficienti razionali esatti e registra ogni passo.

```go file=examples/A5/symmetric/symmetric.go region=reduce
for !p.IsZero() {
    a, c := Lead(p) // a_1 >= a_2 >= ... >= a_n, since p is symmetric
    b := make([]int, n)
    term := Monomial(c, make([]int, n))
    for i := 0; i < n; i++ {
        b[i] = a[i]
        if i+1 < n {
            b[i] -= a[i+1]
        }
        term = Mul(term, Pow(es[i], b[i]))
    }
    out.add(b, c)
    steps = append(steps, Step{Lead: a, Coeff: new(big.Rat).Set(c), Exps: b})
    p = Add(p, big.NewRat(-1, 1), term) // the leading term cancels
}
```

Il teorema ha la conseguenza che usava Lagrange.

::: corollary cor:splf-symmetric-roots (Funzioni simmetriche delle radici) {lean="none: the proof is long and is left to a later pass"}
Sia $f \in K[x]$ monico di grado $n$, e supponiamo che si spezzi su $L$ come $\prod(x - \alpha_i)$. Se $p \in K[x_1, \dots, x_n]$ è simmetrico, allora $p(\alpha_1, \dots, \alpha_n) \in K$.
:::

::: proof
Scrivi $p = q(e_1, \dots, e_n)$ con $q$ su $K$ per il @thm:splf-symmetric-fundamental. Per l'@eq:splf-vieta, ogni $e_k(\alpha_1, \dots, \alpha_n) = (-1)^k a_{n-k}$ appartiene a $K$, quindi $p(\alpha_1, \dots, \alpha_n) = q(-a_{n-1}, a_{n-2}, \dots)$ appartiene a $K$.
:::

Ad esempio, le radici di $x^3 - 2$ hanno $e_1 = e_2 = 0$ e $e_3 = 2$. Quindi la somma dei loro cubi è $0 - 0 + 3 \cdot 2 = 6$, come segue anche da $\alpha^3 = 2$ per ogni radice.

## Identità di Newton

Le somme di potenze sono simmetriche, quindi ogni $p_k$ è un polinomio negli $e_i$. Newton trovò per esse una ricorsione, le **identità di Newton**, che evita l'algoritmo generale.

::: proposition prop:splf-newton-identities (Identità di Newton)
In $R[x_1, \dots, x_n]$, per ogni $m \geq 1$,
$$ p_m - e_1p_{m-1} + e_2p_{m-2} - \dots + (-1)^{m-1}e_{m-1}p_1 + (-1)^m m\,e_m = 0 , $$
con $e_k = 0$ per $k > n$.
:::

::: proof
Sia $E(t) = \prod_{i=1}^n (1 - x_it)$. Sviluppando il prodotto come nell'@eq:splf-vieta si ottiene $E(t) = \sum_{k=0}^n (-1)^k e_k t^k$. La sua derivata rispetto a $t$ è
$$ -E'(t) = \sum_{i=1}^n x_i \prod_{j \neq i}(1 - x_jt) . $$
Fissa $m$, e calcola modulo $t^{m+1}$. Poiché $(1 - x_it)(1 + x_it + \dots + x_i^m t^m) = 1 - x_i^{m+1}t^{m+1}$,
$$ \prod_{j \neq i}(1 - x_jt) \equiv E(t)\,(1 + x_it + \dots + x_i^mt^m) \pmod{t^{m+1}} . $$
Moltiplica per $x_it$ e somma su $i$. Si ottiene
$$ -tE'(t) \equiv E(t)\,(p_1t + p_2t^2 + \dots + p_mt^m) \pmod{t^{m+1}} . $$
Il coefficiente di $t^m$ a sinistra è $-m(-1)^m e_m$. A destra è $\sum_{k=0}^{m-1}(-1)^k e_k p_{m-k}$. Portando tutto da una parte si ottiene l'identità.
:::

::: lean prop:splf-newton-identities
:::

I casi $m = 1, 2, 3$ danno
$$ p_1 = e_1, \qquad p_2 = e_1p_1 - 2e_2 = e_1^2 - 2e_2, \qquad p_3 = e_1p_2 - e_2p_1 + 3e_3 = e_1^3 - 3e_1e_2 + 3e_3 . $$
L'ultima coincide con l'@ex:splf-sum-cubes. Per $m > n$ l'ultimo termine è 0, e ogni $p_m$ è una combinazione delle $n$ somme precedenti. Lette al contrario, le identità danno $e_m$ a partire da $p_1, \dots, p_m$ quando si può dividere per $m$ in $R$, come in $\mathbb{Q}$.

::: algorithm alg:splf-newton (Somme di potenze dai polinomi simmetrici elementari)
1. Poni $p_0 = n$
2. per $m = 1, 2, \dots, k$
3. | poni $p_m = \sum_{i=1}^{m-1} (-1)^{i-1}e_ip_{m-i} + (-1)^{m-1}m\,e_m$, con $e_i = 0$ per $i > n$
4. restituisci $p_1, \dots, p_k$
:::

La funzione `PowerSums` prende numeri $e_1, \dots, e_n$, i coefficienti di un polinomio con i segni dell'@eq:splf-vieta, e restituisce le somme di potenze delle sue radici senza trovare le radici.

```go file=examples/A5/symmetric/symmetric.go region=newton
for m := 1; m <= k; m++ {
    s := new(big.Rat)
    for i := 1; i <= m && i <= n; i++ {
        t := new(big.Rat)
        if i == m {
            t.Mul(big.NewRat(int64(m), 1), e[i])
        } else {
            t.Mul(e[i], p[m-i])
        }
        if i%2 == 0 {
            t.Neg(t)
        }
        s.Add(s, t)
    }
    p[m] = s
}
```

::: example ex:splf-newton-123 (Somme di potenze di 1, 2, 3)
Le radici $1, 2, 3$ di $(x - 1)(x - 2)(x - 3) = x^3 - 6x^2 + 11x - 6$ hanno $e_1 = 6$, $e_2 = 11$ e $e_3 = 6$. Le identità di Newton danno
$$ p_1 = 6, \quad p_2 = 36 - 22 = 14, \quad p_3 = 84 - 66 + 18 = 36, \quad p_4 = 216 - 154 + 36 = 98 . $$
Direttamente, $1 + 4 + 9 = 14$, $1 + 8 + 27 = 36$ e $1 + 16 + 81 = 98$. La funzione `Elementaries` esegue le identità al contrario e recupera $6, 11, 6$ da $6, 14, 36$.
:::

## Il risultante

Una funzione simmetrica delle radici di due polinomi stabilisce se hanno una radice comune e trova un polinomio per $\alpha + \beta$.

::: definition def:splf-resultant (Risultante)
Siano $f = a\prod_{i=1}^m(x - \alpha_i)$ e $g = b\prod_{j=1}^n(x - \beta_j)$ di gradi $m, n \geq 1$, con tutte le radici in un campo $L \supseteq K$. Il **risultante** di $f$ e $g$ è
$$ \operatorname{Res}(f, g) = a^n\prod_{i=1}^m g(\alpha_i) = a^nb^m\prod_{i=1}^m\prod_{j=1}^n(\alpha_i - \beta_j) . $$
:::

::: lean def:splf-resultant
:::

Il prodotto $\prod_i g(\alpha_i)$ è un polinomio simmetrico negli $\alpha_i$ con coefficienti in $K$. Quindi $\operatorname{Res}(f, g)$ appartiene a $K$, per il @cor:splf-symmetric-roots applicato a $f/a$. È 0 esattamente quando qualche $\alpha_i$ è uguale a qualche $\beta_j$, cioè quando $f$ e $g$ hanno una radice comune. Ad esempio $\operatorname{Res}((x - 1)(x - 2), x^2 + 1) = g(1)g(2) = 2 \cdot 5 = 10$.

Il risultante si può calcolare senza le radici. La matrice di Sylvester di $f = \sum_0^m a_ix^i$ e $g = \sum_0^n b_jx^j$ è una matrice quadrata di dimensione $m + n$. Le sue prime $n$ righe contengono i coefficienti $a_m, \dots, a_0$ di $f$, ogni riga spostata di una posizione verso destra rispetto alla precedente. Le sue ultime $m$ righe contengono $b_n, \dots, b_0$ allo stesso modo. Per $m = n = 2$:
$$ S(f, g) = \begin{pmatrix} a_2 & a_1 & a_0 & 0 \\ 0 & a_2 & a_1 & a_0 \\ b_2 & b_1 & b_0 & 0 \\ 0 & b_2 & b_1 & b_0 \end{pmatrix} . $$
Allora $\operatorname{Res}(f, g) = \det S(f, g)$ (@exr:splf-sylvester). Quindi il risultante è un polinomio nei coefficienti di $f$ e $g$ con coefficienti interi, e ha senso quando i coefficienti appartengono a un anello come $K[y]$.

::: proposition prop:splf-resultant-sum (Un polinomio per la somma di due radici) {lean="none: the product formula for the resultant of f(x) and g(y - x) is long and left to a later pass"}
Siano $f, g \in K[x]$ monici di gradi $m$ e $n$, con radici $\alpha_1, \dots, \alpha_m$ e $\beta_1, \dots, \beta_n$. Allora
$$ h(y) = \operatorname{Res}_x\bigl(f(x), g(y - x)\bigr) = \prod_{i=1}^m\prod_{j=1}^n(y - \alpha_i - \beta_j) . $$
È un polinomio monico in $K[y]$ di grado $mn$, e ogni somma $\alpha_i + \beta_j$ è una sua radice.
:::

::: proof
Lavoriamo nel campo $L(y)$ delle funzioni razionali su un campo $L$ in cui $f$ e $g$ si spezzano. Come polinomio in $x$, $G(x) = g(y - x)$ ha grado $n$ e radici $y - \beta_j$. Poiché $f$ è monico, la definizione dà
$$ \operatorname{Res}_x(f, G) = \prod_{i=1}^m G(\alpha_i) = \prod_{i=1}^m g(y - \alpha_i) = \prod_{i=1}^m\prod_{j=1}^n(y - \alpha_i - \beta_j) . $$
Il membro di destra è monico di grado $mn$ in $y$. I suoi coefficienti sono polinomi su $K$ negli $\alpha_i$ e $\beta_j$, simmetrici in ciascun insieme separatamente. Usiamo il @thm:splf-symmetric-fundamental una volta per i $\beta_j$, con coefficienti in $K[x_1, \dots, x_m]$. Per l'unicità il risultato è ancora simmetrico negli $x_i$, quindi il teorema si applica ancora una volta, agli $\alpha_i$. Allora ogni coefficiente è un polinomio su $K$ nei coefficienti di $f$ e $g$, quindi appartiene a $K$.
:::

::: example ex:splf-resultant-sqrt23 (Un polinomio per √2 + √3)
Prendi $f = x^2 - 2$ e $g = x^2 - 3$. Allora
$$ h(y) = \prod_{\pm, \pm}(y \mp \sqrt 2 \mp \sqrt 3) = \bigl((y - \sqrt 2)^2 - 3\bigr)\bigl((y + \sqrt 2)^2 - 3\bigr) = (y^2 - 1)^2 - 8y^2 = y^4 - 10y^2 + 1 , $$
il polinomio minimo di $\sqrt 2 + \sqrt 3$ dall'@ex:fext-minpoly-examples. Il determinante di Sylvester dà lo stesso polinomio senza usare radicali.
:::

La funzione `ResultantY` calcola $\operatorname{Res}_x(f(x), g(x, y))$ come polinomio in $y$. Il suo grado in $y$ è al più $D = \deg f \cdot \deg_y g$. Quindi la funzione valuta il determinante di Sylvester in $y = 0, 1, \dots, D$ su $\mathbb{Q}$, e interpola.

::: algorithm alg:splf-resultant (Il risultante su Q[y] per valutazione)
1. Poni $D = \deg f \cdot \deg_y g$
2. per $k = 0, 1, \dots, D$
3. | forma $g(x, k) \in \mathbb{Q}[x]$, e fermati se il suo grado in $x$ diminuisce
4. | calcola $r_k = \det S(f, g(x, k))$ con l'eliminazione di Gauss
5. restituisci il polinomio di grado al più $D$ che passa per i punti $(k, r_k)$
:::

```go file=examples/A5/symmetric/symmetric.go region=resultant
for k := 0; k <= d; k++ {
    y := big.NewRat(int64(k), 1)
    gy := g.at(y)
    if gy.Degree() != n {
        return nil, fmt.Errorf("symmetric: the degree of g in x drops at y = %d", k)
    }
    xs = append(xs, y)
    vs = append(vs, Resultant(f, gy))
}
```

L'@exr:splf-resultant-sextic lo esegue su $\sqrt 2 + \sqrt[3]{3}$.

::: pitfall pit:splf-resultant-not-minimal (Il risultante può non essere irriducibile)
Il polinomio $h$ della @prop:splf-resultant-sum ha la radice $\alpha + \beta$, ma può avere fattori ripetuti o aggiuntivi. Per $f = g = x^2 - 2$ è $y^2(y^2 - 8)$, con radici $0, 0, \pm 2\sqrt 2$. Il polinomio minimo di $\sqrt 2 + \sqrt 2$ è il fattore $y^2 - 8$.
:::

::: check chk:splf-symmetric
1. Scrivi $x^2y + xy^2$ in termini di $e_1$ ed $e_2$ per $n = 2$.
2. Le radici di $x^3 - x - 1$ hanno $e_1 = 0$, $e_2 = -1$, $e_3 = 1$. Calcola $p_2$ e $p_3$.
3. Calcola $\operatorname{Res}(x^2 - 1, x^2 - 4)$ dalla definizione.
4. $x^2 + y^2 + z^2 - xy$ è simmetrico?
:::
