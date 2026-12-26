---
title: Anelli di polinomi
source: content/A4-rings/05-polynomial-rings/01-pring-polynomials.md
source_hash: "898d0b5e"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo incontrato l'anello $R[x]$ dei polinomi con coefficienti in un anello commutativo $R$, con la regola del prodotto @eq:rng-poly-product. Questa sezione rende esatta la definizione e studia il grado, gli elementi invertibili e gli omomorfismi da $R[x]$. In questo capitolo ogni anello è commutativo, con $1$.

## Polinomi come successioni

Che cos'è la lettera $x$? A scuola rappresenta un numero. Ma su $\mathbb{F}_p$ il polinomio $x^p - x$ è nullo in ogni punto, per il piccolo teorema di Fermat (@cor:idom-fermat), e non vogliamo che $x^p - x$ sia il polinomio nullo. Quindi un polinomio non è una funzione. È il suo elenco di coefficienti.

::: definition def:pring-polynomial-ring (Anello dei polinomi)
Sia $R$ un anello commutativo. L'**anello dei polinomi** $R[x]$ è l'insieme delle successioni $(a_0, a_1, a_2, \dots)$ di elementi di $R$ in cui solo un numero finito di $a_i$ è diverso da $0$. La somma si prende termine a termine. Il prodotto di $(a_i)$ e $(b_j)$ è $(c_k)$ con
$$ c_k = \sum_{i + j = k} a_i b_j = a_0 b_k + a_1 b_{k-1} + \dots + a_k b_0 . $$
:::

::: lean def:pring-polynomial-ring
:::

Gli assiomi dell'anello si verificano direttamente. Ogni $c_k$ è una somma finita e al più un numero finito di $c_k$ è non nullo. Lo zero è $(0, 0, \dots)$ e l'identità è $(1, 0, 0, \dots)$. Per l'associatività, il coefficiente di indice $k$ sia in $(fg)h$ sia in $f(gh)$ è la somma di $a_i b_j c_l$ con $i + j + l = k$. Il prodotto è commutativo poiché lo è $R$.

Sia $x = (0, 1, 0, 0, \dots)$. La regola del prodotto dà $x^n = (0, \dots, 0, 1, 0, \dots)$ con l'$1$ in posizione $n$. Identifichiamo $a$ in $R$ con $(a, 0, 0, \dots)$, come nel Capitolo 1. Allora
$$ (a_0, a_1, \dots, a_m, 0, \dots) = a_0 + a_1 x + \dots + a_m x^m , $$
e siamo di nuovo alla notazione abituale. Due polinomi sono uguali esattamente quando hanno gli stessi coefficienti. Il prodotto della definizione è la regola @eq:rng-poly-product. La @fig:pring-coefficients lo mostra come tabella.

::: figure fig:pring-coefficients {fig=a4-pring-coefficients width=0.85}
Il prodotto $(1 + 2x + 3x^2)(4 + 5x)$. A sinistra: i coefficienti del primo fattore lungo la riga in alto e del secondo fattore lungo la colonna a sinistra, e ogni casella contiene il prodotto del suo elemento di riga per quello di colonna. A destra: le somme lungo le bande diagonali tra le linee tratteggiate danno i coefficienti $4, 13, 22, 15$ del prodotto.
:::

::: example ex:pring-coefficients (Un prodotto con la tabella)
In $\mathbb{Z}[x]$, $(1 + 2x + 3x^2)(4 + 5x)$ ha coefficienti
$$ c_0 = 1 \cdot 4 = 4, \quad c_1 = 1 \cdot 5 + 2 \cdot 4 = 13, \quad c_2 = 2 \cdot 5 + 3 \cdot 4 = 22, \quad c_3 = 3 \cdot 5 = 15 . $$
In $(\mathbb{Z}/6)[x]$ lo stesso prodotto è $4 + x + 4x^2 + 3x^3$. In $(\mathbb{Z}/5)[x]$ è $4 + 3x + 2x^2$, e il grado si abbassa, poiché il coefficiente direttore $15$ è $0$ modulo $5$.
:::

Il pacchetto `zpoly` memorizza un polinomio su $\mathbb{Z}$ come il suo elenco di coefficienti, con il termine noto per primo. I coefficienti sono interi del pacchetto `math/big`, quindi nessun prodotto supera la capacità. Il prodotto è il doppio ciclo della definizione:

```go file=examples/A4/zpoly/zpoly.go region=mul
// Mul returns f g. The coefficient of x^k in f g is the sum of a_i b_j over
// i + j = k, the convolution of the two rows of coefficients.
func (f Poly) Mul(g Poly) Poly {
    if f.IsZero() || g.IsZero() {
        return Zero()
    }
    c := make([]*big.Int, len(f.c)+len(g.c)-1)
    for k := range c {
        c[k] = new(big.Int)
    }
    t := new(big.Int)
    for i, a := range f.c {
        for j, b := range g.c {
            c[i+j].Add(c[i+j], t.Mul(a, b))
        }
    }
    return Poly{trim(c)}
}
```

## Grado ed elementi invertibili

Il grado di un polinomio non nullo $f = a_0 + \dots + a_m x^m$ con $a_m \neq 0$ è $m$, e $a_m$ è il suo coefficiente direttore. Un polinomio è monico quando il suo coefficiente direttore è $1$. Al polinomio nullo non assegniamo un grado. Il pacchetto usa per esso il valore $-1$.

::: proposition prop:pring-degree (Il grado di una somma e di un prodotto)
Siano $f$ e $g$ polinomi non nulli in $R[x]$ con coefficienti direttori $a$ e $b$.

1. Se $f + g \neq 0$, allora $\deg(f + g) \leq \max(\deg f, \deg g)$.
2. Se $fg \neq 0$, allora $\deg(fg) \leq \deg f + \deg g$. Il coefficiente di $x^{\deg f + \deg g}$ in $fg$ è $ab$.
3. Se $ab \neq 0$, allora $\deg(fg) = \deg f + \deg g$. Ciò vale per tutti gli $f$ e $g$ non nulli quando $R$ è un dominio d'integrità, e allora $R[x]$ è un dominio d'integrità.
:::

::: proof
Sia $m = \deg f$ e $n = \deg g$. Ogni coefficiente di indice superiore a $\max(m, n)$ è nullo sia in $f$ sia in $g$, quindi è nullo in $f + g$. Nel prodotto, $c_k$ è una somma di termini $a_i b_j$ con $i + j = k$. Per $k > m + n$, ogni termine ha $i > m$ oppure $j > n$, quindi è nullo. Per $k = m + n$, l'unico termine che può essere non nullo è $a_m b_n = ab$. Questo dimostra i punti 1 e 2. Il punto 3 segue dal punto 2. In un dominio d'integrità, $ab \neq 0$ quando $a \neq 0$ e $b \neq 0$, quindi $fg \neq 0$.
:::

::: lean prop:pring-degree
:::

Su un anello con divisori dello zero il grado può abbassarsi: in $(\mathbb{Z}/6)[x]$, $(2x + 1)(3x + 1) = 6x^2 + 5x + 1 = 5x + 1$.

::: proposition prop:pring-units (Gli elementi invertibili di un anello di polinomi)
Sia $R$ un dominio d'integrità. Allora gli elementi invertibili di $R[x]$ sono i polinomi costanti $a$ con $a \in R^{\times}$. Quindi $R[x]^{\times} = R^{\times}$.
:::

::: proof
Un elemento invertibile $a$ di $R$ è un elemento invertibile di $R[x]$, con lo stesso inverso. Viceversa, sia $fg = 1$ in $R[x]$. Allora $f \neq 0$ e $g \neq 0$, e la @prop:pring-degree dà $\deg f + \deg g = \deg 1 = 0$. Quindi $f = a$ e $g = b$ sono costanti, e $ab = 1$ in $R$.
:::

::: lean prop:pring-units
:::

Quindi gli elementi invertibili di $\mathbb{Z}[x]$ sono $\pm 1$, e gli elementi invertibili di $F[x]$ sono le costanti non nulle, come in A2. Il dominio è necessario: il Capitolo 1 ha trovato $(2x + 1)^2 = 1$ in $(\mathbb{Z}/4)[x]$. L'@exr:pring-nilpotent-units trova tutti gli elementi invertibili di $R[x]$ per ogni anello commutativo $R$.

## Applicazioni da un anello di polinomi

Un omomorfismo da $R[x]$ è determinato da ciò che fa su $R$ e dall'immagine di $x$, e ogni scelta dell'immagine di $x$ è ammessa.

::: proposition prop:pring-universal (La proprietà universale di R[x])
Sia $\varphi : R \to S$ un omomorfismo di anelli commutativi, e sia $s \in S$. Esiste esattamente un omomorfismo di anelli $\Phi : R[x] \to S$ con $\Phi(a) = \varphi(a)$ per $a \in R$ e $\Phi(x) = s$. È
$$ \Phi(a_0 + a_1 x + \dots + a_m x^m) = \varphi(a_0) + \varphi(a_1) s + \dots + \varphi(a_m) s^m . $$
:::

::: proof
Un omomorfismo $\Phi$ con le due proprietà ha $\Phi(a_i x^i) = \Phi(a_i)\Phi(x)^i = \varphi(a_i) s^i$, e rispetta le somme. Quindi deve essere dato dalla formula, e ce n'è al più uno. Ora definiamo $\Phi$ con la formula. Rispetta le somme, e $\Phi(1) = \varphi(1) = 1$. Per il prodotto di $f = \sum a_i x^i$ e $g = \sum b_j x^j$,
$$ \Phi(f)\Phi(g) = \sum_{i, j} \varphi(a_i)\varphi(b_j) s^{i + j} = \sum_k \Big( \sum_{i + j = k} \varphi(a_i b_j) \Big) s^k = \Phi(fg) . $$
Il primo passo usa $s^i \varphi(b_j) = \varphi(b_j) s^i$, quindi richiede che $S$ sia commutativo.
:::

::: lean prop:pring-universal
:::

Scriviamo $f(s)$ per $\Phi(f)$ quando $\varphi$ è chiaro. La proposizione fornisce la maggior parte degli omomorfismi di questo volume.

::: example ex:pring-universal (Applicazioni definite dal valore di x)
1. Per $c \in R$, l'applicazione $R[x] \to R$, $f \mapsto f(c)$, è la valutazione in $c$ (Capitolo 1). Qui $S = R$, $\varphi$ è l'identità, e $s = c$.
2. La riduzione modulo un primo $p$ è l'applicazione $\mathbb{Z}[x] \to \mathbb{F}_p[x]$ che riduce ogni coefficiente. Qui $\varphi : \mathbb{Z} \to \mathbb{F}_p[x]$ è la riduzione, e $s = x$. Scriviamo $\bar f$ per l'immagine di $f$. La @sec:pring-gauss-lemma usa questa applicazione.
3. L'applicazione $f(x) \mapsto f(x + 1)$ da $R[x]$ a $R[x]$ deriva da $s = x + 1$. L'applicazione $f(x) \mapsto f(x - 1)$ la annulla, quindi è un automorfismo di $R[x]$. Il Capitolo 6 la usa per controllare l'irriducibilità dei polinomi.
4. L'applicazione $\mathbb{Z}[x] \to \mathbb{C}$ con $x \mapsto i$ ha immagine $\mathbb{Z}[i]$. Il suo nucleo è $(x^2 + 1)$, quindi $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ per il primo teorema di isomorfismo (@thm:rquo-first-isomorphism).
:::

::: check chk:pring-polynomials
1. Calcola $(2 + x + 3x^2)(1 + 4x)$ in $\mathbb{Z}[x]$, in $(\mathbb{Z}/6)[x]$ e in $(\mathbb{Z}/3)[x]$, e indica il grado di ogni prodotto.
2. Trova un polinomio di grado $1$ in $(\mathbb{Z}/9)[x]$ che sia un elemento invertibile.
3. Sia $\Phi : \mathbb{Q}[x] \to \mathbb{R}$ che manda $x$ in $\sqrt 2$. $x^2 - 2$ sta nel nucleo? E $x - 2$?
:::
