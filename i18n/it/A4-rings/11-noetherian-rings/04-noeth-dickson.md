---
title: Ideali monomiali e lemma di Dickson
source: content/A4-rings/11-noetherian-rings/04-noeth-dickson.md
source_hash: "d8c3d0fa"
translator: agent
reviewed_by: ""
---

## I monomi come vettori

Sia $F$ un campo. Un *monomio* in $F[x_1, \dots, x_n]$ è un prodotto $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ con $\alpha = (\alpha_1, \dots, \alpha_n)$ in $\mathbb{N}^n$. Un *termine* è $c x^\alpha$ con $c \in F$ non nullo. Ogni polinomio è una somma di termini con monomi diversi, in modo unico. Il monomio $x^\alpha$ divide $x^\beta$ esattamente quando $\alpha_i \leq \beta_i$ per ogni $i$. Scriviamo $\alpha \leq \beta$ per questo ordine su $\mathbb{N}^n$. È un ordine parziale: $(2, 0)$ e $(0, 1)$ non sono confrontabili.

::: definition def:noeth-monomial-ideal (Ideale monomiale)
Un **ideale monomiale** di $F[x_1, \dots, x_n]$ è un ideale generato da un insieme di monomi. L'insieme può essere infinito.
:::

::: lean def:noeth-monomial-ideal
:::

Quindi $(x^2, xy^3)$ e $(x^k y^{10-k} : 0 \leq k \leq 10)$ sono ideali monomiali di $F[x, y]$, mentre $(x + y)$ non lo è, come mostra il lemma seguente. Chiedersi se un polinomio appartiene a un ideale monomiale è una domanda sui vettori.

::: lemma lem:noeth-monomial-membership (Appartenenza a un ideale monomiale)
Sia $I$ l'ideale generato da un insieme $M$ di monomi.

1. Un monomio $x^\beta$ appartiene a $I$ esattamente quando un certo $x^\alpha \in M$ lo divide.
2. Un polinomio $f$ appartiene a $I$ esattamente quando ogni termine di $f$ appartiene a $I$.
:::

::: proof
Sia $f \in I$. Allora $f = h_1 x^{\alpha(1)} + \dots + h_k x^{\alpha(k)}$ con $h_j \in F[x_1, \dots, x_n]$ e $x^{\alpha(j)} \in M$. Scriviamo ogni $h_j$ come somma di termini e sviluppiamo il prodotto. Ogni termine a destra è un multiplo di qualche $x^{\alpha(j)}$. Il coefficiente di $x^\beta$ in $f$ è la somma dei coefficienti dei termini con monomio $x^\beta$. Se non è $0$, allora qualche termine ha monomio $x^\beta$, e quindi $x^\beta$ è un multiplo di qualche $x^{\alpha(j)}$. Questo dimostra una direzione di entrambe le parti. L'altra direzione vale perché $I$ è un ideale.
:::

::: lean lem:noeth-monomial-membership
:::

Per il lemma, $x + y \notin (x^2, xy^3)$, e $(x + y)$ non è un ideale monomiale: se lo fosse, per il lemma conterrebbe il termine $x$.

## Lemma di Dickson

I monomi di un ideale monomiale di $F[x, y]$ sono i punti di $\mathbb{N}^2$ che stanno sopra e a destra di un generatore. La loro unione ha un bordo a forma di scalinata, e i generatori che contano si trovano agli angoli, come nella @fig:noeth-opening. Il teorema seguente dice che gli angoli sono in numero finito.

::: theorem thm:noeth-dickson (Lemma di Dickson)
1. Sia $I$ l'ideale di $F[x_1, \dots, x_n]$ generato da un insieme $M$ di monomi. Allora un numero finito di monomi di $M$ genera $I$.
2. Per ogni successione infinita $\alpha(1), \alpha(2), \dots$ in $\mathbb{N}^n$ esistono indici $i < j$ con $\alpha(i) \leq \alpha(j)$.
:::

::: proof
1. Per il @cor:noeth-polynomials l'ideale $I$ è finitamente generato, diciamo $I = (f_1, \dots, f_k)$. Ogni termine di $f_j$ appartiene a $I$ per il @lem:noeth-monomial-membership, quindi un monomio di $M$ lo divide. Sia $M_0$ un insieme finito di monomi di $M$ che contiene un divisore di questo tipo per ogni termine di ogni $f_j$. Allora ogni $f_j$ appartiene a $(M_0)$, e $I \subseteq (M_0) \subseteq I$.
2. Gli ideali $I_k = (x^{\alpha(1)}, \dots, x^{\alpha(k)})$ formano una catena ascendente, che si ferma per il @cor:noeth-polynomials. Quindi $I_N = I_{N+1}$ per un certo $N$. Allora $x^{\alpha(N+1)} \in I_N$, e per il @lem:noeth-monomial-membership qualche $x^{\alpha(i)}$ con $i \leq N$ lo divide. Poniamo $j = N + 1$.
:::

::: lean thm:noeth-dickson
:::

Questa dimostrazione usa il teorema della base. Il lemma di Dickson ammette anche una dimostrazione diretta per induzione su $n$, che non usa affatto gli anelli (@exr:noeth-dickson-induction). Con la dimostrazione diretta, il ragionamento alla fine di questa sezione fornisce una seconda dimostrazione del teorema della base su un campo.

Il punto 2 dice che $\mathbb{N}^n$ non ha un'anticatena infinita né una catena infinita strettamente discendente: un ordine con questa proprietà è un *buon quasi-ordine*. Una successione finita può evitare una coppia di questo tipo. In $\mathbb{N}^2$ gli $11$ vettori $(k, 10 - k)$ formano un'anticatena. Ma una successione infinita non può farlo, e la @fig:noeth-dickson segue una successione finché non appare la coppia.

::: figure fig:noeth-dickson {fig=a4-noeth-dickson width=0.6}
La successione $(1, 6), (2, 4), (4, 3), (5, 1), (0, 7), (7, 0), (3, 5)$ in $\mathbb{N}^2$. Ogni punto è numerato secondo la sua posizione nella successione, e la regione ombreggiata contiene i vettori che stanno sopra uno dei primi sei punti. Il settimo punto $(3, 5)$ è il primo a cadere nella regione: sta sopra il secondo punto $(2, 4)$, quindi $x^2 y^4$ divide $x^3 y^5$.
:::

## Generatori minimali

Un ideale monomiale $I$ ha un insieme di generatori migliore degli altri. Chiamiamo *minimale* un monomio di $I$ se nessun altro monomio di $I$ lo divide. Per il @thm:noeth-dickson un numero finito di monomi di $I$ lo genera. Un monomio minimale è un multiplo di uno di questi, quindi è uno di questi, e i monomi minimali sono in numero finito. Essi generano $I$: un monomio di $I$ ha un divisore in $I$ di grado minimo, e quel divisore è minimale. Ogni insieme di generatori monomiali di $I$ deve contenere ogni monomio minimale $m$: un generatore divide $m$, e può essere solo $m$ stesso. Quindi i monomi minimali formano l'unico insieme minimale di generatori monomiali. In $F[x, y]$ sono gli angoli della scalinata.

Per trovarli a partire da un elenco finito di generatori, eliminiamo ogni generatore che un altro divide.

::: algorithm alg:noeth-minimal-generators (Generatori minimali di monomi)
1. per ogni generatore $g$ nell'elenco
2. | elimina $g$ se un altro generatore $h$ divide $g$, a meno che $h = g$ e $h$ appaia più avanti nell'elenco
3. restituisci i generatori rimasti, nell'ordine
:::

Il pacchetto `monomial` memorizza un monomio come vettore degli esponenti, una slice di `int`. Di due generatori uguali tiene il primo, e ordina il risultato:

```go file=examples/A4/monomial/monomial.go region=minimal
// MinimalGenerators returns the minimal generators of the ideal generated by
// gens: the generators that no other generator divides, each once. Every
// set of monomial generators of the ideal contains them, so the answer does
// not depend on the list it starts from. The result is sorted.
func MinimalGenerators(gens []Monomial) []Monomial {
    var min []Monomial
    for i, g := range gens {
        keep := true
        for j, h := range gens {
            if j == i || !Divides(h, g) {
                continue
            }
            // h divides g. Drop g, unless h = g and h comes later:
            // of equal generators we keep the first.
            if !slices.Equal(h, g) || j < i {
                keep = false
                break
            }
        }
        if keep {
            min = append(min, slices.Clone(g))
        }
    }
    slices.SortFunc(min, slices.Compare)
    return min
}
```

Per $I = (x^3, x^2 y, y^4, x y^3, x^2 y^2)$ il generatore $x^2 y^2$ è un multiplo di $x^2 y$, e i generatori minimali sono $y^4$, $x y^3$, $x^2 y$ e $x^3$.

## I monomi sotto la scalinata

I monomi che non appartengono a $I$ stanno sotto la scalinata. Sono i *monomi standard* di $I$.

::: proposition prop:noeth-standard-basis (I monomi standard formano una base)
Sia $I$ un ideale monomiale di $F[x_1, \dots, x_n]$. Le classi dei monomi standard di $I$ formano una base dello spazio vettoriale $F[x_1, \dots, x_n] / I$ su $F$. Questo spazio ha dimensione finita esattamente quando per ogni $i$ una potenza di $x_i$ appartiene a $I$.
:::

::: proof
Le classi di tutti i monomi generano il quoziente, e la classe di un monomio di $I$ è $0$. Quindi le classi dei monomi standard generano. Supponiamo che $\sum c_\beta x^\beta \in I$, una somma finita su monomi standard. Per il @lem:noeth-monomial-membership ogni termine $c_\beta x^\beta$ con $c_\beta \neq 0$ appartiene a $I$, ma $x^\beta \notin I$. Quindi ogni $c_\beta$ è $0$, e le classi sono linearmente indipendenti.

Se $x_i^{b_i} \in I$ per ogni $i$, allora un monomio standard $x^\beta$ ha $\beta_i < b_i$ per ogni $i$. Ce ne sono al più $b_1 b_2 \cdots b_n$. Se nessuna potenza di $x_i$ appartiene a $I$, allora $1, x_i, x_i^2, \dots$ sono infiniti monomi standard.
:::

Nella @fig:noeth-opening l'ideale $(x^5, x^3 y, x y^2, y^4)$ ha $10$ monomi standard, quindi il quoziente ha dimensione $10$. In tre variabili i monomi standard sono cubi, impilati in un angolo, come nella @fig:noeth-staircase-3d.

::: figure fig:noeth-staircase-3d {fig=a4-noeth-staircase-3d width=0.6}
I monomi standard di $I = (x^3, y^2, z^2, xyz)$ in $F[x, y, z]$, con il monomio $x^a y^b z^c$ rappresentato come il cubo unitario con vertice in $(a, b, c)$. Ci sono $10$ cubi. Il cubo di $xyz$ manca, e manca anche quello di $x^2 y z$ accanto.
:::

Il secondo algoritmo elenca i monomi standard. Trova un limite $b_i$ per ogni variabile dalle potenze pure tra i generatori, e poi verifica ogni vettore della scatola $0 \leq \beta_i < b_i$.

::: algorithm alg:noeth-standard-monomials (Monomi standard)
1. per ogni variabile $x_i$
2. | sia $b_i$ il più piccolo $e$ tale che $x_i^e$ sia un generatore; se non esiste, segnala che l'elenco è infinito
3. per ogni $\beta$ con $0 \leq \beta_i < b_i$ per tutti gli $i$
4. | conserva $x^\beta$ se nessun generatore lo divide
5. restituisci i monomi conservati
:::

Se $I$ contiene una potenza di $x_i$, allora qualche generatore è una potenza di $x_i$, per il @lem:noeth-monomial-membership. Quindi il passo 2 non omette alcun limite. La scansione della scatola è una ricorsione sulle variabili:

```go file=examples/A4/monomial/monomial.go region=standard
// StandardMonomials returns the monomials that are not in the ideal, the
// cells under the staircase. Their classes form a basis of the quotient
// F[x_1, ..., x_n] / I, so their number is its dimension. The list is finite
// exactly when, for each variable x_i, some power of x_i lies in the ideal;
// otherwise the function returns false. The monomials come in the order of
// their exponent vectors.
func StandardMonomials(gens []Monomial, n int) ([]Monomial, bool) {
    bound := make([]int, n) // the least b with x_i^b in the ideal
    for i := range bound {
        bound[i] = -1
        for _, g := range gens {
            if pure(g, i) && (bound[i] < 0 || g[i] < bound[i]) {
                bound[i] = g[i]
            }
        }
        if bound[i] < 0 {
            return nil, false
        }
    }
    var out []Monomial
    m := make(Monomial, n)
    var walk func(i int)
    walk = func(i int) {
        if i == n {
            if !In(gens, m) {
                out = append(out, slices.Clone(m))
            }
            return
        }
        for e := 0; e < bound[i]; e++ {
            m[i] = e
            walk(i + 1)
        }
        m[i] = 0
    }
    walk(0)
    return out, true
}

// pure reports whether g is a power x_i^e with e >= 0.
func pure(g Monomial, i int) bool {
    for j, e := range g {
        if j != i && e != 0 {
            return false
        }
    }
    return true
}
```

I test del pacchetto verificano che il numero di monomi standard in una scatola coincida con un conteggio per inclusione-esclusione sui minimi comuni multipli dei generatori. Verificano anche il punto 2 del @thm:noeth-dickson su successioni casuali. Una successione nella scatola $\{0, \dots, b - 1\}^n$ di lunghezza $b^n + 1$ ripete un vettore, quindi deve avere una coppia, e la ricerca trova la prima:

```go file=examples/A4/monomial/monomial.go region=dickson
// DicksonPair returns the first j, and an i < j, such that seq[i] divides
// seq[j]. Dickson's lemma says that every infinite sequence of monomials has
// such a pair, so a long enough sequence has one; the function reports false
// when the given finite sequence has none.
func DicksonPair(seq []Monomial) (i, j int, ok bool) {
    for j = range seq {
        for i = 0; i < j; i++ {
            if Divides(seq[i], seq[j]) {
                return i, j, true
            }
        }
    }
    return 0, 0, false
}
```

## Una seconda dimostrazione del teorema della base

I termini direttori funzionano anche in più variabili, purché i monomi siano ordinati. L'*ordine lessicografico* pone $x^\alpha > x^\beta$ quando la prima componente non nulla di $\alpha - \beta$ è positiva. Quindi $x > y^{100}$ e $x^2 y > x^2 > x y^5$ in $F[x, y]$. Questo ordine è totale, e $x^\alpha > x^\beta$ implica $x^{\alpha + \gamma} > x^{\beta + \gamma}$. È anche un buon ordine: in un insieme non vuoto di vettori si prendono quelli con la prima componente minima, tra questi quelli con la seconda componente minima, e così via. Il *termine direttore* di $f \neq 0$ è il suo termine con il monomio massimo, e chiamiamo quel monomio $\mathrm{LM}(f)$.

::: proposition prop:noeth-leading-terms (Monomi direttori e generatori)
Sia $I$ un ideale non nullo di $F[x_1, \dots, x_n]$, e sia $\mathrm{LM}(I)$ l'ideale monomiale generato dai monomi $\mathrm{LM}(f)$ con $f \in I$ non nullo. Se $g_1, \dots, g_k \in I$ e i monomi $\mathrm{LM}(g_j)$ generano $\mathrm{LM}(I)$, allora $I = (g_1, \dots, g_k)$.
:::

::: proof
Supponiamo il contrario. Tra gli $f \in I$ non nulli che non appartengono a $(g_1, \dots, g_k)$, scegliamo uno con $\mathrm{LM}(f)$ minimo, il che è possibile grazie al buon ordine. Per il @lem:noeth-monomial-membership qualche $\mathrm{LM}(g_j)$ divide $\mathrm{LM}(f)$, diciamo $\mathrm{LM}(f) = x^\gamma \mathrm{LM}(g_j)$. Sia $c$ il rapporto tra i coefficienti direttori di $f$ e $g_j$, e poniamo $f' = f - c x^\gamma g_j$. I termini direttori si annullano, e ogni altro monomio di $f$ e di $x^\gamma g_j$ è minore di $\mathrm{LM}(f)$. Quindi $f' \in I$ è $0$ oppure ha un monomio direttore minore. In entrambi i casi $f' \in (g_1, \dots, g_k)$, e allora vi appartiene anche $f$, una contraddizione.
:::

Ora dimostriamo il @thm:noeth-dickson direttamente, come nell'@exr:noeth-dickson-induction. Allora $\mathrm{LM}(I)$ è generato da un numero finito di monomi $\mathrm{LM}(g_1), \dots, \mathrm{LM}(g_k)$ con $g_j \in I$, e la proposizione mostra che $I = (g_1, \dots, g_k)$. Questo dimostra il @cor:noeth-polynomials per un campo $F$ senza usare il @thm:noeth-hilbert-basis. Un insieme $g_1, \dots, g_k$ come nella proposizione è una *base di Gröbner* di $I$. Lo scaffale sul calcolo trova insiemi di questo tipo con l'algoritmo di Buchberger e li usa per decidere l'appartenenza a $I$.

::: check chk:noeth-dickson
1. $x^3 y^2 - x y^5$ appartiene a $(x^2 y, y^4)$? E $x^3 y^2 - x y^3$?
2. Trova i generatori minimali di $(x^4, x^2 y, x^3 y^2, y^3, x y^3)$ e il numero dei suoi monomi standard.
3. Ordina i monomi $y^3$, $x y$, $x^2$ e $x y^4$ di $F[x, y]$ in ordine lessicografico.
:::
