---
title: Tensori alternati
source: content/G4-manifolds/08-forms-on-manifolds/01-dfm-alternating.md
source_hash: "80838d58"
translator: agent
reviewed_by: ""
---

Una forma differenziale prende vettori tangenti e restituisce un numero, come un campo di covettori. Una $2$-forma prende due vettori e cambia segno quando li si scambia. Il primo esempio è nel piano. Per due vettori $u = (u^1, u^2)$ e $v = (v^1, v^2)$ poni
$$ (dx \wedge dy)(u, v) = u^1 v^2 - u^2 v^1 = \det \begin{pmatrix} u^1 & v^1 \\ u^2 & v^2 \end{pmatrix} . $$
Questa è l'area del parallelogramma di $u$ e $v$, con segno $+$ quando la rotazione da $u$ a $v$ è antioraria. Per $u = (2, 0.5)$ e $v = (0.5, 1.5)$ il valore è $2 \cdot 1.5 - 0.5 \cdot 0.5 = 2.75$, e per la coppia scambiata è $-2.75$, come mostra la @fig:dfm-wedge.

::: figure fig:dfm-wedge {fig=g4-dfm-wedge width=1.0}
La $2$-forma $dx \wedge dy$ come area con segno. (a) I vettori $u = (2, 0.5)$ e $v = (0.5, 1.5)$ del piano e il loro parallelogramma. Il valore $(dx \wedge dy)(u, v) = 2.75$ è la sua area, con segno $+$ poiché la rotazione da $u$ a $v$ è antioraria. (b) I vettori $u = (1.6, 0.3, 0.8)$ e $v = (0.4, 1.2, 1.0)$ di $\mathbb{R}^3$, il loro parallelogramma e la sua ombra sul piano $(x, y)$. Il valore $(dx \wedge dy)(u, v) = 1.8$ è l'area con segno dell'ombra, non l'area $\lvert u \times v \rvert \approx 2.305$ del parallelogramma.
:::

## Tensori alternati su uno spazio vettoriale

Sia $V$ uno spazio vettoriale reale di dimensione $n$. Il Capitolo 7 ha scritto $T^k(V^*)$ per lo spazio dei $k$-tensori covarianti su $V$, le applicazioni $k$-lineari $V^k \to \mathbb{R}$ (@def:tlie-tensor-field). L'area di un parallelogramma è uno di questi, con una proprietà aggiuntiva.

::: definition def:dfm-alternating-tensor (Tensore alternato)
Un $k$-tensore covariante $\alpha$ su $V$ è un **tensore alternato** quando cambia segno ogni volta che si scambiano due dei suoi argomenti:
$$ \alpha(v_1, \dots, v_i, \dots, v_j, \dots, v_k) = -\alpha(v_1, \dots, v_j, \dots, v_i, \dots, v_k) . $$
I $k$-tensori alternati formano un sottospazio $\Lambda^k(V^*)$ di $T^k(V^*)$. Poni $\Lambda^0(V^*) = \mathbb{R}$, e $\Lambda^1(V^*) = V^*$, poiché la condizione è vuota per $k = 1$.
:::

::: lean def:dfm-alternating-tensor
:::

Un tensore alternato è un'applicazione alternata nel senso di A2 (@def:wedge-alternating): è $0$ quando due argomenti sono uguali. Infatti se $v_i = v_j$, lo scambio dà $\alpha = -\alpha$. Viceversa, sviluppando $\alpha(\dots, v + w, \dots, v + w, \dots) = 0$ si ottiene la regola del segno. Per una permutazione $\sigma$ di $\{1, \dots, k\}$, un prodotto di scambi dà
$$ \alpha(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = \operatorname{sgn}(\sigma) \, \alpha(v_1, \dots, v_k) . $$ {#eq:dfm-alt-permutation}
Un tensore alternato si annulla su vettori linearmente dipendenti. Dopo aver riordinato i vettori, $v_k = \sum_{i<k} c_i v_i$; allora la linearità nell'ultimo argomento dà una somma di termini con un argomento ripetuto. Quindi $\Lambda^k(V^*) = 0$ per $k > n$.

Il determinante è il primo esempio. Su $V = \mathbb{R}^n$, $\det(v_1, \dots, v_n)$ della matrice con colonne $v_j$ è un $n$-tensore alternato. Il prodotto scalare di $\mathbb{R}^n$ è una $2$-forma che non è alternata, poiché $u \cdot u > 0$ per $u \ne 0$.

## Il prodotto esterno di covettori

I covettori danno tensori alternati con determinanti. Per covettori $\omega^1, \dots, \omega^k$ in $V^*$ definisci
$$ (\omega^1 \wedge \dots \wedge \omega^k)(v_1, \dots, v_k) = \det \big( \omega^i(v_j) \big)_{i, j = 1}^{k} . $$ {#eq:dfm-wedge-det}
Il determinante è lineare in ogni colonna e cambia segno quando si scambiano due colonne, quindi questa è una $k$-forma alternata. È inoltre lineare in ogni $\omega^i$ e alternata nei covettori, poiché questi sono le righe. Per due covettori,
$$ (\omega \wedge \eta)(u, v) = \omega(u) \, \eta(v) - \omega(v) \, \eta(u) . $$

Il prodotto esterno si estende ai tensori alternati di qualsiasi grado. Per $\alpha \in \Lambda^k(V^*)$ e $\beta \in \Lambda^l(V^*)$, il tensore $\alpha \wedge \beta$ è il $(k + l)$-tensore
$$ (\alpha \wedge \beta)(v_1, \dots, v_{k+l}) = \frac{1}{k! \, l!} \sum_{\sigma} \operatorname{sgn}(\sigma) \, \alpha(v_{\sigma(1)}, \dots, v_{\sigma(k)}) \, \beta(v_{\sigma(k+1)}, \dots, v_{\sigma(k+l)}) , $$ {#eq:dfm-wedge}
dove $\sigma$ varia tra le permutazioni di $\{1, \dots, k + l\}$. Uno scambio di due argomenti permuta i termini e cambia il segno di ognuno, quindi $\alpha \wedge \beta$ è alternato. Il fattore $1/(k! \, l!)$ elimina le ripetizioni: le permutazioni che riordinano solo i primi $k$ o gli ultimi $l$ posti danno lo stesso termine. Per $\alpha \in \Lambda^0(V^*) = \mathbb{R}$ il prodotto esterno è il prodotto per un numero.

Il prodotto esterno dell'@eq:dfm-wedge coincide con l'@eq:dfm-wedge-det. Per due covettori, la somma ha due termini, $\sigma = \mathrm{id}$ e lo scambio, con il fattore $1$. Per $k$ covettori, un'induzione su $k$ con l'@eq:dfm-wedge mostra che il prodotto è la somma di $\operatorname{sgn}(\sigma) \, \omega^1(v_{\sigma(1)}) \cdots \omega^k(v_{\sigma(k)})$ su tutte le $\sigma$. Questa somma è il determinante. Il prodotto esterno soddisfa le regole di N2 (@prop:df-wedge-rules) e di A2 (@prop:wedge-product-rules).

Per $\alpha \in \Lambda^k(V^*)$, $\beta \in \Lambda^l(V^*)$ e $\gamma \in \Lambda^m(V^*)$:

1. $\alpha \wedge \beta$ è bilineare in $\alpha$ e $\beta$.
2. $(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$.
3. $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$. In particolare $\omega \wedge \omega = 0$ per un covettore $\omega$.

La regola 1 è chiara dall'@eq:dfm-wedge. Per la regola 2, i due membri sono $1/(k! \, l! \, m!)$ volte la somma sulle permutazioni di $k + l + m$ posti, come si vede raggruppando le somme. Per la regola 3, la permutazione che porta gli ultimi $l$ posti davanti ai primi $k$ è un prodotto di $kl$ scambi. La regola $\omega \wedge \omega = 0$ vale per ogni $\omega$ di grado dispari, ma può non valere in grado pari. Su $\mathbb{R}^4$,
$$ (dx^1 \wedge dx^2 + dx^3 \wedge dx^4) \wedge (dx^1 \wedge dx^2 + dx^3 \wedge dx^4) = 2 \, dx^1 \wedge dx^2 \wedge dx^3 \wedge dx^4 , $$ {#eq:dfm-square}
poiché i due termini misti sono uguali per la regola 3, e i quadrati $dx^1 \wedge dx^2 \wedge dx^1 \wedge dx^2$ hanno un fattore ripetuto.

## Una base di indici crescenti

Siano $e_1, \dots, e_n$ una base di $V$, con base duale $\varepsilon^1, \dots, \varepsilon^n$ di $V^*$. Per un insieme di indici crescenti $I = (i_1 < \dots < i_k)$ poni
$$ \varepsilon^I = \varepsilon^{i_1} \wedge \dots \wedge \varepsilon^{i_k} . $$
Per l'@eq:dfm-wedge-det, $\varepsilon^I(e_{j_1}, \dots, e_{j_k})$ vale $1$ per $(j_1, \dots, j_k) = I$, e $0$ per ogni altra tupla crescente $J$, poiché allora una riga della matrice $\big( \varepsilon^{i_a}(e_{j_b}) \big)$ è $0$.

::: proposition prop:dfm-wedge-basis (Una base dei tensori alternati) {lean="none: this library has not stated it yet"}
I tensori $\varepsilon^I$, per le $k$-uple crescenti $I$ di $\{1, \dots, n\}$, formano una base di $\Lambda^k(V^*)$. Ogni $\alpha \in \Lambda^k(V^*)$ è
$$ \alpha = \sum_{I} \alpha(e_{i_1}, \dots, e_{i_k}) \, \varepsilon^I , $$ {#eq:dfm-basis-expansion}
quindi $\dim \Lambda^k(V^*) = \binom{n}{k}$. Per $k = n$ c'è un solo elemento di base, e $\varepsilon^1 \wedge \dots \wedge \varepsilon^n (v_1, \dots, v_n)$ è il determinante della matrice delle coordinate di $v_1, \dots, v_n$.
:::

::: proof
Sia $\beta$ il secondo membro dell'@eq:dfm-basis-expansion. Allora $\beta$ e $\alpha$ coincidono su ogni tupla crescente di vettori di base, per i valori di $\varepsilon^I$ visti sopra. Per l'@eq:dfm-alt-permutation coincidono su ogni tupla di vettori di base distinti, e tutti e due valgono $0$ sulle tuple con ripetizione. Due applicazioni $k$-lineari che coincidono su tutte le tuple di vettori di base sono uguali, quindi $\alpha = \beta$, e i tensori $\varepsilon^I$ generano. Se $\sum_I c_I \varepsilon^I = 0$, calcoliamo la somma su $(e_{j_1}, \dots, e_{j_k})$ per una tupla $J$ crescente. Questo dà $c_J = 0$, quindi gli $\varepsilon^I$ sono indipendenti. Per $k = n$, l'@eq:dfm-wedge-det dà il determinante della matrice $\big( \varepsilon^i(v_j) \big)$ delle coordinate.
:::

Nelle coordinate $x^1, \dots, x^n$ di $\mathbb{R}^n$ scriviamo $dx^i$ per la base duale, come nel Capitolo 7, e $dx^I$ per $\varepsilon^I$. Allora $dx^I(v_1, \dots, v_k)$ è il minore della matrice $(v_1 \cdots v_k)$ sulle righe $I$. Un prodotto esterno di $dx^i$ in qualsiasi ordine è $0$ o $\pm dx^I$: ordina gli indici e conta gli scambi. Per esempio $dx^3 \wedge dx^1 \wedge dx^2 = dx^1 \wedge dx^2 \wedge dx^3$, uno scambio ciclico di tre fattori.

::: example ex:dfm-oriented-plane (Una $2$-forma su $\mathbb{R}^3$ come piano orientato)
Per la @prop:dfm-wedge-basis, una $2$-forma su $\mathbb{R}^3$ è $\alpha = a \, dy \wedge dz + b \, dz \wedge dx + c \, dx \wedge dy$, con tre numeri. Il suo valore su $u$ e $v$ è
$$ \alpha(u, v) = a (u^2 v^3 - u^3 v^2) + b (u^3 v^1 - u^1 v^3) + c (u^1 v^2 - u^2 v^1) = \mathbf{n} \cdot (u \times v) , \qquad \mathbf{n} = (a, b, c) . $$
Quindi $\alpha$ è il flusso del vettore $\mathbf{n}$ attraverso il parallelogramma di $u$ e $v$. Per $\mathbf{n} \ne 0$ è l'area con segno dell'ombra del parallelogramma sul piano $\mathbf{n}^\perp$, moltiplicata per $\lvert \mathbf{n} \rvert$. Possiamo rappresentare $\alpha$ come il piano $\mathbf{n}^\perp$ con un verso di rotazione, quello antiorario visto dalla punta di $\mathbf{n}$, e la scala $\lvert \mathbf{n} \rvert$. Per $\alpha = dx \wedge dy$, $\mathbf{n} = (0, 0, 1)$, e il riquadro (b) della @fig:dfm-wedge mostra l'ombra sul piano $(x, y)$. Per i vettori della figura, $u \times v = (-0.66, -1.28, 1.8)$. Quindi $(dy \wedge dz)(u, v) = -0.66$, $(dz \wedge dx)(u, v) = -1.28$ e $(dx \wedge dy)(u, v) = 1.8$. L'area del parallelogramma è $\sqrt{0.66^2 + 1.28^2 + 1.8^2} \approx 2.305$.
:::

In $\mathbb{R}^4$ questa immagine non funziona. La forma dell'@eq:dfm-square non è un prodotto esterno $\omega \wedge \eta$ di due covettori, poiché $(\omega \wedge \eta) \wedge (\omega \wedge \eta) = 0$ per la regola 3, mentre l'@eq:dfm-square non è $0$.

## Il prodotto interno

Un vettore $v$ trasforma un $k$-tensore in un $(k - 1)$-tensore: poni $v$ nel primo posto.

::: definition def:dfm-interior-product (Prodotto interno)
Per $v \in V$ e $\alpha \in \Lambda^k(V^*)$ con $k \ge 1$, il **prodotto interno** di $v$ e $\alpha$ è il $(k - 1)$-tensore alternato
$$ (i_v \alpha)(v_1, \dots, v_{k-1}) = \alpha(v, v_1, \dots, v_{k-1}) . $$
Per $k = 0$ poni $i_v \alpha = 0$.
:::

::: lean def:dfm-interior-product
:::

Per covettori, sviluppa il determinante dell'@eq:dfm-wedge-det lungo la sua prima colonna:
$$ i_v (\omega^1 \wedge \dots \wedge \omega^k) = \sum_{r=1}^k (-1)^{r-1} \, \omega^r(v) \, \omega^1 \wedge \dots \wedge \widehat{\omega^r} \wedge \dots \wedge \omega^k , $$ {#eq:dfm-interior-covectors}
dove il cappello indica un fattore che viene omesso. Su $\mathbb{R}^3$ con $v = e_1$ questo dà $i_{e_1}(dx \wedge dy \wedge dz) = dy \wedge dz$, e $i_{e_2}(dx \wedge dy \wedge dz) = -dx \wedge dz = dz \wedge dx$. Per un generico $v$, $i_v(dx \wedge dy \wedge dz) = v^1 \, dy \wedge dz + v^2 \, dz \wedge dx + v^3 \, dx \wedge dy$, la $2$-forma il cui vettore nell'@ex:dfm-oriented-plane è $v$.

Il prodotto interno ha due regole. Prima, $i_v i_v \alpha = 0$, poiché $\alpha(v, v, \dots) = 0$. Seconda, $i_v$ è un'antiderivazione: per $\alpha \in \Lambda^k(V^*)$ e $\beta \in \Lambda^l(V^*)$,
$$ i_v(\alpha \wedge \beta) = (i_v \alpha) \wedge \beta + (-1)^k \, \alpha \wedge (i_v \beta) . $$ {#eq:dfm-interior-antiderivation}
Tutti e due i membri sono bilineari in $\alpha$ e $\beta$, quindi basta prendere per $\alpha$ e $\beta$ prodotti esterni di covettori, per la @prop:dfm-wedge-basis. Allora l'@eq:dfm-interior-covectors suddivide la sua somma nei primi $k$ fattori e negli ultimi $l$. I termini degli ultimi $l$ ricevono il segno aggiuntivo $(-1)^k$, poiché la loro posizione nell'elenco è spostata di $k$.

## Tensori alternati al calcolatore

Una forma su $\mathbb{R}^n$ i cui coefficienti sono polinomi ha una rappresentazione esatta in un programma. Un insieme di indici crescenti $I \subseteq \{1, \dots, n\}$ è una maschera di bit, bit $i - 1$ per $dx^i$. Una forma è un'applicazione dalle maschere ai polinomi. Solo il segno di un prodotto esterno $dx^I \wedge dx^J$ richiede lavoro.

::: algorithm alg:dfm-exterior-algebra (L'algebra esterna delle forme polinomiali)
In ingresso: forme $\alpha = \sum_I a_I \, dx^I$ e $\beta = \sum_J b_J \, dx^J$ su $\mathbb{R}^n$ con coefficienti polinomiali, memorizzate come applicazioni dalle maschere di bit ai polinomi; un'applicazione polinomiale $F \colon \mathbb{R}^m \to \mathbb{R}^n$; un punto e vettori.

1. Per ogni coppia $(I, J)$ con $I \cap J = \emptyset$, il segno di $dx^I \wedge dx^J = \pm dx^{I \cup J}$ è $(-1)^N$, dove $N$ conta le coppie $i \in I$, $j \in J$ con $i > j$. Per ogni $j \in J$, conta i bit di $I$ sopra $j$.
2. Il prodotto esterno $\alpha \wedge \beta$ aggiunge $\pm a_I b_J$ al coefficiente di $I \cup J$, per ogni coppia di questo tipo.
3. Il pullback $F^* \alpha$ sostituisce ogni termine $a_I \, dx^{i_1} \wedge \dots \wedge dx^{i_k}$ con $(a_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k}$, con $dF^i = \sum_j (\partial F^i / \partial y^j) \, dy^j$, per il passo 2.
4. Il valore di $\alpha$ in un punto $x$ sui vettori $v_1, \dots, v_k$ è $\sum_I a_I(x) \det(v_j^{i})_{i \in I}$, una somma di minori, ognuno calcolato con la somma sulle permutazioni con i loro segni.

In uscita: $\alpha \wedge \beta$, $F^* \alpha$, e il valore $\alpha_x(v_1, \dots, v_k)$.
:::

```go file=examples/G4/forms/forms.go region=algebra
// Form is a k-form on R^n with polynomial coefficients. The key of a term is the increasing index set I as a bit
// mask, bit i for dx_{i+1}, and its value is the coefficient of dx^I.
type Form struct {
    N, K int
    C    map[uint32]Poly
}

// NewForm returns the zero k-form on R^n.
func NewForm(n, k int) Form { return Form{N: n, K: k, C: map[uint32]Poly{}} }

// Fn returns the 0-form f.
func Fn(n int, f Poly) Form { return NewForm(n, 0).Plus(0, f) }

// Plus adds the term f dx^I, with I given as a bit mask, and returns the form.
func (w Form) Plus(I uint32, f Poly) Form {
    g := w.C[I].Add(f)
    if len(g) == 0 {
        delete(w.C, I)
    } else {
        w.C[I] = g
    }
    return w
}

// Sign returns the sign of the permutation p of 0, ..., len(p)-1: +1 for an even and -1 for an odd count of
// inversions.
func Sign(p []int) int {
    s := 1
    for i := range p {
        for j := i + 1; j < len(p); j++ {
            if p[i] > p[j] {
                s = -s
            }
        }
    }
    return s
}

// wedgeSign returns the sign of dx^I ∧ dx^J = sign dx^{I∪J}, which is 0 when I and J meet. It is the sign of the
// shuffle that sorts the indices of I followed by those of J, (-1) to the count of pairs i in I, j in J with i > j.
func wedgeSign(I, J uint32) int {
    if I&J != 0 {
        return 0
    }
    s := 1
    for j := J; j != 0; j &= j - 1 {
        low := uint32(1)<<bits.TrailingZeros32(j) - 1
        if bits.OnesCount32(I&^low&^(low+1))%2 == 1 {
            s = -s
        }
    }
    return s
}

// Add returns w + v, two forms of one degree.
func (w Form) Add(v Form) Form {
    out := NewForm(w.N, w.K)
    for I, f := range w.C {
        out.Plus(I, f)
    }
    for I, f := range v.C {
        out.Plus(I, f)
    }
    return out
}

// Wedge returns w ∧ v: the products of the coefficients times dx^I ∧ dx^J = ± dx^{I∪J}.
func (w Form) Wedge(v Form) Form {
    out := NewForm(w.N, w.K+v.K)
    for I, f := range w.C {
        for J, g := range v.C {
            if s := wedgeSign(I, J); s != 0 {
                out.Plus(I|J, f.Mul(g).Scale(int64(s)))
            }
        }
    }
    return out
}

// Pullback returns F^*w for the polynomial map F: R^m -> R^n with the components F[0], ..., F[n-1]: each term
// f dx^I becomes (f∘F) dF^{i_1} ∧ ... ∧ dF^{i_k}, with dF^i = sum_j (∂F^i/∂y^j) dy^j.
func (w Form) Pullback(F []Poly, m int) Form {
    out := NewForm(m, w.K)
    for I, f := range w.C {
        term := Fn(m, f.Compose(F))
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                term = term.Wedge(Diff(m, F[i]))
            }
        }
        out = out.Add(term)
    }
    return out
}

// Value returns w_x(v_1, ..., v_k) = sum_I f_I(x) det(v_j^{i}) with i in I, the rows of I of the vectors v_j.
func (w Form) Value(x []float64, v [][]float64) float64 {
    s := 0.0
    for I, f := range w.C {
        var rows []int
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                rows = append(rows, i)
            }
        }
        s += f.Eval(x) * minor(rows, v)
    }
    return s
}

// minor returns the determinant of the k x k matrix (v_j^{rows[a]}), by the sum over permutations.
func minor(rows []int, v [][]float64) float64 {
    k := len(rows)
    perm := make([]int, k)
    for i := range perm {
        perm[i] = i
    }
    s := 0.0
    var walk func(a int)
    walk = func(a int) {
        if a == k {
            t := float64(Sign(perm))
            for j := 0; j < k; j++ {
                t *= v[j][rows[perm[j]]]
            }
            s += t
            return
        }
        for b := a; b < k; b++ {
            perm[a], perm[b] = perm[b], perm[a]
            walk(a + 1)
            perm[a], perm[b] = perm[b], perm[a]
        }
    }
    walk(0)
    return s
}
```

I test del pacchetto verificano esattamente le regole di questa sezione, su polinomi a coefficienti interi. Verificano i valori $\pm 2.75$ della @fig:dfm-wedge, l'associatività del prodotto esterno e la regola 3 su $30$ terne casuali di forme su $\mathbb{R}^4$, il quadrato @eq:dfm-square, e l'@eq:dfm-interior-antiderivation con $i_v i_v = 0$ su $20$ coppie casuali.

## La potenza esterna di A2 {#sec:dfm-alternating-link-a2 link=A2}

A2 ha costruito la [[exterior-power|potenza esterna]] $\Lambda^k V$ di uno spazio vettoriale con una proprietà universale (@def:wedge-exterior-power): ogni [[alternating-map|applicazione alternata]] $f \colon V^k \to W$ si fattorizza attraverso un'unica applicazione lineare $\Lambda^k V \to W$. Con $W = \mathbb{R}$, questo dice che i $k$-tensori alternati su $V$ sono le forme lineari su $\Lambda^k V$, quindi $\Lambda^k(V^*) \cong (\Lambda^k V)^*$. A2 ha inoltre mostrato che gli elementi $e_S$ formano una base di $\Lambda^k V$ (@thm:wedge-basis). La base $\varepsilon^I$ della @prop:dfm-wedge-basis è la sua base duale.

C'è un secondo punto di vista. L'accoppiamento $\langle \omega^1 \wedge \dots \wedge \omega^k , v_1 \wedge \dots \wedge v_k \rangle = \det(\omega^i(v_j))$ identifica $\Lambda^k(V^*)$ con $\Lambda^k$ dello spazio $V^*$, e quindi il [[exterior-product|prodotto esterno]] di A2 (@def:wedge-exterior-product) su $\Lambda(V^*)$ è il prodotto esterno dell'@eq:dfm-wedge-det. A2 ha trovato il determinante come azione di un operatore sulla potenza massima $\Lambda^n V$ (@thm:wedge-det-top). Sul lato duale, un'applicazione lineare $T \colon V \to V$ agisce su $\Lambda^n(V^*)$ con $\alpha \mapsto \alpha(T \cdot, \dots, T \cdot)$, e questo è la moltiplicazione per $\det T$. La @sec:dfm-pullback usa questa regola per applicazioni tra varietà.

::: check chk:dfm-alternating
1. Calcola $(dx \wedge dy)(u, v)$ e $(dy \wedge dx)(u, v)$ per $u = (1, 2)$ e $v = (3, 1)$. La rotazione da $u$ a $v$ è antioraria?
2. Scrivi $\alpha = dx \wedge dy + 2 \, dy \wedge dz$ su $\mathbb{R}^3$ come $\mathbf{n} \cdot (u \times v)$. Per quali vettori $u$ si ha $i_u \alpha = 0$?
3. Qual è la dimensione di $\Lambda^2(V^*)$ per $\dim V = 4$, e di $\Lambda^5(V^*)$?
:::
