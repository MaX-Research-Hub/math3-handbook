---
title: Deduzione naturale e sequenti
source: content/F7-type-theory/04-cut-elimination/03-cutel-translation.md
source_hash: "4324b4cb"
translator: agent
reviewed_by: ""
---

Questa sezione traduce i termini di prova del Capitolo 3, cioè le derivazioni della deduzione naturale, in derivazioni di LJ + Cut, e viceversa, e mostra da dove vengono i tagli.

In tutto il seguito, $\Gamma = A_1, \ldots, A_n$ e $g$ è un contesto $x_1 : A_1, \ldots, x_n : A_n$ di variabili distinte, quindi i termini di prova $M$ con $g \vdash M : C$ sono le derivazioni di $C$ dalle ipotesi $\Gamma$ (@thm:cuho-curry-howard).

## Dai termini ai sequenti

Un'introduzione diventa la regola destra per il proprio connettivo. Un'eliminazione $E[N]$ con parte principale $N$ di tipo $A$ (nella notazione della @sec:cuho-normalization) diventa la regola sinistra per $A$. Se $N$ è una variabile $y$, allora $A$ si trova già sul lato sinistro e la regola sinistra agisce su di essa. Altrimenti la derivazione di $N$ dà $\Gamma \Rightarrow A$, e un taglio su $A$ pone $A$ a sinistra.

::: theorem thm:cutel-translation (Deduzione naturale e LJ)
1. Se $g \vdash M : C$, allora $\Gamma \Rightarrow C$ ha una derivazione in LJ + Cut con un taglio per ogni eliminazione di $M$ la cui parte principale non è una variabile.
2. Se $\Gamma \Rightarrow C$ ha una derivazione in LJ + Cut, allora $g \vdash M : C$ per un termine di prova $M$, e se la derivazione non ha tagli, $M$ è normale.

Quindi $\Gamma \Rightarrow C$ è derivabile in LJ + Cut se e solo se $C$ ha una derivazione intuizionistica da $\Gamma$.
:::

::: proof
Parte 1, per induzione su $M$. Una variabile di tipo $C$ dà $\Gamma \Rightarrow C$ con $C$ in $\Gamma$, che il @lem:cutel-identity deriva. Se $M = \lambda x{:}A.N$, l'ipotesi induttiva dà $\Gamma, A \Rightarrow B$ da $N$, e $\mathrm{R}{\to}$ dà $\Gamma \Rightarrow A \to B$. Per le coppie e le iniezioni si procede allo stesso modo, con $\mathrm{R}{\wedge}$, $\mathrm{R}{\vee}_1$ e $\mathrm{R}{\vee}_2$.

Sia $M = E[N]$ un'eliminazione la cui parte principale $N$ è una variabile $y : A$, quindi $\Gamma = \Gamma', A$. Se $M = y P$ con $A = B \to C$, l'ipotesi induttiva dà $\Gamma \Rightarrow B$ da $P$, il @lem:cutel-identity dà $\Gamma', C \Rightarrow C$, e $\mathrm{L}{\to}$ dà $\Gamma \Rightarrow C$. Se $M = \operatorname{fst} y$ con $A = C \wedge B$, allora $\mathrm{L}{\wedge}$ sull'identità $\Gamma', C, B \Rightarrow C$ dà $\Gamma \Rightarrow C$, e per $\operatorname{snd} y$ è lo stesso. Se $M = \operatorname{abort}_C y$, allora $A = \bot$ e $\mathrm{L}{\bot}$ dà $\Gamma \Rightarrow C$. Se $M = \operatorname{case} y \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} z \Rightarrow N_2$ con $A = B_1 \vee B_2$, l'ipotesi induttiva dà $\Gamma, B_1 \Rightarrow C$ e $\Gamma, B_2 \Rightarrow C$; allora $\mathrm{L}{\vee}$ dà $\Gamma, A \Rightarrow C$, con due copie di $A$, e la contrazione (@thm:cutel-admissible) dà $\Gamma \Rightarrow C$.

Se la parte principale $N$ non è una variabile, l'ipotesi induttiva dà $\Gamma \Rightarrow A$ da $N$. La costruzione del paragrafo precedente, con una nuova copia di $A$ al posto di $y$, dà $\Gamma, A \Rightarrow C$; le derivazioni che essa prende dalle altre parti di $M$ ottengono la $A$ in più per indebolimento (@lem:cutel-weaken). Un taglio su $A$ dà $\Gamma \Rightarrow C$. Questo è l'unico punto in cui si introduce un taglio. La dimostrazione usa contrazione e indebolimento, che il @thm:cutel-admissible e il @lem:cutel-weaken garantiscono per LJ. Le stesse dimostrazioni funzionano in LJ con la regola del taglio, poiché la regola del taglio ha lo stesso contesto nelle premesse e nella conclusione.

Parte 2, per induzione sulla derivazione, con un termine per ogni regola. $\mathrm{Ax}$ dà una variabile di $g$ del tipo $p$, e $\mathrm{L}{\bot}$ dà $\operatorname{abort}_C y$ per una variabile $y : \bot$. Le regole destre danno le introduzioni. Per le regole sinistre, sia $y : A$ una variabile di $g$ per la formula principale, e $g'$ il contesto $g$ senza di essa. Se la premessa di $\mathrm{L}{\wedge}$, con $A = B \wedge D$, ha il termine $N$ in $g', x_1 : B, x_2 : D$, prendiamo $N[x_1 := \operatorname{fst} y][x_2 := \operatorname{snd} y]$. Se le premesse di $\mathrm{L}{\vee}$ hanno i termini $N_1$ e $N_2$, prendiamo $\operatorname{case} y \operatorname{of} \operatorname{inl} x_1 \Rightarrow N_1 \mid \operatorname{inr} x_2 \Rightarrow N_2$. Se le premesse di $\mathrm{L}{\to}$, con $A = B \to D$, hanno i termini $S$ in $g$ e $N$ in $g', x : D$, prendiamo $N[x := y S]$. Un taglio su $D$ le cui premesse hanno i termini $N$ in $g$ e $P$ in $g, x : D$ dà $(\lambda x{:}D.P) N$. Ogni termine ha tipo $C$ per le regole di tipizzazione del Capitolo 3 e il lemma di sostituzione (@prop:stlc-substitution).

Se la derivazione non ha tagli, ogni eliminazione che questa costruzione produce è $\operatorname{fst} y$, $\operatorname{snd} y$, $y S$, un case su $y$ o un abort di $y$, con una variabile $y$ come parte principale. Le sostituzioni pongono solo termini $\operatorname{fst} y$, $\operatorname{snd} y$ e $y S$ al posto delle variabili. Quindi la parte principale di ogni eliminazione di $M$ è una variabile o un'eliminazione del primo tipo, mai un'introduzione, un case o un abort, e $M$ non ha deviazioni (@def:cuho-detour).

L'ultima frase del teorema segue dalle parti 1 e 2 e dal @thm:cuho-curry-howard.
:::

::: lean thm:cutel-translation
:::

La prima parte è la funzione `FromTerm`, che controlla il tipo del termine e chiama `fromTerm`. La funzione ausiliaria `left` di `fromTerm` costruisce la regola sinistra per un'eliminazione, come nella dimostrazione. Quando la parte principale non è una variabile, viene prima un taglio sul suo tipo, che `left` aggiunge per indebolimento alle derivazioni delle altre parti:

```go file=examples/F7/seq/translate.go region=cutel-from-nd
// fromTerm is FromTerm for a term that has a type in g, and so has each of its parts.
func fromTerm(g cuho.Context, m *cuho.Term) *Deriv {
    gamma := make([]*P, len(g))
    for i, b := range g {
        gamma[i] = b.Type
    }
    c, _ := cuho.TypeOf(g, m)
    ext := func(x string, a *P) cuho.Context {
        return append(append(cuho.Context{}, g...), cuho.Binding{Name: x, Type: a})
    }
    switch m.Kind {
    case cuho.Var:
        return Id(without(gamma, c), c)
    case cuho.Lam:
        return mk(gamma, c, RImp, nil, fromTerm(ext(m.X, m.T), m.M))
    case cuho.Pair:
        return mk(gamma, c, RAnd, nil, fromTerm(g, m.M), fromTerm(g, m.N))
    case cuho.Inl:
        return mk(gamma, c, ROr1, nil, fromTerm(g, m.M))
    case cuho.Inr:
        return mk(gamma, c, ROr2, nil, fromTerm(g, m.M))
    }
    // an elimination: the left rule for its major premise, of type a. If the major premise is a variable, a is in Γ
    // and the left rule acts on it. Otherwise a cut on a comes first, whose right premise Γ, a ⇒ C ends with the
    // left rule.
    a, _ := cuho.TypeOf(g, m.M)
    if m.M.Kind == cuho.Var {
        return left(g, gamma, m, a, c, false)
    }
    return mk(gamma, c, Cut, a, fromTerm(g, m.M), left(g, with(gamma, a), m, a, c, true))
}
```

La seconda parte è la funzione `ToTerm` del file `translate.go`, che segue la dimostrazione regola per regola e nomina le nuove variabili $x_1$, $x_2$, ... nell'ordine in cui le incontra.

## Un taglio è una deviazione

Prendi il termine $\lambda x{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x, \operatorname{fst} x \rangle$ della @fig:cuho-detour. La sua eliminazione $\operatorname{fst}$ ha la coppia come parte principale, quindi la traduzione produce un taglio, sul tipo $q \wedge p$ della coppia. Il comando `seq -cut` traduce un termine chiuso e stampa la derivazione:

```text
R→   ⇒ p ∧ q → q
  Cut  p ∧ q ⇒ q   cut formula q ∧ p
    R∧   p ∧ q ⇒ q ∧ p
      L∧   p ∧ q ⇒ q
        Ax   p, q ⇒ q
      L∧   p ∧ q ⇒ p
        Ax   p, q ⇒ p
    L∧   p ∧ q, q ∧ p ⇒ q
      Ax   p ∧ q, q, p ⇒ q
rules 9, cuts 1
```

La premessa sinistra del taglio termina con $\mathrm{R}{\wedge}$, l'introduzione di $q \wedge p$, e la premessa destra termina con $\mathrm{L}{\wedge}$ che agisce su $q \wedge p$, l'eliminazione. In generale, una deviazione del primo tipo (@def:cuho-detour) è un'eliminazione la cui parte principale è un'introduzione dello stesso connettivo. Perciò il suo taglio ha una premessa sinistra che termina con la regola destra per la formula di taglio e una premessa destra che termina con la regola sinistra per essa. La @sec:cutel-hauptsatz chiama un tale taglio *principale*, e lo elimina con tagli sulle parti della formula di taglio, come un passo di riduzione elimina la deviazione.

Non ogni taglio è una deviazione. Il termine $\lambda x{:}(p \to q) \wedge (p \to r).\lambda y{:}p.\langle \operatorname{fst} x\, y, \operatorname{snd} x\, y \rangle$ è normale, ma le sue due applicazioni hanno parti principali $\operatorname{fst} x$ e $\operatorname{snd} x$, che non sono variabili. Il comando `seq -cut` produce una derivazione di $21$ regole con due tagli, su $p \to q$ e su $p \to r$. Le loro premesse sinistre terminano con $\mathrm{L}{\wedge}$, non con una regola destra. Rimuoverle dà una derivazione di $11$ regole il cui termine è lo stesso termine in forma normale. Le regole sinistre del calcolo dei sequenti possono agire solo su formule del lato sinistro, mentre un'eliminazione della deduzione naturale può agire sulla conclusione di un'altra eliminazione. I tagli della traduzione compensano questa differenza.

::: check chk:cutel-translation
1. Quanti tagli produce la traduzione per il termine $\lambda x{:}p \to q.\lambda y{:}q \to r.\lambda z{:}p.y (x z)$? Perché?
2. Quale termine dà la parte 2 del @thm:cutel-translation per la derivazione di $p \wedge q \Rightarrow q \wedge p$ della @sec:cutel-sequents, con $x_1 : p \wedge q$?
3. Una derivazione termina con un taglio su $p \to p$ le cui premesse derivano $\Rightarrow p \to p$ e $p \to p \Rightarrow p \to p$. Quale redex dà la parte 2 per essa?
:::
