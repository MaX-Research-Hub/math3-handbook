---
title: Le famiglie piatte
source: content/A7-commutative-algebra/12-flatness/08-flt-families.md
source_hash: "22e81874"
translator: agent
reviewed_by: ""
---

Ritorniamo alle famiglie sulla retta, dove la piattezza è facile da verificare.

::: proposition prop:flt-pid (Piattezza su un dominio a ideali principali)
Sia $A$ un dominio a ideali principali e $M$ un $A$-modulo.

1. $M$ è piatto esattamente quando il suo unico elemento di torsione è $0$. Basta verificare che la moltiplicazione per $\pi$ sia iniettiva su $M$ per ogni $\pi \in A$ irriducibile.
2. Se $M$ è finitamente generato, allora $M$ è piatto esattamente quando è libero.
:::

::: proof
1. La prima affermazione è il @thm:injf-flat-torsion-free. Se $am = 0$ con $a \neq 0$, $m \ne 0$, scriviamo $a$ come prodotto di un elemento invertibile e di elementi irriducibili $\pi_1\pi_2 \cdots$. Sia $i$ il più piccolo indice tale che $\pi_i\pi_{i - 1} \cdots \pi_1 m = 0$. Allora $\pi_i$ annulla l'elemento non nullo $\pi_{i - 1} \cdots \pi_1 m$.
2. Un modulo finitamente generato senza torsione è libero (@cor:snf-torsion-free), e i moduli liberi sono piatti.
:::

::: lean prop:flt-pid
:::

Il modulo più semplice che non è piatto su $k[t]$ è $k[t]/(t)$. È un punto sopra $t = 0$, con niente sul resto della retta (@fig:flt-torsion). La torsione è una parte della famiglia che sta sopra punti isolati della base e non si estende agli altri.

::: figure fig:flt-torsion {fig=a7-flt-torsion width=0.85}
A sinistra: il modulo $k[t]/(t)$ come un solo punto sopra $t = 0$, con fibre vuote altrove. A destra: la famiglia $k[x, t]/(xt)$. La sua fibra è il punto $x = 0$ per $t \neq 0$ e la retta intera per $t = 0$, e la retta è torsione: $t \cdot x = 0$.
:::

Per un modulo finitamente generato su $\mathbb{Z}$ o $\mathbb{Q}[t]$ basta guardare la forma normale di Smith (@thm:snf-smith). Se $M$ ha una matrice di presentazione con $l$ righe e forma di Smith $\operatorname{diag}(d_1, \dots, d_r)$, con tutti $d_i \ne 0$, allora $M \cong A/(d_1) \oplus \dots \oplus A/(d_r) \oplus A^{l - r}$. È libero esattamente quando tutti i $d_i$ sono invertibili.

::: algorithm alg:flt-pid (Un modulo finitamente presentato su $\mathbb{Z}$ o $\mathbb{Q}[t]$ è piatto?)
Ingressi: una matrice $l \times m$ su $A = \mathbb{Z}$ o $A = \mathbb{Q}[t]$, le cui colonne sono le relazioni di $M$. Uscita: se $M$ è piatto, il suo rango libero, e un fattore invariante che non è né $0$ né un elemento invertibile, quando esiste.

```go file=examples/A7/flatness/flatness.go region=pid
// Flat decides whether the module with the presentation matrix a is flat.
// The rows of a are the generators and its columns the relations.
func Flat[T any](R smith.Domain[T], a [][]T) Verdict[T] {
    s := smith.Smith(R, a)
    v := Verdict[T]{Flat: true, Rank: len(a) - s.Rank}
    for _, d := range s.Diagonal() {
        if !R.IsZero(d) && !R.Equal(d, R.One()) {
            v.Flat, v.Torsion = false, d // A/(d) is a summand
            break
        }
    }
    return v
}
```
:::

I test in `examples/A7/flatness` includono tre piccoli moduli. La matrice con righe $(2, 0)$ e $(0, 0)$ presenta $\mathbb{Z}/2 \oplus \mathbb{Z}$, che non è piatto. La colonna $(1, 2)$ presenta un modulo libero di rango $1$. La matrice $(t)$, con una riga e una colonna, su $\mathbb{Q}[t]$ presenta $\mathbb{Q}[t]/(t)$, che non è piatto. Su matrici casuali su $\mathbb{Z}$ la risposta coincide con gli ideali di Fitting della @prop:flt-projective.

## Famiglie di curve

::: example ex:flt-families (Quattro famiglie su una retta)
1. Sia $f \in k[x, y]$ un polinomio non costante, e mandiamo $t$ in $f$. Allora $k[t] \to k[x, y]$ è piatto. Infatti $k[x, y]$ è un dominio e $k[t] \to k[x, y]$ è iniettiva, poiché $f$ è trascendente su $k$. Quindi non c'è torsione. Le fibre sono le curve $f = c$. Per $f = xy$ questa è la famiglia della @sec:flt-opening.
2. L'applicazione $k[x] \to k[x, y]/(xy)$ non è piatta, perché $x \cdot y = 0$ e $y \neq 0$. La fibra sopra $x = a$ è $k[y]/(ay)$, un punto per $a \neq 0$ e una retta per $a = 0$. I due assi sono un membro della famiglia piatta $xy = t$, ma sopra l'asse $x$ non formano una famiglia piatta.
3. Nella famiglia $k[t] \to k[x, t]/(x^2 - t)$ l'anello è libero con base $1, x$. La fibra sopra $t = c$ è $k[x]/(x^2 - c)$. In caratteristica diversa da $2$ e con $k$ algebricamente chiuso è formata da due punti per $c \ne 0$. Per $c = 0$ è un punto con anello della fibra $k[x]/(x^2)$, sempre di dimensione $2$ su $k$. In caratteristica $2$ ogni fibra è di questo tipo, poiché $x^2 - c = (x - \sqrt{c})^2$. In una famiglia piatta questo numero si conserva quando i punti si avvicinano.
4. La carta dello scoppiamento, l'@eq:flt-blow-up, ha una base di dimensione $2$. Qui la torsione non basta come criterio: $k[x, u]$ è un dominio che contiene $k[x, xu]$, quindi è privo di torsione su $k[x, y]$. Eppure non è piatto, per la formula della dimensione (@ex:flt-dimension).
:::

La dimensione di una fibra si può calcolare con il computer quando l'applicazione è data da monomi.

::: algorithm alg:flt-fibres (La fibra di un'applicazione monomiale sopra un punto razionale)
Ingressi: monomi $x^{e_1}, \dots, x^{e_l}$ in $x_1, \dots, x_m$, le immagini di $y_1, \dots, y_l$, e un punto $c \in \mathbb{Q}^l$. Uscita: le equazioni $x^{e_j} = c_j$ della fibra, e la sua dimensione su una chiusura algebrica di $\mathbb{Q}$, oppure $-1$ quando è vuota.

```go file=examples/A7/flatness/flatness.go region=fibres
// FibreOf returns the fibre over the point c of the map given by the monomials
// with the exponents e[j] in m variables. It panics when a relation between the
// monomials needs a power c[j]^n with c[j] not 1 and |n| > 1000.
func FibreOf(m int, e [][]int64, c []*big.Rat) Fibre {
    f := Fibre{Equations: equations(e, c), Dim: -1}
    for z := range 1 << m { // the variables in the set z are 0, the others not
        if !zerosFit(e, c, z) {
            continue // some monomial is 0 and c[j] is not, or the other way
        }
        if rank, ok := solvable(e, c); ok {
            f.Dim = max(f.Dim, m-bits.OnesCount(uint(z))-rank)
        }
    }
    return f
}

// solvable looks at the equations with c[j] not 0, in nonzero variables. It
// returns the rank of their exponents, and whether each relation between the
// monomials also holds between the numbers c[j].
func solvable(e [][]int64, c []*big.Rat) (int, bool) {
    var rows [][]int64
    var values []*big.Rat
    for j := range e {
        if c[j].Sign() != 0 {
            rows, values = append(rows, e[j]), append(values, c[j])
        }
    }
    s := smith.Smith(smith.Int{}, smith.Ints(rows))
    for _, relation := range s.P[s.Rank:] { // these rows of P kill the exponents
        product := big.NewRat(1, 1)
        for j, n := range relation {
            product.Mul(product, power(values[j], n)) // panics if n is too large
        }
        if product.Cmp(big.NewRat(1, 1)) != 0 {
            return s.Rank, false
        }
    }
    return s.Rank, true
}
```
:::

Per ogni insieme di variabili che si annullano, le equazioni rimanenti si risolvono con valori non nulli delle altre variabili. Hanno una soluzione esattamente quando ogni relazione moltiplicativa tra i monomi vale anche tra i $c_j$. La dimensione dell'insieme delle soluzioni è allora il numero delle variabili non nulle meno il rango degli esponenti.

Per vedere questo, sia $E$ la matrice degli esponenti, con una riga per ogni $c_j \neq 0$ e una colonna per ogni variabile non nulla. Sia $PEQ = D$ la sua forma di Smith, di rango $r$. Poiché $Q$ è invertibile su $\mathbb{Z}$, dà nuove coordinate non nulle $z_i$. Poiché $P$ è invertibile, le sue righe combinano le equazioni in un sistema equivalente: $z_i^{d_i} = c'_i$ per $i \le r$ e $1 = c'_i$ per $i > r$, con $c'_i = \prod_j c_j^{P_{ij}}$. Il programma verifica le equazioni $1 = c'_i$. Le prime $r$ equazioni hanno un numero finito di soluzioni e almeno una, e le altre $z_i$ possono essere numeri non nulli qualsiasi.

I $P_{ij}$ possono essere grandi anche quando gli esponenti non lo sono. Il programma si ferma con un messaggio quando ha bisogno di una potenza $c_j^{P_{ij}}$ con $c_j \neq 1$ e $\lvert P_{ij} \rvert > 1000$.

Per $y_1 = x$, $y_2 = xu$ il programma trova una retta sopra $(0, 0)$, un punto sopra $(1, 2)$ e una fibra vuota sopra $(0, 1)$. Lo spazio di partenza e la base hanno entrambi dimensione $2$, quindi per l'@eq:flt-height un'applicazione piatta non avrebbe fibre di dimensione $1$.

## I polinomi di Hilbert

Le famiglie proiettive hanno invarianti più fini della dimensione. Sia $A$ un dominio noetheriano e $S = A[x_0, \dots, x_m]/J$ con $J$ un ideale omogeneo, ogni $x_i$ di grado $1$. Per un primo $\mathfrak{p}$ di $A$ l'anello $S(\mathfrak{p}) = S \otimes_A k(\mathfrak{p})$ è un'algebra graduata sul campo $k(\mathfrak{p})$, che descrive la fibra sopra $\mathfrak{p}$. Per il @thm:hsam-hilbert quest'algebra ha un polinomio di Hilbert $P_{\mathfrak{p}}$.

::: proposition prop:flt-hilbert (Negli anelli graduati piatti la funzione di Hilbert è costante)
Siano $A$, $J$ e $S$ come sopra.

1. Se $S$ è piatto su $A$, allora per ogni $n$ il numero $\dim_{k(\mathfrak{p})} S(\mathfrak{p})_n$ è lo stesso per tutti i primi $\mathfrak{p}$ di $A$.
2. Se $A$ è un dominio a ideali principali e questi numeri sono gli stessi per tutti i $\mathfrak{p}$, per ogni $n$, allora $S$ è piatto su $A$.
:::

::: proof
La componente di grado $n$, $S_n$, è un $A$-modulo finitamente generato, generato dai monomi di grado $n$, e $S = \bigoplus_n S_n$.

1. $S_n$ è un addendo diretto di $S$, dunque è piatto. Per il @thm:flt-local-free, $(S_n)_{\mathfrak{p}}$ è libero di un certo rango $r_{\mathfrak{p}}$, e $S(\mathfrak{p})_n = S_n \otimes_A k(\mathfrak{p})$ ha dimensione $r_{\mathfrak{p}}$. Localizziamo ulteriormente nel primo $(0) \subseteq \mathfrak{p}$. Questo mostra che $r_{\mathfrak{p}} = r_{(0)}$.
2. $S_n$ è una somma diretta di un modulo libero $A^r$ e un numero finito di moduli $A/(d_i)$ con $d_i$ né $0$ né elemento invertibile. Se esiste un $d_1$, la fibra sopra un primo $\mathfrak{p}$ che contiene $d_1$ ha dimensione maggiore della fibra sopra $(0)$, che ha dimensione $r$. Quindi non ce ne sono, e $S_n$ è libero.
:::

::: lean prop:flt-hilbert
:::

Per l'enunciato geometrico serve meno. La famiglia proiettiva $X$ di $S$ è piatta su $A$ quando, per ogni $i$, gli elementi di grado $0$ nella localizzazione $S_{x_i}$ formano un $A$-modulo piatto. Il teorema seguente è [@hartshorne1977, Teorema III.9.9]. Lo enunciamo senza dimostrazione, perché servirà in G13.

::: theorem thm:flt-hilbert-polynomial (Polinomi di Hilbert nelle famiglie piatte)
Sia $A$ un dominio noetheriano e $S = A[x_0, \dots, x_m]/J$ con $J$ omogeneo. La famiglia proiettiva di $S$ è piatta su $A$ se e solo se i polinomi di Hilbert $P_{\mathfrak{p}}$ delle fibre sono gli stessi per tutti i primi $\mathfrak{p}$ di $A$.
:::

::: lean thm:flt-hilbert-polynomial
:::

Lo verifichiamo su due famiglie su $A = k[t]$. La prima è $S = k[t][x, y, z]/(xy - tz^2)$, la forma proiettiva di $xy = t$. Ogni anello della fibra è un anello di polinomi in tre variabili modulo una forma non nulla di grado $2$, qualunque sia il valore di $t$. Per l'@eq:hsam-hypersurface-series la sua serie di Hilbert è $(1 + T)/(1 - T)^2$, quindi $P_{\mathfrak{p}}(n) = 2n + 1$ per ogni $\mathfrak{p}$. Per la @prop:flt-hilbert, $S$ è piatto, quindi lo è anche la famiglia. Per $t \ne 0$ la fibra è una conica liscia, per $t = 0$ una coppia di rette, e il polinomio è lo stesso.

La seconda è $S = k[t][x, y]/(tx)$. La fibra sopra $(t)$ è la retta proiettiva, con $P(n) = n + 1$, e tutte le altre fibre sono $k(\mathfrak{p})[x, y]/(x)$, un punto con $P(n) = 1$. I polinomi sono diversi. La famiglia non è piatta: in grado $0$ di $S_y$ l'elemento $x/y$ non è $0$, e $t \cdot x/y = 0$.

::: check chk:flt-families
1. $k[t] \to k[x, y, t]/(x^2 - ty)$ è piatto? Quale fibra non è ridotta?
2. Per quali interi $n$ l'anello $\mathbb{Z}[x]/(nx - 1)$ è piatto su $\mathbb{Z}$? Per quali è fedelmente piatto?
3. Un $\mathbb{Z}$-modulo ha una matrice di presentazione con $3$ righe e forma di Smith $\operatorname{diag}(1, 1)$. È piatto? Qual è il suo rango?
:::
