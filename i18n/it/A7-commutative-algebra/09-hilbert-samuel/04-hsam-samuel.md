---
title: La funzione di Hilbert-Samuel
source: content/A7-commutative-algebra/09-hilbert-samuel/04-hsam-samuel.md
source_hash: "f16046c2"
translator: agent
reviewed_by: ""
---

Da qui fino alla fine del capitolo, $(A, \mathfrak{m}, k)$ è un anello locale noetheriano. Non ha graduazione, ma le lunghezze dei quozienti $A/\mathfrak{m}^n$ la contano strato per strato. Conviene ammettere ideali diversi da $\mathfrak{m}$.

::: definition def:hsam-ideal-of-definition (Ideale di definizione)
Un **ideale di definizione** di $(A, \mathfrak{m}, k)$ è un ideale $\mathfrak{q}$ con $\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$ per un certo $N \ge 1$.
:::

::: lean def:hsam-ideal-of-definition
:::

Per un ideale $\mathfrak{q} \subseteq \mathfrak{m}$ le condizioni seguenti sono equivalenti.

1. $\mathfrak{q}$ è un ideale di definizione.
2. $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$, oppure equivalentemente $\mathfrak{m}$ è il solo primo che contiene $\mathfrak{q}$.
3. L'anello $A/\mathfrak{q}$ è artiniano, oppure equivalentemente $\ell(A/\mathfrak{q})$ è finito.

Se $\mathfrak{m}^N \subseteq \mathfrak{q}$, un primo sopra $\mathfrak{q}$ contiene $\mathfrak{m}^N$, quindi contiene $\mathfrak{m}$. Il radicale è l'intersezione dei primi sopra $\mathfrak{q}$ (@cor:prsp-radical-primes), quindi 1 dà 2. In 2 una potenza di $\mathfrak{m}$ sta in $\mathfrak{q}$ per la @prop:nart-radical-power. Inoltre 2 dice che l'anello noetheriano $A/\mathfrak{q} \ne 0$ ha dimensione $0$, cioè 3, per il @thm:nart-akizuki.

Per esempio, $\mathfrak{q} = (x^2, y^2)$ è un ideale di definizione di $A = k[x, y]_{(x, y)}$, poiché $\mathfrak{m}^3 \subseteq \mathfrak{q}$. Le sue lunghezze sono $\ell(A/\mathfrak{q}^n) = 2n(n + 1)$ (@exr:hsam-independent).

## Le lunghezze sono polinomi

::: theorem thm:hsam-samuel (Teorema di Samuel)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano, $\mathfrak{q}$ un ideale di definizione generato da $r$ elementi e $M$ un $A$-modulo finitamente generato. Allora $\ell(M/\mathfrak{q}^nM)$ è finito per ogni $n \ge 0$. Esiste un unico polinomio $\chi_{\mathfrak{q}, M} \in \mathbb{Q}[n]$ tale che
$$ \chi_{\mathfrak{q}, M}(n) = \ell(M/\mathfrak{q}^nM) \qquad \text{per ogni valore abbastanza grande di } n , $$
e il suo grado è al più $r$.
:::

::: proof
Per il @lem:hsam-associated-graded l'anello $\operatorname{gr}_{\mathfrak{q}}(A)$ è generato da $r$ elementi di grado $1$ su $A/\mathfrak{q}$, che è artiniano, e $\operatorname{gr}_{\mathfrak{q}}(M)$ è finitamente generato su di esso. Quindi si applica il @thm:hsam-hilbert. La funzione $H(n) = \ell(\mathfrak{q}^nM/\mathfrak{q}^{n + 1}M)$ ha valori finiti ed è un polinomio per $n$ sufficientemente grande, di grado al più $r - 1$. Qui le lunghezze su $A/\mathfrak{q}$ e su $A$ coincidono, poiché i sottomoduli sono gli stessi. La catena $M \supseteq \mathfrak{q}M \supseteq \dots \supseteq \mathfrak{q}^nM$ e l'additività danno
$$ \ell(M/\mathfrak{q}^nM) = \sum_{i = 0}^{n - 1} \ell(\mathfrak{q}^iM/\mathfrak{q}^{i + 1}M) = \sum_{i = 0}^{n - 1} H(i) . $$ {#eq:hsam-sum}
Quindi questa lunghezza è finita, e la sua differenza da $n$ a $n + 1$ è $H(n)$. Per il @lem:hsam-difference è un polinomio per $n$ sufficientemente grande, di grado al più $r$.
:::

::: lean thm:hsam-samuel
:::

::: definition def:hsam-samuel-function (Funzione di Hilbert-Samuel)
Nelle ipotesi del @thm:hsam-samuel, la funzione $n \mapsto \ell(M/\mathfrak{q}^nM)$ è la **funzione di Hilbert-Samuel** di $M$ rispetto a $\mathfrak{q}$, e $\chi_{\mathfrak{q}, M}$ è il **polinomio di Hilbert-Samuel**. Per $M = A$ e $\mathfrak{q} = \mathfrak{m}$ si parla della funzione e del polinomio di $A$.
:::

::: lean def:hsam-samuel-function
:::

Ora sono in gioco due funzioni. La funzione di Hilbert di $\operatorname{gr}_{\mathfrak{m}}(A)$ dà la dimensione di ogni strato. La funzione di Hilbert-Samuel somma gli strati, quindi il suo grado è superiore di uno quando gli strati non si annullano per $n$ sufficientemente grande. Un'identità polinomiale per $n$ sufficientemente grande può non valere per $n = 0$, dove la lunghezza è sempre $0$.

::: proposition prop:hsam-independent (Il grado non dipende dall'ideale)
Sia $M$ un $A$-modulo finitamente generato. Il grado di $\chi_{\mathfrak{q}, M}$ è lo stesso per tutti gli ideali di definizione $\mathfrak{q}$ di $A$. Se $M \ne 0$, è almeno $0$.
:::

::: proof
Sia $\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$. Allora $\mathfrak{m}^{Nn}M \subseteq \mathfrak{q}^nM \subseteq \mathfrak{m}^nM$ per ogni $n$, quindi per $n$ sufficientemente grande
$$ \chi_{\mathfrak{m}, M}(n) \le \chi_{\mathfrak{q}, M}(n) \le \chi_{\mathfrak{m}, M}(Nn) . $$
Il primo e l'ultimo polinomio hanno lo stesso grado, e nessuno dei tre assume valori negativi per $n$ sufficientemente grande. Quindi anche quello centrale ha quel grado. Se $M \ne 0$, allora $M \ne \mathfrak{q}M$ per il lemma di Nakayama (@thm:jrad-nakayama). Quindi le lunghezze sono almeno $1$ per $n \ge 1$, e il polinomio non è nullo.
:::

::: lean prop:hsam-independent
:::

Scriviamo $d(M)$ per questo grado. Dunque $d(M) \ge 0$ per $M \ne 0$, e $d(0) = -\infty$.

## Ipersuperfici in un punto

::: proposition prop:hsam-hypersurface-lengths (Le lunghezze per un'ipersuperficie)
Sia $k$ un campo e $r \ge 1$.

1. Per $R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ la lunghezza di $R/\mathfrak{M}^n$ è $\binom{n + r - 1}{r}$ per ogni $n \ge 0$.
2. Sia $A = R/(f)$, dove $f$ è un polinomio non nullo di ordine $s \ge 1$. Allora $\ell(A/\mathfrak{m}^n) = \binom{n + r - 1}{r} - \binom{n - s + r - 1}{r}$ per $n \ge s$, e $\ell(A/\mathfrak{m}^n) = \binom{n + r - 1}{r}$ per $n \le s$.
:::

::: proof
1. Per l'@eq:hsam-gr-regular lo strato $\mathfrak{M}^i/\mathfrak{M}^{i + 1}$ ha dimensione $\binom{i + r - 1}{r - 1}$. La somma su $i < n$ è $\binom{n + r - 1}{r}$, per la regola di Pascal e per induzione.
2. Per il @lem:hsam-lowest-form lo strato $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ è la componente di grado $i$ di $k[x_1, \dots, x_r]/(f_s)$. La sua dimensione è il numero delle forme di grado $i$ meno il numero delle forme di grado $i - s$. Sommiamo su $i < n$ come nel punto 1.
:::

::: lean prop:hsam-hypersurface-lengths
:::

Per una curva piana, $r = 2$ e $\binom{n + 1}{2} - \binom{n - s + 1}{2} = sn - \binom{s}{2}$. Quindi
$$ \ell(A/\mathfrak{m}^n) = sn - \binom{s}{2} \qquad \text{per } n \ge s . $$ {#eq:hsam-curve-length}
Il nodo e la cuspide hanno $s = 2$. I loro strati sono $1, 2, 2, 2, \dots$, e la lunghezza è $2n - 1$ per ogni $n \ge 1$ (@fig:hsam-samuel). Per $n = 0$ la lunghezza è $0$ e non $-1$. Per il cono $r = 3$ e $s = 2$, e gli strati $1, 3, 5, \dots$ hanno somma $\ell(A/\mathfrak{m}^n) = n^2$. I gradi $1$ e $2$ sono le dimensioni delle curve e della superficie.

::: figure fig:hsam-samuel {fig=a7-hsam-samuel width=0.65}
Le lunghezze di $A/\mathfrak{m}^n$ per il nodo. Il primo gradino ha altezza $1$, e ogni gradino successivo ha altezza $2$, quindi i valori sono $2n - 1$ da $n = 1$ in poi.
:::

::: algorithm alg:hsam-samuel (La funzione di Hilbert-Samuel di una curva piana)
Ingressi: un polinomio non nullo $f \in k[x, y]$ con $f(0, 0) = 0$, come tabella di coefficienti, e un intero $n \ge 0$. Uscita: la lunghezza di $A/\mathfrak{m}^n$ per l'anello locale $A$ della curva $f = 0$ nell'origine. Lo strato $i$-esimo ha lunghezza $\min(i + 1, s)$, dove $s$ è l'ordine di $f$.

```go file=examples/A7/hilbert/hilbert.go region=samuel
// Curve holds the nonzero coefficients of f, with the key {i, j} for x^i y^j.
type Curve map[[2]int]int

// Order returns the least degree of a term of f, for f not zero.
func Order(f Curve) int {
    s := -1
    for m, c := range f {
        if d := m[0] + m[1]; c != 0 && (s < 0 || d < s) {
            s = d
        }
    }
    return s
}

// Samuel returns the length of A/m^n for the local ring A of the curve
// f = 0 at the origin, for f not zero with f(0, 0) = 0.
func Samuel(f Curve, n int) int {
    s, total := Order(f), 0
    for i := 0; i < n; i++ {
        total += min(i+1, s)
    }
    return total
}
```
:::

::: check chk:hsam-samuel
1. Per la cuspide trova $\ell(A/\mathfrak{q}^n)$ con $\mathfrak{q} = (x)$, e verifica la @prop:hsam-independent.
2. Calcola la funzione di Hilbert-Samuel di $\mathbb{Z}_{(p)}$ e di $k[x]/(x^3)$.
3. Quanto vale $\ell(A/\mathfrak{m}^n)$ per la curva $x^3 + y^3 = x^5$ nell'origine?
:::
