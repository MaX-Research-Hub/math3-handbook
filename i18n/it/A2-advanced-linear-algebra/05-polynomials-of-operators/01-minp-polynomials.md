---
title: Polinomi su un campo
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/01-minp-polynomials.md
source_hash: "cfe4d2d1"
translator: agent
reviewed_by: ""
---

Sia $F$ un campo. Un polinomio su $F$ è un'espressione $p(x) = a_0 + a_1 x + \dots + a_m x^m$ con coefficienti $a_i$ in $F$. Due polinomi sono uguali quando i loro coefficienti sono uguali. I polinomi su $F$ formano l'insieme $F[x]$, con la somma e il prodotto abituali. Se $a_m \neq 0$, il grado di $p$ è $m$ e $a_m$ è il suo coefficiente direttore. Il polinomio nullo non ha grado, e gli assegniamo il grado $-\infty$. Un polinomio è monico quando il suo coefficiente direttore è $1$.

Su un campo finito, un polinomio non coincide con la funzione che esso definisce. Su $\mathbb{F}_2$, il polinomio $x^2 + x$ non è nullo, ma il suo valore in $0$ e in $1$ è $0$. Ecco perché confrontiamo i coefficienti, non i valori.

Il coefficiente direttore di $pq$ è il prodotto dei coefficienti direttori di $p$ e $q$. Un prodotto di elementi non nulli di un campo non è nullo, quindi
$$ \deg(pq) = \deg p + \deg q. $$
In particolare $pq \neq 0$ quando $p \neq 0$ e $q \neq 0$, e possiamo semplificare: se $pq = pr$ e $p \neq 0$, allora $q = r$.

## Divisione con resto

::: proposition prop:minp-division (Divisione con resto)
Siano $a$ e $b$ polinomi su $F$, con $b \neq 0$. Esistono polinomi $q$ e $r$ unici tali che
$$ a = qb + r, \qquad \deg r < \deg b. $$
:::

::: proof
Esistenza, per induzione sul grado di $a$. Se $\deg a < \deg b$, prendiamo $q = 0$ e $r = a$. Altrimenti sia $a$ di grado $m$ e coefficiente direttore $\alpha$, e sia $b$ di grado $n \leq m$ e coefficiente direttore $\beta$. Il polinomio $a_1 = a - (\alpha / \beta) x^{m - n} b$ ha grado minore di $m$, perché i termini di grado $m$ si annullano. Per induzione, $a_1 = q_1 b + r$ con $\deg r < \deg b$. Allora $a = (q_1 + (\alpha / \beta) x^{m-n}) b + r$.

Unicità. Se $qb + r = q'b + r'$, allora $(q - q')b = r' - r$. Il membro di destra ha grado minore di $\deg b$. Se $q \neq q'$, il membro di sinistra ha grado almeno $\deg b$. Quindi $q = q'$, e allora $r = r'$.
:::

::: lean prop:minp-division
:::

La dimostrazione è la divisione tra polinomi, e funziona su ogni campo perché si divide soltanto per il coefficiente direttore $\beta \neq 0$ di $b$. Chiamiamo $q$ il [quoziente]{.idx} e $r$ il [resto]{.idx}. Diciamo che $b$ divide $a$, e scriviamo $b \mid a$, quando il resto è $0$.

::: algorithm alg:minp-divmod (Divisione con resto)
1. poni $q = 0$ e $r = a$
2. finché $\deg r \geq \deg b$
3. | sia $k = \deg r - \deg b$ e $c = (\text{coefficiente direttore di } r) / (\text{coefficiente direttore di } b)$
4. | aggiungi $c x^k$ a $q$, e sottrai $c x^k b$ da $r$
5. restituisci $q$ e $r$
:::

```go file=examples/A2/poly/poly.go region=divmod
r = FromRats(a)
n := b.Degree()
q = make(Poly, max(r.Degree()-n+1, 0))
for i := range q {
    q[i] = new(big.Rat)
}
inv := new(big.Rat).Inv(b[n])
for r.Degree() >= n {
    k := r.Degree() - n                  // the next term of q is c x^k
    c := new(big.Rat).Mul(r.Lead(), inv) // it cancels the leading term of r
    q[k] = c
    for i := 0; i <= n; i++ {
        r[i+k].Sub(r[i+k], new(big.Rat).Mul(c, b[i]))
    }
    r = r.trim()
}
return q.trim(), r
```

Il pacchetto `examples/A2/poly` memorizza un polinomio come lista dei suoi coefficienti razionali, così l'aritmetica è esatta. Per esempio, divide $x^4 + 1$ per $x^2 + x + 1$ e trova
$$ x^4 + 1 = (x^2 - x)(x^2 + x + 1) + (x + 1). $$
Con $b = x - c$ il resto è una costante e ponendo $x = c$ si vede che è $a(c)$. Quindi $x - c$ divide $a$ esattamente quando $a(c) = 0$: questo è il teorema del fattore, ora valido su un campo qualsiasi. Un polinomio non nullo di grado $m$ ha al massimo $m$ radici in $F$, poiché ogni radice permette di raccogliere un fattore di grado $1$.

## Massimo comun divisore

::: definition def:minp-gcd (Massimo comun divisore)
Siano $a$ e $b$ polinomi su $F$, non entrambi nulli. Un [massimo comun divisore]{.idx} di $a$ e $b$ è un polinomio monico $g$ che divide $a$ e $b$ ed è divisibile per ogni divisore comune di $a$ e $b$. Scriviamo $g = \gcd(a, b)$. Quando $\gcd(a, b) = 1$, i polinomi $a$ e $b$ sono primi tra loro.
:::

::: lean def:minp-gcd
:::

Due polinomi monici che si dividono a vicenda sono uguali. Quindi il massimo comun divisore è al massimo uno. La proposizione seguente mostra che esiste, e che è una combinazione di $a$ e $b$.

::: proposition prop:minp-bezout (Bézout)
Siano $a$ e $b$ polinomi su $F$, non entrambi nulli. Allora $\gcd(a, b)$ esiste, e ci sono polinomi $s$ e $t$ tali che
$$ sa + tb = \gcd(a, b). $$
È il polinomio monico di grado minimo della forma $sa + tb$.
:::

::: proof
L'insieme $I = \{sa + tb : s, t \in F[x]\}$ contiene un polinomio non nullo. Sia $g$ un polinomio di grado minimo in $I \setminus \{0\}$, e dividiamolo per il suo coefficiente direttore, così che $g$ sia monico e appartenga ancora a $I$. Dividiamo $a$ per $g$: $a = qg + r$ con $\deg r < \deg g$. Allora $r = a - qg$ appartiene a $I$, e il suo grado è minore di quello di $g$, quindi $r = 0$. Quindi $g \mid a$, e nello stesso modo $g \mid b$. Se $d$ divide $a$ e $b$, allora $d$ divide $sa + tb = g$. Quindi $g$ è il massimo comun divisore.
:::

::: lean prop:minp-bezout
:::

La dimostrazione non fornisce un metodo per trovare $s$ e $t$. Lo fa [[euclidean-algorithm|l'algoritmo di Euclide]]. Dividi $a$ per $b$, poi $b$ per il resto, e continua finché il resto è $0$:
$$ r_0 = a, \quad r_1 = b, \quad r_{i-1} = q_i r_i + r_{i+1}. $$
Un divisore comune di $r_{i-1}$ e $r_i$ divide $r_{i+1}$, e un divisore comune di $r_i$ e $r_{i+1}$ divide $r_{i-1}$. Quindi tutte le coppie $(r_{i-1}, r_i)$ hanno gli stessi divisori comuni, e l'ultimo resto non nullo, reso monico, è il massimo comun divisore. I gradi diminuiscono a ogni passo, quindi l'algoritmo si ferma dopo al massimo $\deg b + 1$ divisioni (@fig:minp-euclid-steps). Se teniamo $r_i = s_i a + t_i b$ per ogni resto, alla fine otteniamo $s$ e $t$.

::: algorithm alg:minp-gcd (Algoritmo di Euclide esteso)
1. Poni $(r_0, s_0, t_0) = (a, 1, 0)$ e $(r_1, s_1, t_1) = (b, 0, 1)$
2. finché $r_1 \neq 0$
3. | dividi: $r_0 = q r_1 + r$
4. | sostituisci $(r_0, r_1)$ con $(r_1, r)$, $(s_0, s_1)$ con $(s_1, s_0 - q s_1)$ e $(t_0, t_1)$ con $(t_1, t_0 - q t_1)$
5. sia $c$ il coefficiente direttore di $r_0$
6. restituisci $g = r_0 / c$, $s = s_0 / c$ e $t = t_0 / c$
:::

```go file=examples/A2/poly/poly.go region=gcd
r0, r1 := FromRats(a), FromRats(b)
s0, s1 := New(1), Poly{} // invariant: r0 = s0 a + t0 b
t0, t1 := Poly{}, New(1) // and r1 = s1 a + t1 b
for !r1.IsZero() {
    q, r := DivMod(r0, r1)
    r0, r1 = r1, r
    s0, s1 = s1, Sub(s0, Mul(q, s1))
    t0, t1 = t1, Sub(t0, Mul(q, t1))
}
if r0.IsZero() {
    return Poly{}, Poly{}, Poly{}
}
c := new(big.Rat).Inv(r0.Lead()) // make the gcd monic
return Scale(c, r0), Scale(c, s0), Scale(c, t0)
```

::: figure fig:minp-euclid-steps {fig=a2-minp-euclid-steps width=0.85}
I gradi dei resti nell'algoritmo di Euclide. Per $x^6 + 1$ e $x^5 + 2x^3 + x + 1$ su $\mathbb{Q}$, ogni passo abbassa il grado di uno, e il massimo comun divisore è $1$. Per $x^3 - 1$ e $x^2 - 1$, il secondo resto è $0$, e il massimo comun divisore è $x - 1$.
:::

::: example ex:minp-gcd (Un massimo comun divisore e i suoi coefficienti di Bézout)
Siano $a = x^3 - 1$ e $b = x^2 - 1$ su $\mathbb{Q}$. La prima divisione dà $x^3 - 1 = x(x^2 - 1) + (x - 1)$. La seconda dà $x^2 - 1 = (x + 1)(x - 1) + 0$. Quindi $\gcd(a, b) = x - 1$, e la prima riga dà $x - 1 = 1 \cdot a - x \cdot b$: qui $s = 1$ e $t = -x$.
:::

## Polinomi irriducibili e scomposizione

::: definition def:minp-irreducible (Polinomio irriducibile)
Un polinomio $p$ su $F$ di grado almeno $1$ è un **polinomio irriducibile** su $F$ quando non è il prodotto di due polinomi su $F$ di grado minore.
:::

::: lean def:minp-irreducible
:::

L'irriducibilità dipende dal campo. Ogni polinomio di grado $1$ è irriducibile. Un polinomio di grado $2$ o $3$ che non è irriducibile ha un fattore di grado $1$, quindi è irriducibile su $F$ esattamente quando non ha radici in $F$.

::: example ex:minp-irreducible (Lo stesso polinomio su quattro campi)
1. Su $\mathbb{Q}$, $x^2 - 2$ è irriducibile, perché $\sqrt{2}$ non è razionale. Su $\mathbb{R}$ è $(x - \sqrt{2})(x + \sqrt{2})$.
2. Su $\mathbb{R}$, $x^2 + 1$ è irriducibile, perché non ha radici reali. Su $\mathbb{C}$ è $(x - i)(x + i)$.
3. Su $\mathbb{F}_2$, $x^2 + 1 = (x + 1)^2$, perché $2x = 0$. Invece $x^2 + x + 1$ è irriducibile su $\mathbb{F}_2$: i suoi valori in $0$ e in $1$ sono entrambi $1$.
4. Su $\mathbb{C}$, i polinomi irriducibili sono quelli di grado $1$, per il teorema fondamentale dell'algebra. Su $\mathbb{R}$ sono quelli di grado $1$ e quelli di grado $2$ senza radici reali (@exr:minp-irreducible).
:::

I polinomi irriducibili svolgono il ruolo dei primi di F1. Il passo centrale è lo stesso che per gli interi.

::: lemma lem:minp-euclid (Lemma di Euclide)
Sia $p$ irriducibile. Se $p$ divide $ab$, allora $p$ divide $a$ oppure $p$ divide $b$.
:::

::: proof
I divisori monici di $p$ sono $1$ e $p$ diviso per il suo coefficiente direttore. Se $p$ non divide $a$, allora $\gcd(p, a) = 1$, quindi $sp + ta = 1$ per certi $s$ e $t$. Moltiplichiamo per $b$: $b = spb + tab$. Il polinomio $p$ divide entrambi i termini, quindi divide $b$.
:::

::: lean lem:minp-euclid
:::

::: proposition prop:minp-unique-factorization (Unicità della fattorizzazione)
Ogni polinomio monico $a$ su $F$ di grado almeno $1$ è un prodotto $a = p_1 p_2 \cdots p_k$ di polinomi irriducibili monici. I fattori sono unici a meno del loro ordine.
:::

::: proof
Esistenza, per induzione sul grado. Se $a$ è irriducibile, prendiamo $k = 1$. Altrimenti $a = bc$ con $b$ e $c$ di grado minore, che possiamo prendere monici. Fattorizziamo $b$ e $c$, e uniamo le liste.

Unicità, per induzione su $k$. Sia $p_1 \cdots p_k = p'_1 \cdots p'_l$. Per il @lem:minp-euclid, applicato più volte, $p_1$ divide qualche $p'_j$. Entrambi sono monici e irriducibili, quindi $p_1 = p'_j$. Semplifichiamolo, e applichiamo l'induzione ai due prodotti più corti.
:::

::: lean prop:minp-unique-factorization
:::

Raggruppiamo i fattori uguali e scriviamo $a = p_1^{e_1} \cdots p_k^{e_k}$ con $p_i$ monici irriducibili distinti. Allora i divisori monici di $a$ sono i prodotti $p_1^{d_1} \cdots p_k^{d_k}$ con $0 \leq d_i \leq e_i$, e $\gcd(a, b)$ prende per ogni $p_i$ l'esponente minore. Quando un polinomio è un prodotto di fattori di grado $1$, diciamo che esso si [spezza]{.idx} su $F$. Ogni polinomio si spezza su $\mathbb{C}$.

::: check chk:minp-polynomials
Calcola $\gcd(x^4 - 1, x^3 + x^2 + x + 1)$ su $\mathbb{Q}$ con l'algoritmo di Euclide. Il polinomio $x^3 + x + 1$ è irriducibile su $\mathbb{F}_2$?
:::
