---
title: L'algoritmo di Buchberger
source: content/A7-commutative-algebra/13-groebner-bases/05-grob-buchberger.md
source_hash: "c46032c9"
translator: agent
reviewed_by: ""
---

Come si può verificare una base di Gröbner, quando $\operatorname{in}(I)$ contiene infiniti elementi di $I$? Una combinazione di generatori ha un monomio direttore inatteso solo se i termini direttori si annullano. Buchberger dimostrò che basta controllare un solo annullamento per ogni coppia di generatori.

## Gli S-polinomi

::: definition def:grob-s-polynomial (S-polinomio)
Fissato un ordine monomiale, siano $f, g \in P$ non nulli e sia $L$ il minimo comune multiplo di $\mathrm{LM}(f)$ e $\mathrm{LM}(g)$. Il **S-polinomio** di $f$ e $g$ è
$$ S(f, g) = \frac{L}{\mathrm{LT}(f)}\, f - \frac{L}{\mathrm{LT}(g)}\, g . $$ {#eq:grob-s-polynomial}
:::

::: lean def:grob-s-polynomial
:::

Entrambi i prodotti hanno termine direttore $L$, con coefficiente $1$. Quindi $S(f, g)$ è $0$ oppure ha monomio direttore minore di $L$. Appartiene a $(f, g)$, e $S(g, f) = -S(f, g)$. Per $f = x^3 - y^2$ e $g = xy^2 - x$ in grlex abbiamo $L = x^3y^2$ e
$$ S(f, g) = y^2(x^3 - y^2) - x^2(xy^2 - x) = x^3 - y^4 , $$
come nella @fig:grob-s-polynomial.

::: figure fig:grob-s-polynomial {fig=a7-grob-s-polynomial width=0.7}
L'S-polinomio di $f = x^3 - y^2$ e $g = xy^2 - x$, con $x^ay^b$ in $(a, b)$. La moltiplicazione per $y^2$ sposta verso l'alto i due termini di $f$, e la moltiplicazione per $x^2$ sposta verso destra i due termini di $g$. I termini direttori si incontrano in $L = x^3y^2$ e si annullano. Restano i punti cerchiati, $y^4$ e $x^3$. Il punto $x^3$ è anche un termine di $f$.
:::

::: lemma lem:grob-cancellation (Cancellazione)
Fissato un ordine monomiale, sia $x^\delta$ un monomio.

1. Siano $p_1, \dots, p_e \in P$ non nulli con $\mathrm{LM}(p_j) = x^\delta$ per ogni $j$, e siano $c_1, \dots, c_e \in k$. Supponiamo che $\sum_j c_j p_j$ sia $0$ oppure abbia un monomio direttore minore di $x^\delta$. Allora $\sum_j c_j p_j$ è una combinazione lineare su $k$ di $S(p_1, p_e), \dots, S(p_{e - 1}, p_e)$. Ciascuno di questi polinomi è $0$ oppure ha un monomio direttore minore di $x^\delta$.
2. Siano $f, g \in P$ non nulli e siano $u, v$ monomi tali che $u\,\mathrm{LM}(f) = v\,\mathrm{LM}(g) = x^\delta$. Allora il minimo comune multiplo $L$ di $\mathrm{LM}(f)$ e $\mathrm{LM}(g)$ divide $x^\delta$, e $S(uf, vg) = (x^\delta/L)\, S(f, g)$.
:::

::: proof
*Punto 1.* Il minimo comune multiplo di $x^\delta$ e $x^\delta$ è $x^\delta$. Quindi $S(p_j, p_e) = p_j/\mathrm{LC}(p_j) - p_e/\mathrm{LC}(p_e)$, e $x^\delta$ si annulla. Poniamo $d_j = c_j\,\mathrm{LC}(p_j)$. Il coefficiente di $x^\delta$ in $\sum_j c_j p_j$ è $d_1 + \dots + d_e$ e, per ipotesi, è $0$. Quindi
$$ \sum_{j < e} d_j\, S(p_j, p_e) = \sum_{j < e} c_j p_j - \Bigl(\sum_{j < e} d_j\Bigr) \frac{p_e}{\mathrm{LC}(p_e)} = \sum_{j < e} c_j p_j + \frac{d_e}{\mathrm{LC}(p_e)}\, p_e = \sum_{j \le e} c_j p_j . $$

*Punto 2.* Il monomio $x^\delta$ è un multiplo comune di $\mathrm{LM}(f)$ e $\mathrm{LM}(g)$, quindi $L$ lo divide. Poiché $\mathrm{LT}(uf) = u\,\mathrm{LT}(f)$ e $\mathrm{LT}(vg) = v\,\mathrm{LT}(g)$,
$$ S(uf, vg) = \frac{x^\delta}{\mathrm{LT}(f)}\, f - \frac{x^\delta}{\mathrm{LT}(g)}\, g = \frac{x^\delta}{L}\, S(f, g) . $$
:::

::: lean lem:grob-cancellation
:::

## Il criterio

::: theorem thm:grob-criterion (Criterio di Buchberger)
Fissato un ordine monomiale, siano $g_1, \dots, g_s \in P$ non nulli e sia $I = (g_1, \dots, g_s)$. Le condizioni seguenti sono equivalenti.

1. L'insieme $\{g_1, \dots, g_s\}$ è una base di Gröbner di $I$.
2. Per ogni $i < j$, il resto della divisione di $S(g_i, g_j)$ per l'elenco $g_1, \dots, g_s$ è $0$.
3. Per ogni $i < j$, il polinomio $S(g_i, g_j)$ ha una rappresentazione standard mediante $g_1, \dots, g_s$.
:::

::: proof
*(1) implica (2).* Poiché $S(g_i, g_j) \in I$, questo segue dal @cor:grob-membership.

*(2) implica (3).* Una divisione con resto $0$ dà una rappresentazione standard, per la proprietà 2 del @thm:grob-division.

*(3) implica (1).* Sia $f \in I$ non nullo. Mostriamo che un certo $\mathrm{LM}(g_i)$ divide $\mathrm{LM}(f)$. Scriviamo
$$ f = h_1 g_1 + \dots + h_s g_s , $$ {#eq:grob-representation}
e sia $x^\delta$ il più grande tra i monomi $\mathrm{LM}(h_i g_i)$ con $h_i \ne 0$. Ci sono molte equazioni di questo tipo. Per la @prop:grob-well-ordered possiamo scegliere una per cui $x^\delta$ sia minimo. Allora $\mathrm{LM}(f) \le x^\delta$. Se sono uguali, allora $\mathrm{LM}(f) = \mathrm{LM}(h_i)\,\mathrm{LM}(g_i)$ per un certo $i$, e la tesi è dimostrata.

Supponiamo ora che $\mathrm{LM}(f) < x^\delta$. Troviamo un'equazione con un $x^\delta$ più piccolo, e questo è una contraddizione. Sia $J$ l'insieme degli $i$ tali che $\mathrm{LM}(h_i g_i) = x^\delta$. Per $i \in J$ scriviamo $\mathrm{LT}(h_i) = c_i u_i$ con $c_i \in k$ e $u_i$ monomio, e poniamo $p_i = u_i g_i$. Allora $\mathrm{LM}(p_i) = x^\delta$, e
$$ f = \sum_{i \in J} c_i p_i + \sum_{i \in J} \bigl(h_i - \mathrm{LT}(h_i)\bigr) g_i + \sum_{i \notin J} h_i g_i . $$ {#eq:grob-split}
Tutti i prodotti nelle ultime due somme sono $0$ oppure hanno monomi direttori minori di $x^\delta$. Lo stesso vale per $f$, e quindi per $\sum_{i \in J} c_i p_i$. Sia $e$ l'indice massimo in $J$. Per il punto 1 del @lem:grob-cancellation esistono $b_j \in k$ tali che
$$ \sum_{i \in J} c_i p_i = \sum_{j \in J,\ j \ne e} b_j\, S(p_j, p_e) . $$
Per il punto 2, $S(p_j, p_e) = v_j\, S(g_j, g_e)$ per un monomio $v_j$. Per (3), $S(g_j, g_e) = \sum_l a_{jl}\, g_l$ è una rappresentazione standard. Quindi, per $a_{jl} \ne 0$,
$$ \mathrm{LM}(v_j a_{jl} g_l) \le v_j\,\mathrm{LM}\bigl(S(g_j, g_e)\bigr) = \mathrm{LM}\bigl(S(p_j, p_e)\bigr) < x^\delta . $$
Sostituiamo la prima somma nell'@eq:grob-split con $\sum_j \sum_l b_j v_j a_{jl}\, g_l$ e raccogliamo i multipli di ogni $g_l$. Il risultato è un'equazione come l'@eq:grob-representation, in cui ogni prodotto è $0$ oppure ha monomio direttore minore di $x^\delta$. Questo contraddice la scelta di $x^\delta$.
:::

::: lean thm:grob-criterion
:::

Chiamiamo questo teorema **criterio di Buchberger**. Trasforma infinite verifiche in un numero finito di verifiche. La condizione 3 è più utile nelle dimostrazioni, perché una rappresentazione standard resta tale quando l'elenco cresce.

Come prima applicazione, dimostriamo l'affermazione sulla scalinata. Siano $g_1 = x^3 - y^2$, $g_2 = xy^2 - x$ e $g_3 = y^4 - y^2$, in grlex. Allora
$$ S(g_1, g_2) = x^3 - y^4 = g_1 - g_3 , \qquad S(g_1, g_3) = x^3y^2 - y^6 = y^2 g_1 - y^2 g_3 , \qquad S(g_2, g_3) = 0 . $$
Nelle prime due equazioni nessun prodotto ha monomio direttore maggiore di quello del primo membro. Quindi sono rappresentazioni standard, e $\{g_1, g_2, g_3\}$ è una base di Gröbner.

## L'algoritmo

Se un resto non è $0$, lo aggiungiamo all'elenco. Questo è l'algoritmo della @fig:grob-flow.

::: figure fig:grob-flow {fig=a7-grob-flow width=0.75}
L'algoritmo di Buchberger. Un resto $r \ne 0$ entra nell'elenco $G$ e genera nuove coppie. L'algoritmo termina quando non restano coppie.
:::

::: theorem thm:grob-algorithm (Algoritmo di Buchberger)
Fissato un ordine monomiale, siano $f_1, \dots, f_s \in P$. Sia $G$ l'elenco degli $f_i$ non nulli. Esaminiamo tutte le coppie di elementi di $G$, in qualsiasi ordine. Per ogni coppia calcoliamo il resto $r$ della divisione del suo S-polinomio per $G$. Se $r \ne 0$, aggiungiamo $r$ a $G$, e allora bisogna trattare anche le coppie di $r$ con gli elementi precedenti. Questa procedura termina e, alla fine, $G$ è una base di Gröbner di $(f_1, \dots, f_s)$.
:::

::: proof
*Termina.* Sia $r \ne 0$ un elemento aggiunto a $G$. Nessun $\mathrm{LM}(g)$ con $g \in G$ divide $\mathrm{LM}(r)$, quindi $\mathrm{LM}(r)$ non appartiene all'ideale generato da questi $\mathrm{LM}(g)$. Quindi questo ideale monomiale cresce strettamente a ogni nuovo elemento. L'anello $P$ è noetheriano (@cor:noeth-polynomials), quindi gli ideali di $P$ soddisfano la condizione della catena ascendente. Perciò si aggiunge solo un numero finito di elementi, e le coppie sono in numero finito.

*È corretta.* Ogni S-polinomio e ogni resto appartengono a $I = (f_1, \dots, f_s)$, quindi $G$ genera sempre $I$. Sia $g, g'$ una coppia nell'elenco finale. Quando l'abbiamo trattata, la divisione ha dato $S(g, g') = \sum_i q_i g_i + r$ con elementi $g_i$ dell'elenco in quel momento. Se $r = 0$, questa è una rappresentazione standard. Se $r \ne 0$, allora $r$ è nell'elenco finale e $\mathrm{LM}(r) \le \mathrm{LM}(S(g, g'))$, quindi anche questa è una rappresentazione standard. Per il @thm:grob-criterion, $G$ è una base di Gröbner di $I$.
:::

::: lean thm:grob-algorithm
:::

L'**algoritmo di Buchberger** in questa forma tratta ogni coppia. Alcune coppie si possono omettere, per esempio quando $\mathrm{LM}(g)$ e $\mathrm{LM}(g')$ non hanno variabili in comune (@exr:grob-buchberger-thesis).

## Basi ridotte

Una base di Gröbner non è unica, poiché le si può aggiungere un altro elemento non nullo di $I$. Ce n'è però una determinata da $I$ e dall'ordine.

::: definition def:grob-reduced (Base di Gröbner ridotta)
Una base di Gröbner $G$ è una **base di Gröbner ridotta** se $\mathrm{LC}(g) = 1$ per ogni $g \in G$ e nessun termine di $g$ è divisibile per $\mathrm{LM}(g')$, qualunque sia $g' \in G$ con $g' \ne g$.
:::

::: lean def:grob-reduced
:::

::: theorem thm:grob-reduced (Esistenza e unicità della base ridotta)
Fissato un ordine monomiale, ogni ideale $I$ di $P$ ha esattamente una base di Gröbner ridotta.
:::

::: proof
Sia $M$ l'insieme dei monomi di $\operatorname{in}(I)$ che non sono divisibili per nessun altro monomio di $\operatorname{in}(I)$. Ogni monomio di $\operatorname{in}(I)$ ha un divisore in $M$: basta prendere un suo divisore di grado minimo in $\operatorname{in}(I)$. Quindi $M$ genera $\operatorname{in}(I)$. Viceversa, un insieme di monomi che genera $\operatorname{in}(I)$ contiene $M$, per il @lem:noeth-monomial-membership. Quindi $M$ è finito, per il lemma di Dickson. Scriviamo $M = \{m_1, \dots, m_s\}$.

*Esistenza.* Sia $r_i$ il resto di $m_i$ modulo $I$, e sia $g_i = m_i - r_i \in I$. Nessun termine di $r_i$ appartiene a $\operatorname{in}(I)$, mentre $m_i$ vi appartiene. Quindi $m_i$ compare in $g_i$ con coefficiente $1$, e $g_i \ne 0$. Il monomio direttore di $g_i$ appartiene a $\operatorname{in}(I)$, e $m_i$ è l'unico monomio di $g_i$ che vi appartiene. Quindi $\mathrm{LT}(g_i) = m_i$, e $\{g_1, \dots, g_s\}$ è una base di Gröbner. È ridotta, perché nessun $m_j$ divide un termine di $r_i$, e nessun $m_j$ con $j \ne i$ divide $m_i$.

*Unicità.* Sia $G$ una base di Gröbner ridotta di $I$. I suoi monomi direttori generano $\operatorname{in}(I)$, quindi contengono $m_1, \dots, m_s$. Ogni monomio direttore di $G$ è multiplo di un certo $m_i$. Per definizione nessun $\mathrm{LM}(g)$ è divisibile per $\mathrm{LM}(g')$ con $g' \in G$ diverso da $g$. Dunque $G$ ha esattamente $s$ elementi, con i termini direttori $m_1, \dots, m_s$. Sia $g \in G$ l'elemento con termine direttore $m_i$ e scriviamo $g = m_i - r$. I termini di $r$ sono minori di $m_i$, quindi $m_i$ non ne divide nessuno. Neanche gli altri $m_j$ li dividono, perché $G$ è ridotta. Nessun termine di $r$ appartiene a $\operatorname{in}(I)$, e $m_i - r = g \in I$. Per la @prop:grob-unique-remainder, $r = r_i$ e $g = g_i$.
:::

::: lean thm:grob-reduced
:::

Quindi due ideali sono uguali esattamente quando le loro basi di Gröbner ridotte, in uno stesso ordine, sono uguali. In particolare, $I = P$ esattamente quando la base ridotta è $\{1\}$.

::: algorithm alg:grob-buchberger (Base di Gröbner ridotta)
Ingressi: un elenco `fs` di polinomi a coefficienti razionali, con i termini di ciascuno in qualsiasi ordine. Uscita di `Buchberger`: la base di Gröbner del @thm:grob-algorithm. Uscita di `Reduced`: la base ridotta, secondo la dimostrazione di esistenza del @thm:grob-reduced, con il monomio direttore massimo per primo. La funzione `minimal` verifica se $\mathrm{LM}(g_i)$ è uno degli $m_j$ e sceglie un elemento per ogni $m_j$.

```go file=examples/A7/groebner/groebner.go region=buchberger
// sorted returns a copy of f with its terms sorted by o.
func (o Order) sorted(f Poly) Poly {
    g := slices.Clone(f)
    slices.SortFunc(g, func(s, t Term) int { return o(t.E, s.E) })
    return g
}

// Buchberger returns a Gröbner basis of the ideal generated by fs. It sorts
// a copy of each generator, so the terms of fs may come in any order.
func (o Order) Buchberger(fs []Poly) []Poly {
    var g []Poly
    for _, f := range fs {
        if len(f) > 0 {
            g = append(g, o.sorted(f))
        }
    }
    for j := 1; j < len(g); j++ {
        for i := 0; i < j; i++ {
            if _, r := o.Divide(o.SPoly(g[i], g[j]), g); len(r) > 0 {
                g = append(g, r)
            }
        }
    }
    return g
}

// Reduced returns the reduced Gröbner basis of the ideal generated by fs.
func (o Order) Reduced(fs []Poly) []Poly {
    g := o.Buchberger(fs)
    var out []Poly
    for i := range g {
        if !minimal(g, i) {
            continue
        }
        m := Poly{{big.NewRat(1, 1), g[i][0].E}}
        _, r := o.Divide(m, g)
        out = append(out, o.sub(m, Term{m[0].C, make([]int, len(m[0].E))}, r))
    }
    slices.SortFunc(out, func(f, h Poly) int { return o(h[0].E, f[0].E) })
    return out
}
```
:::

## Un esempio a mano

Sia $I = (y - x^2, z - x^3)$ in $k[x, y, z]$ con lex, $x > y > z$. Scriviamo i generatori con coefficiente direttore $1$, come $g_1 = x^2 - y$ e $g_2 = x^3 - z$. Il primo S-polinomio è
$$ S(g_1, g_2) = x(x^2 - y) - (x^3 - z) = -xy + z . $$
Nessun monomio direttore divide $xy$ o $z$, quindi il resto è nuovo e, a meno del segno, è $g_3 = xy - z$. L'elenco delle coppie passa da una a tre. La @fig:grob-buchberger mostra tutto lo svolgimento. I nuovi elementi sono $g_4 = xz - y^2$ e $g_5 = y^3 - z^2$, e tutte le coppie con $g_5$ danno resto $0$.

::: figure fig:grob-buchberger {fig=a7-grob-buchberger width=0.9}
L'algoritmo di Buchberger per $g_1 = x^2 - y$ e $g_2 = x^3 - z$ in lex. Le dieci coppie, con gli S-polinomi e i resti. Le righe in grassetto aggiungono un elemento, che è il resto con il segno scelto in modo che il coefficiente direttore sia $1$.
:::

I monomi direttori sono $x^2, x^3, xy, xz, y^3$. Poiché $x^2$ divide $x^3$, eliminiamo $g_2$. Gli altri elementi soddisfano la @def:grob-reduced, quindi la base di Gröbner ridotta è
$$ x^2 - y, \qquad xy - z, \qquad xz - y^2, \qquad y^3 - z^2 . $$ {#eq:grob-cubic-lex}

::: check chk:grob-buchberger
1. Calcola $S(f, g)$ per $f = 2x^2y - z$ e $g = 3xy^2 + 1$ in lex.
2. Verifica a mano le righe $(2, 4)$ e $(3, 4)$ della @fig:grob-buchberger.
3. Trova la base di Gröbner ridotta di $(2x + 4y,\ x + y)$ in lex. Che cosa fa l'algoritmo con i polinomi di grado $1$?
:::
