---
title: Basi di trascendenza e grado di trascendenza
source: content/A5-galois-theory/11-algebraic-closure/05-aclo-bases.md
source_hash: "2a9003d0"
translator: agent
reviewed_by: ""
---

Una base di trascendenza è l'analogo di una base di uno spazio vettoriale. Questa sezione dimostra che ne esiste sempre una e che tutte hanno la stessa cardinalità, e la calcola in alcuni esempi.

## Basi di trascendenza

::: definition def:aclo-basis (Base di trascendenza e grado di trascendenza)
Sia $L/K$ un'estensione. Una **base di trascendenza** di $L/K$ è un sottoinsieme $B \subseteq L$ algebricamente indipendente su $K$ tale che $L$ sia algebrico su $K(B)$. Il **grado di trascendenza** di $L/K$, scritto $\operatorname{trdeg}_K L$, è la cardinalità di una base di trascendenza.
:::

::: lean def:aclo-basis
:::

La definizione di grado di trascendenza ha senso solo dopo il @thm:aclo-degree-invariant, che mostra che tutte le basi di trascendenza hanno la stessa cardinalità. Una base di trascendenza suddivide l'estensione in due parti (@fig:aclo-tower): una parte puramente trascendente $K(B)/K$ (@def:aclo-pure), isomorfa a un campo di funzioni razionali, e una parte algebrica $L/K(B)$.

::: figure fig:aclo-tower {fig=a5-aclo-tower width=0.8}
La torre $K \subseteq K(B) \subseteq L$ per una base di trascendenza $B$. A sinistra: il caso generale. A destra: $L = \mathbb{Q}(x, y, \sqrt{x^2 + y^2})$ con $B = \{x, y\}$, dove $L$ ha grado 2 su $\mathbb{Q}(x, y)$.
:::

Per il @lem:aclo-adjoin, un insieme algebricamente indipendente $B$ è una base di trascendenza esattamente quando non si può aggiungere alcun elemento: ogni $t \in L$ è algebrico su $K(B)$. Quindi una base di trascendenza è un insieme algebricamente indipendente massimale.

::: theorem thm:aclo-degree-invariant (Le basi di trascendenza esistono e hanno tutte la stessa cardinalità)
Sia $L/K$ un'estensione.

1. Sia $S \subseteq T \subseteq L$, con $S$ algebricamente indipendente su $K$ e $L$ algebrico su $K(T)$. Allora esiste una base di trascendenza $B$ con $S \subseteq B \subseteq T$. In particolare $L/K$ ammette una base di trascendenza.
2. Due basi di trascendenza qualsiasi di $L/K$ hanno la stessa cardinalità.
:::

::: proof
1. Sia $P$ l'insieme dei sottoinsiemi algebricamente indipendenti $A$ con $S \subseteq A \subseteq T$, ordinato per inclusione. $P$ contiene $S$. L'unione di una catena in $P$ è indipendente, poiché un elenco finito di suoi elementi appartiene a un membro della catena. Per il lemma di Zorn (@thm:fld-zorn), $P$ ha un elemento massimale $B$. Ogni $t \in T \setminus B$ è algebrico su $K(B)$, per il @lem:aclo-adjoin e per la massimalità di $B$. Gli elementi di $L$ algebrici su $K(B)$ formano un campo per il @thm:fext-algebraic-subfield. Il campo contiene $T$, quindi contiene $K(T)$, e $K(T)$ è algebrico su $K(B)$. Poiché $L$ è algebrico su $K(T)$, il @thm:fext-algebraic-tower mostra che $L$ è algebrico su $K(B)$. Per l'ultima affermazione prendiamo $S = \emptyset$ e $T = L$.

2. Supponiamo dapprima che $B = \{b_1, \dots, b_n\}$ sia una base di trascendenza finita, e siano $c_1, \dots, c_m$ elementi distinti di un insieme algebricamente indipendente $C$. Mostriamo che $m \leq n$.

Procediamo per induzione su $k \leq \min(m, n)$: dopo aver rinumerato i $b_i$, l'insieme $B_k = \{c_1, \dots, c_k, b_{k+1}, \dots, b_n\}$ è una base di trascendenza. Per $k = 0$ è $B$. Supponiamo che valga per $k < \min(m, n)$. L'elemento $c_{k+1}$ è algebrico su $K(B_k)$ e trascendente su $K(c_1, \dots, c_k)$, per il @lem:aclo-adjoin. Sia $D \subseteq \{b_{k+1}, \dots, b_n\}$ un insieme minimale tale che $c_{k+1}$ sia algebrico su $K(c_1, \dots, c_k, D)$. $D$ non è vuoto. Rinumeriamo in modo che $b_{k+1} \in D$. Per la scelta di $D$, $c_{k+1}$ è trascendente su $K(c_1, \dots, c_k, D \setminus \{b_{k+1}\})$. Per la @prop:aclo-exchange, $b_{k+1}$ è algebrico su $K(B_{k+1})$.

Quindi ogni elemento di $B_k$ è algebrico su $K(B_{k+1})$, e $L$ è algebrico su $K(B_{k+1})$ con lo stesso ragionamento del punto 1. Resta da mostrare che $B_{k+1}$ è indipendente. Sia $R = B_{k+1} \setminus \{c_{k+1}\} = B_k \setminus \{b_{k+1}\}$. L'insieme $R$ è indipendente, essendo un sottoinsieme di $B_k$. Se $c_{k+1}$ fosse algebrico su $K(R)$, allora $b_{k+1}$, che è algebrico su $K(R \cup \{c_{k+1}\})$, sarebbe algebrico su $K(R)$, contro l'indipendenza di $B_k$. Quindi $c_{k+1}$ è trascendente su $K(R)$, e $B_{k+1} = R \cup \{c_{k+1}\}$ è indipendente per il @lem:aclo-adjoin.

Se $m > n$, l'induzione arriva a $k = n$, e $B_n = \{c_1, \dots, c_n\}$ è una base di trascendenza. Allora $c_{n+1}$ è algebrico su $K(c_1, \dots, c_n)$, contro l'indipendenza di $C$. Quindi $m \leq n$. Dunque ogni insieme indipendente ha al più $n$ elementi. Ogni altra base di trascendenza $C$ è allora finita con $|C| \leq n$, e per simmetria $n \leq |C|$.

Siano ora $B$ e $C$ basi di trascendenza infinite. Ogni $b \in B$ è algebrico su $K(C)$, quindi è algebrico su $K(C_b)$ per un insieme finito $C_b \subseteq C$. Sia $C' = \bigcup_{b \in B} C_b$. Allora $B \subseteq \operatorname{cl}(C')$, quindi $L$ è algebrico su $K(C')$. Se qualche $c \in C$ non fosse in $C'$, allora $c$ sarebbe algebrico su $K(C')$, contro l'indipendenza di $C$. Quindi $C = C'$ è unione di $|B|$ insiemi finiti, e $|C| \leq |B| \cdot \aleph_0$ per il @thm:crd-union-bound. Poiché $B$ è infinito, $|B| \cdot \aleph_0 = |B|$ (@prop:crd-max), quindi $|C| \leq |B|$. Per simmetria $|B| \leq |C|$, e $|B| = |C|$ per il teorema di Schröder-Bernstein (@thm:schroeder-bernstein).
:::

::: lean thm:aclo-degree-invariant
:::

Il punto 1 è l'analogo del @thm:fld-basis-exists per gli spazi vettoriali.

## Calcolo del grado

::: example ex:aclo-trdeg (Gradi di trascendenza)
1. $\operatorname{trdeg}_K K(x_1, \dots, x_n) = n$, con base $\{x_1, \dots, x_n\}$.
2. $L/K$ è algebrica esattamente quando $\operatorname{trdeg}_K L = 0$, con la base vuota. Quindi $\operatorname{trdeg}_{\mathbb{Q}} \overline{\mathbb{Q}} = 0$ e $\operatorname{trdeg}_{\mathbb{F}_p} \overline{\mathbb{F}}_p = 0$.
3. Sia $L = \mathbb{Q}(x, y, z)$ con $z = \sqrt{x^2 + y^2}$. Allora $\{x, y\}$ è una base di trascendenza, poiché $z$ è radice di $Z^2 - x^2 - y^2$ su $\mathbb{Q}(x, y)$. Quindi $\operatorname{trdeg}_{\mathbb{Q}} L = 2$. L'insieme $\{x, z\}$ è un'altra base, poiché $y$ è radice di $Y^2 - (z^2 - x^2)$, e lo è anche $\{y, z\}$.
4. $\mathbb{Q}(e, e^2) = \mathbb{Q}(e)$ ha grado di trascendenza 1, poiché $e$ è trascendente per la @prop:aclo-hermite-lindemann.
5. $\mathbb{Q}(e, \pi)$ ha grado di trascendenza 1 oppure 2. Si congettura che il grado sia 2 (si vedano le note).
6. Il campo delle funzioni della circonferenza (@prop:aclo-circle) è $\mathbb{Q}(x, y)$ con $x$ trascendente e $y^2 = 1 - x^2$. Il suo grado di trascendenza è 1, con base $\{x\}$.
:::

Per il punto 1 del teorema, se $L$ è generato da $n$ elementi, il suo grado di trascendenza è al più $n$, e se vale $n$ quegli $n$ elementi formano una base.

In caratteristica 0 esiste un criterio pratico, con la matrice jacobiana $J = (\partial f_i/\partial x_j)$.

::: remark rem:aclo-jacobian (Il criterio jacobiano)
Sia $K$ di caratteristica 0 e siano $f_1, \dots, f_m \in K[x_1, \dots, x_n]$. Allora $\operatorname{trdeg}_K K(f_1, \dots, f_m)$ è uguale al rango della matrice jacobiana $J$ su $K(x_1, \dots, x_n)$. Non ne diamo qui la dimostrazione. Un verso usa la regola di derivazione delle funzioni composte. Supponiamo che $F(f_1, \dots, f_m) = 0$ per un polinomio non nullo $F$ di grado minimo. Allora il vettore $(\partial F/\partial y_i)(f_1, \dots, f_m)$ è non nullo, e moltiplicato a sinistra per $J$ dà zero. Il rango di $J$ in un punto è al più il suo rango su $K(x_1, \dots, x_n)$, con uguaglianza in ogni punto fuori da un'ipersuperficie propria. Quindi il rango massimo in pochi punti scelti a caso dà il grado con alta probabilità.
:::

Il pacchetto calcola il rango in modo esatto, su $\mathbb{Q}$, in cinque punti fissati.

```go file=examples/A5/transcend/transcend.go region=jacobian
// Term is a monomial c x_1^e_1 ... x_n^e_n.
type Term struct {
    Coef int64
    Exp  []int
}

// MPoly is a polynomial in n variables with integer coefficients, a sum
// of terms.
type MPoly []Term

// Diff returns the partial derivative of f by the variable j.
func (f MPoly) Diff(j int) MPoly {
    var g MPoly
    for _, t := range f {
        if t.Exp[j] == 0 {
            continue
        }
        e := append([]int(nil), t.Exp...)
        e[j]--
        g = append(g, Term{t.Coef * int64(t.Exp[j]), e})
    }
    return g
}

// Eval returns the value of f at the rational point x.
func (f MPoly) Eval(x []*big.Rat) *big.Rat {
    s := new(big.Rat)
    for _, t := range f {
        v := new(big.Rat).SetInt64(t.Coef)
        for j, e := range t.Exp {
            for range e {
                v.Mul(v, x[j])
            }
        }
        s.Add(s, v)
    }
    return s
}

// TrDeg returns the transcendence degree over Q of the field generated by
// the polynomials fs in n variables. In characteristic 0 it is the rank of
// the Jacobian matrix (d f_i / d x_j) over Q(x_1, ..., x_n), and the rank at
// a point is at most that rank, with equality off a proper hypersurface.
// TrDeg takes the largest rank at a few fixed points.
func TrDeg(fs []MPoly, n int) int {
    best := 0
    seed := int64(7)
    for range 5 {
        x := make([]*big.Rat, n)
        for j := range x {
            seed = (seed*1103515245 + 12345) % 2147483648
            x[j] = big.NewRat(seed%97+2, seed%13+1)
        }
        m := make([][]*big.Rat, len(fs))
        for i, f := range fs {
            m[i] = make([]*big.Rat, n)
            for j := range n {
                m[i][j] = f.Diff(j).Eval(x)
            }
        }
        best = max(best, rank(m))
    }
    return best
}

// rank returns the rank of a matrix over Q by Gaussian elimination.
func rank(m [][]*big.Rat) int {
    r := 0
    if len(m) == 0 {
        return 0
    }
    for c := 0; c < len(m[0]) && r < len(m); c++ {
        piv := -1
        for i := r; i < len(m); i++ {
            if m[i][c].Sign() != 0 {
                piv = i
                break
            }
        }
        if piv < 0 {
            continue
        }
        m[r], m[piv] = m[piv], m[r]
        for i := r + 1; i < len(m); i++ {
            if m[i][c].Sign() == 0 {
                continue
            }
            k := new(big.Rat).Quo(m[i][c], m[r][c])
            for j := c; j < len(m[i]); j++ {
                m[i][j] = new(big.Rat).Sub(m[i][j], new(big.Rat).Mul(k, m[r][j]))
            }
        }
        r++
    }
    return r
}
```

::: example ex:aclo-jacobian (Gradi dal rango della jacobiana)
1. $x + y$, $xy$ e $x^2 + y^2$ in $\mathbb{Q}(x, y)$: le righe di $J$ sono $(1, 1)$, $(y, x)$ e $(2x, 2y)$. Il rango è 2, poiché $x - y \neq 0$, quindi $\operatorname{trdeg} = 2$. Infatti $x^2 + y^2 = (x + y)^2 - 2xy$.
2. $x$ e $x^2$: le righe sono $(1)$ e $(2x)$, di rango 1.
3. I polinomi simmetrici elementari $e_1, e_2, e_3$ in tre variabili: il rango è 3, e $J$ ha determinante $\pm(x_1 - x_2)(x_1 - x_3)(x_2 - x_3)$.
4. Le somme di potenze $p_1, p_2, p_3, p_4$ in tre variabili: il rango è al più 3, poiché ci sono tre colonne, e le prime tre, $p_1, p_2, p_3$, hanno già rango 3. Le identità di Newton (@prop:splf-newton-identities) scrivono $p_4$ come polinomio in $p_1$, $p_2$ e $p_3$.
5. $x^2 + y^2 - z^2$, $x$ e $y$: il rango è 3. Infatti $\mathbb{Q}(x, y, z)$ è algebrica sul campo generato da questi tre polinomi, poiché $z^2 = x^2 + y^2 - (x^2 + y^2 - z^2)$. Nell'anello $\mathbb{Q}[x, y, z]/(x^2 + y^2 - z^2)$ il primo polinomio diventa 0, e il campo delle frazioni ha grado di trascendenza 2 (@exr:aclo-cone).
:::

::: pitfall pit:aclo-jacobian-char-p (Il criterio jacobiano non funziona in caratteristica p)
In $\mathbb{F}_p(x)$ l'elemento $x^p$ è trascendente su $\mathbb{F}_p$, ma la sua derivata $px^{p-1}$ vale 0. Quindi la jacobiana del singolo polinomio $x^p$ ha rango 0, mentre $\operatorname{trdeg} \mathbb{F}_p(x^p) = 1$. Il criterio richiede caratteristica 0, o almeno un'estensione separabile.
:::

## Campi algebricamente chiusi dello stesso grado

Un campo algebricamente chiuso è determinato da due numeri, la sua caratteristica e il suo grado di trascendenza sul campo primo. È il teorema di Steinitz del 1910 [@steinitz1910].

::: proposition prop:aclo-closed-isomorphic (Classificazione dei campi algebricamente chiusi)
Siano $L$ e $L'$ campi algebricamente chiusi con la stessa caratteristica, e sia $k$ il loro comune campo primo, $\mathbb{Q}$ oppure $\mathbb{F}_p$. Se $\operatorname{trdeg}_k L = \operatorname{trdeg}_k L'$, allora $L \cong L'$.
:::

::: proof
Siano $B$ e $B'$ basi di trascendenza di $L/k$ e $L'/k$, e sia $\beta \colon B \to B'$ una biiezione. Poiché $B$ e $B'$ sono algebricamente indipendenti, $\beta$ si estende a un isomorfismo $\sigma \colon k(B) \to k(B')$, come nella discussione dopo la @def:aclo-independent. Ora $L$ è algebrico su $k(B)$ ed è algebricamente chiuso, quindi è una chiusura algebrica di $k(B)$. Allo stesso modo $L'$ è una chiusura algebrica di $k(B')$, e quindi di $k(B)$ tramite $\sigma$. Per il @thm:aclo-uniqueness, $\sigma$ si estende a un isomorfismo $L \to L'$.
:::

::: lean prop:aclo-closed-isomorphic
:::

Per $\mathbb{C}$ il grado di trascendenza su $\mathbb{Q}$ è la cardinalità di $\mathbb{R}$. Una base di trascendenza $B$ non può essere numerabile: allora $\mathbb{Q}(B)$ sarebbe numerabile, e lo sarebbero anche gli elementi algebrici su di esso, come nella dimostrazione della @prop:aclo-countable, ma questi sono tutti gli elementi di $\mathbb{C}$. Un calcolo più preciso dello stesso tipo dà $|B| = |\mathbb{R}|$.

::: example ex:aclo-automorphisms-c (Automorfismi selvaggi dei numeri complessi)
Estendiamo $\{\pi\}$ a una base di trascendenza $B$ di $\mathbb{C}/\mathbb{Q}$ ed estendiamo $\{e\}$ a una base $B'$. Entrambi gli insiemi $B \setminus \{\pi\}$ e $B' \setminus \{e\}$ hanno la cardinalità di $\mathbb{R}$, quindi esiste una biiezione $B \to B'$ che manda $\pi$ in $e$. La dimostrazione della @prop:aclo-closed-isomorphic la trasforma in un automorfismo $\sigma$ di $\mathbb{C}$ con $\sigma(\pi) = e$. Un simile $\sigma$ non è continuo, poiché i soli automorfismi continui di $\mathbb{C}$ sono l'identità e il coniugio complesso, ed entrambi fissano $\pi$. Esiste solo grazie al lemma di Zorn, e nessuno può scriverlo esplicitamente.
:::

::: check chk:aclo-bases
1. Trova una base di trascendenza di $\mathbb{Q}(x, y, z, xy/z)$ su $\mathbb{Q}$, e il suo grado di trascendenza.
2. Calcola la matrice jacobiana di $x^2 - y^2$ e $x - y$ in $\mathbb{Q}(x, y)$. I due polinomi sono indipendenti?
3. Perché $\mathbb{C}$ non è isomorfo a una chiusura algebrica di $\mathbb{Q}(t)$?
:::
