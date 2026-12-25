---
title: Le formule come tipi
source: content/F7-type-theory/03-curry-howard/02-cuho-correspondence.md
source_hash: "f48ea155"
translator: agent
reviewed_by: ""
---

Questa sezione mette in corrispondenza le derivazioni della deduzione naturale con i termini tipati del Capitolo 2, prima per l'implicazione, dove la corrispondenza è già completa, e dimostra che i due sistemi derivano le stesse formule. La @sec:cuho-connectives aggiunge gli altri connettivi.

## Due sistemi a confronto

Ecco le regole per l'implicazione in F2 e le regole di tipizzazione per $\lambda$ e l'applicazione nel Capitolo 2:
$$ \begin{gathered} \dfrac{\begin{matrix} [A]^{n} \\ \vdots \\ B \end{matrix}}{A \to B}\ {\to}\mathrm{I}^{n} \qquad \dfrac{A \to B \quad A}{B}\ {\to}\mathrm{E} \\[8pt] \dfrac{\Gamma, x : A \vdash M : B}{\Gamma \vdash \lambda x{:}A.M : A \to B}\ {\to}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : A \to B \quad \Gamma \vdash N : A}{\Gamma \vdash M N : B}\ {\to}\mathrm{E} \end{gathered} $$
Se cancelliamo i termini e i contesti dalle regole di tipizzazione, otteniamo le regole logiche. I termini registrano ciò che la derivazione fa. Una variabile $x$ nel contesto è un'ipotesi, e la regola var, che deriva $\Gamma \vdash x : A$ quando $x : A$ è in $\Gamma$, è la foglia $A$ di una derivazione. La regola ${\to}\mathrm{I}$ rimuove $x$ dal contesto, e la $\lambda$ la lega: questa è la scarico delle ipotesi con l'etichetta $n$. La regola ${\to}\mathrm{E}$ è il modus ponens, e l'applicazione $M N$ registra quale derivazione di $A \to B$ e quale derivazione di $A$ combina.

Il nome di una variabile espande il ruolo di un'etichetta. Due ipotesi della stessa formula con etichette diverse possono essere scaricate da regole diverse, e le variabili le tengono distinte. La formula $p \to p \to p$ ha due derivazioni che differiscono solo per le etichette: in una, la regola ${\to}\mathrm{I}^{1}$ in basso scarica la foglia $p$; nell'altra, la regola superiore ${\to}\mathrm{I}^{2}$ la scarica. Sono i termini $\lambda x{:}p.\lambda y{:}p.x$ e $\lambda x{:}p.\lambda y{:}p.y$, che sono funzioni diverse.

## Termini di prova

::: definition def:cuho-proof-term (Termine di prova)
Un [[proof-term|termine di prova]] è un termine nello stile di Church del Capitolo 2 i cui tipi sono formule, costruito dalla grammatica
$$ \begin{aligned} M ::= {} & x \mid \lambda x{:}A.M \mid M N \mid \langle M, N \rangle \mid \operatorname{fst} M \mid \operatorname{snd} M \mid \operatorname{inl}_B M \mid \operatorname{inr}_A M \\ &\mid \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \mid \operatorname{abort}_A M. \end{aligned} $$
Le regole di tipizzazione sono var, ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$ della @def:stlc-typing, le regole della @sec:stlc-rules per prodotti e somme con $A \wedge B$ scritto per $A \times B$ e $A \vee B$ per $A + B$, e una regola per $\bot$:
$$ \dfrac{\Gamma \vdash M : \bot}{\Gamma \vdash \operatorname{abort}_A M : A}\ {\bot}\mathrm{E} $$
Un termine di prova di $A$ nel contesto $\Gamma$ è un termine $M$ con $\Gamma \vdash M : A$.
:::

::: lean def:cuho-proof-term
:::

Il contesto $\Gamma$ è una lista di variabili distinte con formule, come nella @def:stlc-context. Un termine in cui compaiono solo $\lambda$ e applicazione è un termine del frammento implicazionale; il resto di questa sezione riguarda questi termini, e la @sec:cuho-connectives tratta gli altri. Poiché ogni costruttore di termini ha una regola di tipizzazione, ogni termine ha al massimo un tipo in un dato contesto, e la derivazione di $\Gamma \vdash M : A$ è determinata da $M$, come per la @prop:stlc-unique-type.

## Dalle derivazioni ai termini e viceversa

L'applicazione dalle derivazioni ai termini legge la derivazione dalla conclusione verso l'alto. Ogni ipotesi con etichetta $n$ diventa la variabile $x_n$; un'ipotesi che nessuna regola scarica mantiene la sua variabile nel contesto.

::: algorithm alg:cuho-extract (Termini di prova delle derivazioni) {lean="none: the input is a derivation in the format of another volume, which is not defined in Lean"}
Ingressi: una derivazione intuizionistica $D$ nel formato dell'@alg:pnd-check. Uscita: un termine di prova $M$ e un contesto $\Delta$ delle ipotesi aperte, con $\Delta \vdash M : A$, dove $A$ è la conclusione di $D$.

1. Se $D$ è un'ipotesi di $B$ con etichetta $n$, allora $M = x_n$. Se nessuna regola al di sotto scarica l'etichetta $n$, aggiungi $x_n : B$ a $\Delta$, a meno che non ci sia già. Se $n = 0$, oppure se $x_n$ è in $\Delta$ con un'altra formula, usa una nuova variabile $u_k$ per $B$ al posto di $x_n$, una per ogni formula.
2. Se $D$ termina con ${\to}\mathrm{I}^{n}$ con conclusione $B \to C$ e la premessa ha derivazione $D_1$, allora $M = \lambda x_n{:}B.M_1$, dove $M_1$ è il termine di $D_1$.
3. Se $D$ termina con ${\to}\mathrm{E}$ e le premesse hanno derivazioni $D_1$ di $B \to C$ e $D_2$ di $B$, allora $M = M_1 M_2$.
4. Per le altre regole, usa il costruttore di termini che la tabella nella @sec:cuho-connectives indica, nello stesso modo.
5. Se $D$ usa la RAA, l'algoritmo fallisce: la derivazione non è intuizionistica.

L'applicazione inversa va da un termine di prova $M$ con $\Delta \vdash M : A$ a una derivazione. Assegna alle variabili di $\Delta$ le etichette $1, 2, \dots$ in ordine e a ogni $\lambda$ l'etichetta libera successiva, dall'esterno verso l'interno, e inverte i passi da 1 a 4.
:::

La funzione `Extract` del pacchetto è la prima applicazione.

```go file=examples/F7/cuho/check.go region=cuho-extract
// Extract turns an intuitionistic derivation of examples/F2/nd into a proof term. The assumption with the label n
// becomes the variable xn, and each rule becomes its term former. An open assumption with the label 0, or with a
// label that an open assumption of another formula has, becomes a variable un instead, one for each formula.
// Extract also gives the context of the open assumptions.
func Extract(d *nd.Derivation) (*Term, Context, error) {
    var open Context
    var ext func(d *nd.Derivation, bound map[int]bool) (*Term, error)
    ext = func(d *nd.Derivation, bound map[int]bool) (*Term, error) {
        a := FromF2(d.Concl)
        x := func(i int) string { return fmt.Sprintf("x%d", d.Labels[i]) }
        with := func(ls ...int) map[int]bool {
            b := map[int]bool{}
            for k := range bound {
                b[k] = true
            }
            for _, l := range ls {
                b[l] = true
            }
            return b
        }
        var ms []*Term
        for k, s := range d.Sub {
            b := bound
            if d.Rule == "impI" {
                b = with(d.Labels[0])
            } else if d.Rule == "orE" && k > 0 {
                b = with(d.Labels[k-1])
            }
            m, err := ext(s, b)
            if err != nil {
                return nil, err
            }
            ms = append(ms, m)
        }
        switch d.Rule {
        case "hyp":
            if bound[d.Labels[0]] {
                return Va(x(0)), nil
            }
            for _, b := range open {
                if b.Type.String() == a.String() && (b.Name == x(0) || d.Labels[0] == 0 && b.Name[0] == 'u') {
                    return Va(b.Name), nil
                }
            }
            name := x(0)
            if _, used := open.lookup(name); used || d.Labels[0] == 0 {
                name = fmt.Sprintf("u%d", len(open)+1)
            }
            open = append(open, Binding{name, a})
            return Va(name), nil
        case "impI":
            return La(x(0), a.A, ms[0]), nil
        case "impE":
            return Ap(ms[0], ms[1]), nil
        case "andI":
            return &Term{Kind: Pair, M: ms[0], N: ms[1]}, nil
        case "andE1":
            return &Term{Kind: Fst, M: ms[0]}, nil
        case "andE2":
            return &Term{Kind: Snd, M: ms[0]}, nil
        case "orI1":
            return &Term{Kind: Inl, T: a.B, M: ms[0]}, nil
        case "orI2":
            return &Term{Kind: Inr, T: a.A, M: ms[0]}, nil
        case "orE":
            return &Term{Kind: Case, M: ms[0], X: x(0), N: ms[1], Y: x(1), P: ms[2]}, nil
        case "botE":
            return &Term{Kind: Abort, T: a, M: ms[0]}, nil
        }
        return nil, fmt.Errorf("the rule %s has no proof term: the derivation is not intuitionistic", d.Rule)
    }
    m, err := ext(d, map[int]bool{})
    if err != nil {
        return nil, nil, err
    }
    if _, err := TypeOf(open, m); err != nil {
        return nil, nil, err
    }
    return m, open, nil
}
```

La funzione `Derive` è l'applicazione inversa. `ExampleExtract` esegue entrambe le applicazioni su una derivazione del contronominale $(p \to q) \to (\neg q \to \neg p)$ nel formato di F2. La sua parte superiore è la derivazione di $\neg p$ da $p \to q$ e $\neg q$ nella @sec:pnd-or-negation, e tre regole ${\to}\mathrm{I}$ con etichette $1$, $2$, $3$ dall'alto ne scaricano le ipotesi:

```text
(impI 3 {(p → q) → (¬q → ¬p)} (impI 2 {¬q → ¬p} (impI 1 {¬p}
  (impE {⊥} (hyp 2 {¬q}) (impE {q} (hyp 3 {p → q}) (hyp 1 {p}))))))
```

Il programma stampa il termine con il suo tipo, e poi la derivazione che `Derive` costruisce dal termine:

```text
λx3:p → q.λx2:¬q.λx1:p.x2 (x3 x1) : (p → q) → ¬q → ¬p
→I 1  (p → q) → ¬q → ¬p
  →I 2  ¬q → ¬p
    →I 3  ¬p
      →E  ⊥
        [2]  ¬q
        →E  q
          [1]  p → q
          [3]  p
```

Il termine dice la dimostrazione in una riga: dato $x_3 : p \to q$, $x_2 : \neg q$ e $x_1 : p$, applica $x_3$ a $x_1$ per ottenere $q$, e $x_2$ al risultato per ottenere $\bot$. La derivazione che `Derive` costruisce è l'ingresso con le etichette numerate dal basso, e il verificatore di F2 la accetta senza ipotesi aperte.

## La corrispondenza

::: proposition prop:cuho-proof-to-term (Derivazioni e termini)
1. Se $D$ è una derivazione intuizionistica di $A$, allora l'@alg:cuho-extract fornisce un termine $M$ e un contesto $\Delta$ con $\Delta \vdash M : A$, e le formule di $\Delta$ sono le formule delle ipotesi aperte di $D$.
2. Se $\Delta \vdash M : A$, allora l'applicazione inversa fornisce una derivazione intuizionistica di $A$ le cui ipotesi aperte hanno formule in $\Delta$.
3. Le due applicazioni sono inverse l'una dell'altra, a meno dei nomi delle variabili legate e dei numeri delle etichette.
:::

::: proof
La parte 1 si dimostra per induzione su $D$; diamo i casi per l'implicazione. Se $D$ è un'ipotesi di $B$, allora $M$ è una variabile a cui $\Delta$ assegna il tipo $B$, e la regola var deriva $\Delta \vdash M : B$. Se $D$ termina con ${\to}\mathrm{I}^{n}$ con conclusione $B \to C$, la derivazione $D_1$ della premessa $C$ ha il termine $M_1$ con $\Delta_1 \vdash M_1 : C$ per ipotesi induttiva, dove $\Delta_1$ elenca le ipotesi aperte di $D_1$. Le sue ipotesi aperte con etichetta $n$ hanno la formula $B$ per la condizione imposta da ${\to}\mathrm{I}$. Quindi $\Delta_1$ è $\Delta$ con in più $x_n : B$ (o $\Delta$ stesso, se $D_1$ non ha tale ipotesi, e allora l'indebolimento, la @prop:stlc-weakening, la aggiunge). La regola ${\to}\mathrm{I}$ dà $\Delta \vdash \lambda x_n{:}B.M_1 : B \to C$. Se $D$ termina con ${\to}\mathrm{E}$, le derivazioni delle due premesse danno $\Delta_1 \vdash M_1 : B \to C$ e $\Delta_2 \vdash M_2 : B$, entrambi i contesti sono parti di $\Delta$, e l'indebolimento e ${\to}\mathrm{E}$ danno $\Delta \vdash M_1 M_2 : C$. Il passo che assegna a due ipotesi aperte di formule diverse variabili diverse mantiene $\Delta$ un contesto valido.

La parte 2 si dimostra per induzione sulla derivazione di $\Delta \vdash M : A$, e ogni regola di tipizzazione diventa la regola logica omonima. La regola var diventa una foglia con l'etichetta della variabile, e ${\to}\mathrm{E}$ diventa la regola ${\to}\mathrm{E}$. La regola ${\to}\mathrm{I}$ per $\lambda x{:}B.M_1$ diventa la regola ${\to}\mathrm{I}$ con l'etichetta di $x$, che scarica le foglie di $x$ e nessuna altra, poiché le etichette di variabili diverse sono distinte. La parte 3 vale perché ogni passo di un'applicazione annulla un passo dell'altra.
:::

::: lean prop:cuho-proof-to-term
:::

::: theorem thm:cuho-curry-howard (Corrispondenza di Curry-Howard)
Sia $\Gamma = B_1, \dots, B_k$ una lista di formule. Allora $\Gamma \vdash_{\mathrm{i}} A$ se e solo se esiste un termine di prova $M$ con $x_1 : B_1, \dots, x_k : B_k \vdash M : A$. In particolare $\vdash_{\mathrm{i}} A$ se e solo se $A$, letto come tipo, ha un termine chiuso.
:::

::: proof
Se $\Gamma \vdash_{\mathrm{i}} A$, prendiamo una derivazione intuizionistica $D$ di $A$ con ipotesi aperte in $\Gamma$. La parte 1 della @prop:cuho-proof-to-term dà $\Delta \vdash M : A$ con le formule di $\Delta$ in $\Gamma$. Sostituiamo ogni variabile di $\Delta$ della formula $B_i$ con $x_i$; due variabili della stessa formula diventano una sola, e questo mantiene il tipo di $M$. L'indebolimento aggiunge le $x_i$ che non occorrono. Viceversa, la parte 2 trasforma un termine in una derivazione intuizionistica di $A$ le cui ipotesi aperte hanno formule tra $B_1, \dots, B_k$.
:::

::: lean thm:cuho-curry-howard
:::

La corrispondenza vale per ogni connettivo: la @sec:cuho-connectives dà i casi della dimostrazione per $\wedge$, $\vee$ e $\bot$. È la **corrispondenza di Curry-Howard**: le formule sono tipi, le derivazioni intuizionistiche sono termini di prova, e le formule derivabili sono i tipi che hanno termini chiusi.

::: check chk:cuho-correspondence
1. Scrivi il termine di prova della derivazione di $p \to (q \to p)$ nel formato di F2: `(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))`.
2. Scrivi la derivazione del termine $\lambda f{:}p \to q.\lambda x{:}p.f(f x)$, oppure di' quale regola fallisce.
3. Quanti termini chiusi del tipo $p \to p \to p \to p$ non hanno redex? Quante derivazioni della formula che usano solo ${\to}\mathrm{I}$ e ipotesi?
:::
