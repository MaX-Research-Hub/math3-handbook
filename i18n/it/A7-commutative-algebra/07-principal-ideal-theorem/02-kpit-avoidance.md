---
title: Scansamento dei primi e altezza
source: content/A7-commutative-algebra/07-principal-ideal-theorem/02-kpit-avoidance.md
source_hash: "bab0c632"
translator: agent
reviewed_by: ""
---

Gli anelli sono commutativi con $1$. Le dimostrazioni di questo capitolo spesso richiedono un elemento di un ideale che stia fuori da un numero finito di primi. Il **lemma di scansamento dei primi** dice quando un elemento così esiste.

::: proposition prop:kpit-avoidance (Scansamento dei primi)
Siano $\mathfrak{p}_1, \dots, \mathfrak{p}_n$ ideali primi di un anello $A$, e sia $I$ un ideale con $I \subseteq \mathfrak{p}_1 \cup \dots \cup \mathfrak{p}_n$. Allora $I \subseteq \mathfrak{p}_i$ per un certo $i$. Equivalentemente, se $I \not\subseteq \mathfrak{p}_i$ per ogni $i$, allora un certo $a \in I$ non appartiene a nessuno dei $\mathfrak{p}_i$.
:::

::: proof
Dimostriamo la seconda forma per induzione su $n$. Per $n = 1$ non c'è nulla da dimostrare. Sia $n \ge 2$ e supponiamo che $I \not\subseteq \mathfrak{p}_i$ per ogni $i$. Per induzione, applicata agli $n - 1$ primi diversi da $\mathfrak{p}_i$, esiste $a_i \in I$ che non appartiene a nessun $\mathfrak{p}_j$ con $j \neq i$. Se un $a_i$ sta anche fuori da $\mathfrak{p}_i$, abbiamo finito. Altrimenti $a_i \in \mathfrak{p}_i$ per ogni $i$. Poniamo
$$ a = a_1 + a_2 a_3 \cdots a_n \in I . $$
Il prodotto $a_2 \cdots a_n$ sta fuori dal primo $\mathfrak{p}_1$, poiché nessun fattore vi appartiene, mentre $a_1 \in \mathfrak{p}_1$. Quindi $a \notin \mathfrak{p}_1$. Per $j \ge 2$ il prodotto appartiene a $\mathfrak{p}_j$ e $a_1$ no, quindi $a \notin \mathfrak{p}_j$.
:::

::: lean prop:kpit-avoidance
:::

La dimostrazione usa il fatto che i $\mathfrak{p}_i$ sono primi. Per ideali che non sono primi l'enunciato non vale (@exr:kpit-avoidance-fails). La @fig:kpit-avoidance mostra i due casi.

::: figure fig:kpit-avoidance {fig=a7-kpit-avoidance width=0.75}
Lo scansamento dei primi. Un ideale $I$ che sta nell'unione di tre primi sta in uno di essi. In (a) $I$ non sta in nessuno dei tre, quindi non è contenuto nella loro unione: un certo elemento $a$ di $I$ li scansa tutti. In (b) $I$ sta in $\mathfrak{p}_2$.
:::

## L'altezza di un ideale

Il Capitolo 1 ha definito l'altezza di un primo come l'estremo superiore delle lunghezze delle catene di primi che terminano in esso (@def:prsp-height, @fig:kpit-height). Estendiamo la definizione a tutti gli ideali.

::: figure fig:kpit-height {fig=a7-kpit-height width=0.6}
L'altezza di un primo $\mathfrak{p}$. Una catena $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \mathfrak{p}_2 = \mathfrak{p}$ che termina in $\mathfrak{p}$ ha lunghezza $2$, il numero di passi. La catena $\mathfrak{p}_0' \subsetneq \mathfrak{p}$ a sinistra ha lunghezza $1$. L'altezza è la più grande di queste lunghezze.
:::

::: definition def:kpit-ideal-height (Altezza di un ideale)
Sia $I$ un ideale di un anello $A$. L'**altezza di un ideale** $I$ è
$$ \operatorname{ht}(I) = \inf \{ \operatorname{ht}(\mathfrak{p}) : \mathfrak{p} \text{ primo}, \ I \subseteq \mathfrak{p} \} , $$
un numero $0, 1, 2, \dots$ oppure $\infty$. Per $I = A$ l'insieme è vuoto e $\operatorname{ht}(A) = \infty$.
:::

::: lean def:kpit-ideal-height
:::

Se $\mathfrak{p} \subseteq \mathfrak{q}$ sono primi, una catena che termina in $\mathfrak{p}$ si prolunga con $\mathfrak{q}$ quando $\mathfrak{p} \neq \mathfrak{q}$, quindi $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{q})$. Perciò per un primo $I$ la definizione dà l'altezza della @def:prsp-height. Ogni primo che contiene $I$ contiene un primo minimale sopra $I$, per la @prop:prsp-minimal-exist. Quindi l'estremo inferiore si può calcolare sui primi minimali di $I$. Per un ideale proprio l'estremo inferiore è un minimo, poiché un insieme non vuoto di valori $0, 1, \dots, \infty$ ha un elemento minimo. In un anello noetheriano i primi minimali sopra $I$ sono in numero finito (@thm:prsp-components e le osservazioni successive).

::: example ex:kpit-two-components (Due componenti)
In $P = k[x, y, z]$ su un campo $k$, l'ideale $I = (xy, xz)$ è uguale a $(x) \cap (y, z)$. I suoi primi minimali sono $(x)$, di altezza $1$, e $(y, z)$, di altezza $2$, per il @cor:nlst-polynomial-dimension e la @prop:nlst-catenary. Quindi $\operatorname{ht}(I) = 1$. L'insieme degli zeri è formato da un piano e da una retta, e l'altezza vede la componente più grande.
:::

Per gli ideali monomiali di $k[x_1, \dots, x_n]$ i primi minimali si possono leggere direttamente. Un primo che contiene un monomio contiene una delle sue variabili. Quindi un primo $\mathfrak{p} \supseteq I$ contiene il primo $(T)$, dove $T$ è l'insieme delle variabili in $\mathfrak{p}$, e $T$ interseca ogni generatore. I primi minimali di $I$ sono dunque gli ideali $(T)$ per i più piccoli insiemi $T$ con questa proprietà. L'ideale $(T)$ è primo e il suo quoziente è un anello di polinomi in $n - |T|$ variabili. Quindi $\operatorname{ht}((T)) = n - (n - |T|) = |T|$ per l'@eq:nlst-height-dim.

::: algorithm alg:kpit-monomial-height (Primi minimali di un ideale monomiale)
Ingressi: monomi $m_1, \dots, m_r$ di $k[x_1, \dots, x_n]$. Uscita: i primi minimali di $I = (m_1, \dots, m_r)$ e $\operatorname{ht}(I)$.

1. Esamina gli insiemi $T$ di variabili dal più piccolo al più grande. Tieni $T$ quando contiene una variabile di ogni $m_j$ e non contiene nessun insieme già tenuto.
2. Stampa i primi $(T)$ per gli insiemi tenuti e, come $\operatorname{ht}(I)$, il numero di elementi del più piccolo.

Se un $m_j$ è $1$, allora $I$ è tutto l'anello, nessun insieme viene tenuto e l'altezza è $\infty$. L'algoritmo esamina tutti i $2^n$ insiemi, quindi va bene solo per un numero $n$ di variabili piccolo.
:::

```go file=examples/A7/height/height.go region=monomial-height
supp := make([]uint, len(gens)) // the variables of each generator, as a bit mask
for g, e := range gens {
    for i, a := range e {
        if a > 0 {
            supp[g] |= 1 << i
        }
    }
}
masks := make([]uint, 0, 1<<n)
for s := uint(0); s < 1<<n; s++ {
    masks = append(masks, s)
}
sort.SliceStable(masks, func(i, j int) bool { return bits.OnesCount(masks[i]) < bits.OnesCount(masks[j]) })
var found []uint
for _, s := range masks { // the sets of variables by size
    covers := true
    for _, g := range supp {
        if g&s == 0 { // the prime of s does not contain this generator
            covers = false
            break
        }
    }
    minimal := true
    for _, t := range found {
        if t&s == t { // a smaller prime lies inside
            minimal = false
            break
        }
    }
    if covers && minimal {
        found = append(found, s)
    }
}
```

I test in `examples/A7/height/height_test.go` trovano i primi minimali $(x)$ e $(y, z)$ dell'@ex:kpit-two-components, e l'altezza $2$ per $(xy, yz, xz)$.

## Altezza e dimensione

La disuguaglianza della @prop:prsp-height-dim vale per ogni ideale.

::: proposition prop:kpit-height-dim (Altezza e dimensione)
Per ogni ideale proprio $I$ di un anello $A$,
$$ \operatorname{ht}(I) + \dim A/I \le \dim A . $$ {#eq:kpit-height-dim}
:::

::: proof
Una catena $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_s$ di primi di $A/I$ proviene da una catena $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_s$ di primi di $A$ che contengono $I$. Allora $\dim A/\mathfrak{p}_0 \ge s$ e $\operatorname{ht}(I) \le \operatorname{ht}(\mathfrak{p}_0)$. Per la @prop:prsp-height-dim, $\operatorname{ht}(I) + s \le \operatorname{ht}(\mathfrak{p}_0) + \dim A/\mathfrak{p}_0 \le \dim A$. Prendiamo l'estremo superiore su tutte le catene.
:::

::: lean prop:kpit-height-dim
:::

In un dominio affine $A$ su un campo vale l'uguaglianza. Infatti l'@eq:nlst-height-dim dà $\operatorname{ht}(\mathfrak{p}) = \dim A - \dim A/\mathfrak{p}$ per ogni primo. Ogni catena di primi di $A/I$ parte da un primo che contiene un primo minimale $\mathfrak{p}$ di $I$. Quindi $\dim A/I$ è il massimo tra i $\dim A/\mathfrak{p}$ e $\operatorname{ht}(I)$ è il minimo tra i $\operatorname{ht}(\mathfrak{p})$, su questi $\mathfrak{p}$. In altri anelli la disuguaglianza può essere stretta. In $A = k[x, y, z]/(xy, xz)$ l'ideale massimale $\mathfrak{m} = (x - 1, y, z)$ corrisponde a un punto della retta dell'@ex:kpit-two-components fuori dal piano. Quindi $\operatorname{ht}(\mathfrak{m}) = 1$ e $\dim A/\mathfrak{m} = 0$, mentre $\dim A = 2$.

::: check chk:kpit-avoidance
1. In $k[x, y]$, trova un elemento di $(x, y)$ che non appartiene a nessuno dei primi $(x)$, $(y)$ e $(x + y)$.
2. Trova l'altezza dell'ideale $(x^2, xy)$ di $k[x, y]$.
:::
