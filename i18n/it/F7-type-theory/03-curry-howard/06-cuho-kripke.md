---
title: Modelli di Kripke
source: content/F7-type-theory/03-curry-howard/06-cuho-kripke.md
source_hash: "fe00a5d8"
translator: agent
reviewed_by: ""
---

Una ricerca di dimostrazioni mostra che una formula senza $\vee$ non ha dimostrazione. Un secondo metodo funziona per tutte le formule e riveste per la logica intuizionistica il ruolo delle tavole di verità: una formula senza dimostrazione intuizionistica è confutata da un modello finito di un nuovo genere. Questa sezione li definisce, dimostra che sono corretti e completi per la logica proposizionale intuizionistica e fornisce un programma che trova un contromodello.

## Mondi e forcing

Pensa a un mondo come a uno stato delle conoscenze, a una tappa di una ricerca. A ogni tappa alcuni fatti atomici sono stabiliti, e la ricerca può procedere verso tappe successive, in cui si conosce di più. Un fatto che è stabilito resta stabilito, ma un fatto che non è stabilito ora può esserlo più tardi, e linee di ricerca diverse possono stabilire fatti diversi.

::: definition def:cuho-kripke (Modello di Kripke)
Un **modello di Kripke** $K = (W, \leq, V)$ è un insieme non vuoto $W$ di mondi con un ordine parziale $\leq$ e una funzione $V$ che assegna a ogni mondo $w$ un insieme di variabili $V(w)$, tale che $w \leq v$ comporti $V(w) \subseteq V(v)$. Il modello è finito se $W$ è finito. Se $w \leq v$, diciamo che $v$ sta sopra $w$.
:::

::: lean def:cuho-kripke
:::

::: definition def:cuho-forcing (Forcing)
In un modello di Kripke, la relazione $w \Vdash A$, che si legge «$w$ forza $A$», è definita per induzione su $A$:

1. $w \Vdash p$ se $p \in V(w)$, e $w \Vdash \bot$ non vale mai;
2. $w \Vdash A \wedge B$ se $w \Vdash A$ e $w \Vdash B$;
3. $w \Vdash A \vee B$ se $w \Vdash A$ oppure $w \Vdash B$;
4. $w \Vdash A \to B$ se per ogni $v \geq w$ con $v \Vdash A$ vale anche $v \Vdash B$.

Scriviamo $w \nVdash A$ se $w$ non forza $A$, e $w \Vdash \Gamma$ se $w$ forza ogni formula di $\Gamma$.
:::

::: lean def:cuho-forcing
:::

Solo il punto 4 riguarda altri mondi. Traduce in termini di conoscenza il punto della BHK sull'implicazione: $A \to B$ è stabilito in $w$ quando a ogni tappa successiva in cui $A$ è stabilito lo è anche $B$. Per una negazione, $w \Vdash \neg A$ se nessun mondo sopra $w$ forza $A$: $\neg A$ è stabilito quando $A$ non può mai essere stabilito. Un modello con un solo mondo è una valutazione di F2, e in esso il forcing coincide con la verità.

::: lemma lem:cuho-persistence (Persistenza)
Se $w \Vdash A$ e $w \leq v$, allora $v \Vdash A$.
:::

::: proof
Per induzione su $A$. Per una variabile è la condizione su $V$, e per $\bot$ non c'è nulla da dimostrare. I casi $\wedge$ e $\vee$ seguono dall'ipotesi induttiva. Se $w \Vdash A \to B$ e $w \leq v$, allora ogni $u \geq v$ è anche $u \geq w$ per transitività, quindi ogni $u \geq v$ che forza $A$ forza $B$.
:::

::: lean lem:cuho-persistence
:::

## Un modello che confuta il terzo escluso

Prendi due mondi $w_0 \leq w_1$, con $V(w_0) = \emptyset$ e $V(w_1) = \{p\}$. In $w_0$ il fatto $p$ non è ancora stabilito, ma lo sarà. Allora $w_0 \nVdash p$, e $w_0 \nVdash \neg p$ poiché $w_1 \Vdash p$. Quindi $w_0 \nVdash p \vee \neg p$. Nello stesso modello nessun mondo forza $\neg p$, quindi $w_0 \Vdash \neg\neg p$; poiché $w_0 \nVdash p$, si ha $w_0 \nVdash \neg\neg p \to p$. Per la legge di Peirce, $w_0 \nVdash p \to q$ poiché $w_1 \Vdash p$ e $w_1 \nVdash q$, mentre $w_1 \Vdash p$; quindi entrambi i mondi forzano $(p \to q) \to p$, ma $w_0$ non forza $p$. La @fig:cuho-kripke disegna questo modello insieme ad altri due.

::: figure fig:cuho-kripke {fig=f7-cuho-kripke width=1.0}
Tre modelli di Kripke, disegnati con l'ordine verso l'alto. Ogni mondo mostra le proprie variabili, e le formule sotto ciascun modello non sono forzate nella radice. A sinistra: $w_0 \leq w_1$ con $p$ in $w_1$, che confuta $p \vee \neg p$, $\neg\neg p \to p$ e la legge di Peirce. Al centro: una radice $w_0$ con due mondi sopra di essa, $p$ in uno e nulla nell'altro, che confuta $\neg p \vee \neg\neg p$. La radice non forza né $\neg p$, per il mondo di sinistra, né $\neg\neg p$, per il mondo di destra. A destra: una radice con $p$ e $q$ in un mondo sopra di essa e $p$ e $r$ nell'altro, che confuta $(p \to q \vee r) \to (p \to q) \vee (p \to r)$.
:::

## Correttezza

::: proposition prop:cuho-kripke-sound (Correttezza)
Se $\Gamma \vdash_{\mathrm{i}} A$, allora in ogni modello di Kripke ogni mondo $w$ con $w \Vdash \Gamma$ forza $A$. In particolare, se qualche mondo di qualche modello non forza $A$, allora $\nvdash_{\mathrm{i}} A$.
:::

::: proof
Per induzione su una derivazione intuizionistica di $A$ le cui ipotesi aperte stanno in $\Gamma$, per tutti i $\Gamma$ e tutti i $w$ insieme. Un'ipotesi sta in $\Gamma$, quindi $w$ la forza. Le regole per $\wedge$ e ${\vee}\mathrm{I}$ seguono dai punti 2 e 3. Per ${\to}\mathrm{E}$, da $w \Vdash B \to A$ e $w \Vdash B$ segue $w \Vdash A$, con $v = w$ nel punto 4. Per ${\to}\mathrm{I}$, con conclusione $A = B \to C$, la derivazione di $C$ ha le sue ipotesi aperte in $\Gamma \cup \{B\}$; sia $v \geq w$ con $v \Vdash B$. Per la persistenza $v \Vdash \Gamma$, quindi l'ipotesi induttiva in $v$ dà $v \Vdash C$, e dunque $w \Vdash B \to C$. Per ${\vee}\mathrm{E}$, da $w \Vdash B \vee C$ segue $w \Vdash B$ oppure $w \Vdash C$, e l'ipotesi induttiva per la derivazione del ramo corrispondente, con $\Gamma \cup \{B\}$ o $\Gamma \cup \{C\}$, dà $w \Vdash A$. Per ${\bot}\mathrm{E}$, la premessa darebbe $w \Vdash \bot$, che non vale mai, quindi il caso non si presenta.
:::

::: lean prop:cuho-kripke-sound
:::

La regola RAA non è corretta per i modelli di Kripke: il modello qui sopra forza $\neg\neg p$ in $w_0$, ma non $p$. Quindi la dimostrazione si interrompe a RAA, come deve accadere.

## La ricerca di un contromodello

Il programma prova tutti i modelli piccoli. Come ordini prende gli alberi con radice $w_0$, che bastano per l'@exr:cuho-unravel, e come $V$ un insieme di mondi chiuso verso l'alto per ogni variabile.

::: algorithm alg:cuho-kripke (Ricerca di un contromodello) {lean="none: the algorithm lists all tree models with at most m worlds, and this enumeration is long to write in Lean"}
Ingressi: una formula $A$ e un numero $m$. Uscita: un modello di Kripke il cui ordine è un albero con al massimo $m$ mondi e la cui radice non forza $A$, con il minor numero possibile di mondi, oppure la risposta che non ne esiste nessuno.

1. Per $n = 1, 2, \dots, m$:
2. Per ogni albero sui mondi $w_0, \dots, w_{n-1}$, dato da un genitore $w_j$ con $j < i$ per ogni $w_i$ con $i \geq 1$:
3. Per ogni scelta di un insieme di mondi chiuso verso l'alto per ogni variabile di $A$, sia $V(w)$ l'insieme delle variabili il cui insieme contiene $w$. Se $w_0 \nVdash A$, restituisci il modello.
4. Restituisci che non esiste alcun modello.
:::

```go file=examples/F7/cuho/kripke.go region=cuho-forces
// Forces reports whether the world w forces a: a variable by Val, never ⊥, A ∧ B and A ∨ B part by part at w, and
// A → B when every world v ≥ w that forces A forces B.
func (k *Model) Forces(w int, a *Prop) bool {
    switch a.Kind {
    case Atom:
        return k.Val[w][a.Name]
    case Bot:
        return false
    case And:
        return k.Forces(w, a.A) && k.Forces(w, a.B)
    case Or:
        return k.Forces(w, a.A) || k.Forces(w, a.B)
    }
    for v := w; v < k.N; v++ {
        if k.Le[w][v] && k.Forces(v, a.A) && !k.Forces(v, a.B) {
            return false
        }
    }
    return true
}
```

```go file=examples/F7/cuho/kripke.go region=cuho-kripke
// Countermodel searches the Kripke models whose order is a tree with at most max worlds, fewest worlds first, for
// one whose root does not force a. It gives nil if there is none of that size.
func Countermodel(a *Prop, max int) *Model {
    atoms := Atoms(a)
    for n := 1; n <= max; n++ {
        parent := make([]int, n)
        var found *Model
        var trees func(w int) bool
        trees = func(w int) bool {
            if w == n {
                k := &Model{N: n, Le: tree(parent)}
                found = valuations(k, atoms, a)
                return found != nil
            }
            for p := 0; p < w; p++ {
                parent[w] = p
                if trees(w + 1) {
                    return true
                }
            }
            return false
        }
        if trees(1) {
            return found
        }
    }
    return nil
}

// valuations tries each choice of an up-closed set of worlds for each variable.
func valuations(k *Model, atoms []string, a *Prop) *Model {
    var ups []int
    for s := 0; s < 1<<k.N; s++ {
        up := true
        for w := 0; w < k.N && up; w++ {
            for v := 0; v < k.N; v++ {
                if s>>w&1 == 1 && k.Le[w][v] && s>>v&1 == 0 {
                    up = false
                }
            }
        }
        if up {
            ups = append(ups, s)
        }
    }
    choice := make([]int, len(atoms))
    var try func(i int) bool
    try = func(i int) bool {
        if i == len(atoms) {
            k.Val = make([]map[string]bool, k.N)
            for w := 0; w < k.N; w++ {
                k.Val[w] = map[string]bool{}
                for j, x := range atoms {
                    if choice[j]>>w&1 == 1 {
                        k.Val[w][x] = true
                    }
                }
            }
            return !k.Forces(0, a)
        }
        for _, s := range ups {
            choice[i] = s
            if try(i + 1) {
                return true
            }
        }
        return false
    }
    if try(0) {
        return k
    }
    return nil
}
```

Il modello stampa ogni mondo con i mondi subito sotto di lui e le sue variabili. `ExampleCountermodel` dà i tre modelli della @fig:cuho-kripke, per la legge di Peirce, per $\neg p \vee \neg\neg p$ e per $(p \to q \vee r) \to (p \to q) \vee (p \to r)$:

```text
w0 {}; w1 > w0 {p}
w0 {}; w1 > w0 {p}; w2 > w0 {}
w0 {}; w1 > w0 {p q}; w2 > w0 {p r}
```

## Completezza

::: theorem thm:cuho-kripke-complete (Completezza per i modelli di Kripke finiti)
Se $\nvdash_{\mathrm{i}} A$, allora qualche modello di Kripke finito ha un mondo che non forza $A$. Si può prendere il modello con al massimo $2^{s}$ mondi, dove $s$ è il numero di formule in $\operatorname{Sub}(A)$.
:::

::: lean thm:cuho-kripke-complete
:::

La dimostrazione costruisce un modello dalle formule di $S = \operatorname{Sub}(A)$. Usa l'indebolimento e il taglio per le derivazioni intuizionistiche: se $\Gamma \vdash_{\mathrm{i}} B$ e $\Gamma \subseteq \Delta$ allora $\Delta \vdash_{\mathrm{i}} B$, e se $\Gamma \vdash_{\mathrm{i}} B$ e $\Gamma \cup \{B\} \vdash_{\mathrm{i}} C$ allora $\Gamma \vdash_{\mathrm{i}} C$. Le dimostrazioni della @prop:pnd-weakening e della @prop:pnd-cut in F2 non usano la RAA, quindi valgono anche per $\vdash_{\mathrm{i}}$.

Chiamiamo *teoria prima* di $S$ un insieme $w \subseteq S$ che sia chiuso (se $B \in S$ e $w \vdash_{\mathrm{i}} B$, allora $B \in w$), coerente ($w \nvdash_{\mathrm{i}} \bot$) e primo (se $B \vee C \in w$, allora $B \in w$ oppure $C \in w$). Il *modello canonico* di $A$ ha come mondi le teorie prime di $S$, come ordine l'inclusione e come $V(w)$ le variabili di $w$.

::: lemma lem:cuho-prime (Estensione prima)
Sia $\Delta \subseteq S$ e $C \in S$ con $\Delta \nvdash_{\mathrm{i}} C$. Allora esiste una teoria prima $w \supseteq \Delta$ di $S$ con $w \nvdash_{\mathrm{i}} C$.
:::

::: proof
Tra gli insiemi $v$ con $\Delta \subseteq v \subseteq S$ e $v \nvdash_{\mathrm{i}} C$, di cui $\Delta$ è uno, prendiamone uno massimale, $w$; esiste, poiché $S$ è finito. È chiuso: se $w \vdash_{\mathrm{i}} B$ con $B \in S$ e $B \notin w$, allora $w \cup \{B\} \vdash_{\mathrm{i}} C$ poiché $w$ è massimale, e il taglio dà $w \vdash_{\mathrm{i}} C$, che è falso. È coerente: se $w \vdash_{\mathrm{i}} \bot$, allora $w \vdash_{\mathrm{i}} C$ per ${\bot}\mathrm{E}$. È primo: se $B \vee B' \in w$ con $B \notin w$ e $B' \notin w$, allora $w \cup \{B\} \vdash_{\mathrm{i}} C$ e $w \cup \{B'\} \vdash_{\mathrm{i}} C$ poiché $w$ è massimale, e ${\vee}\mathrm{E}$ dà $w \vdash_{\mathrm{i}} C$.
:::

::: lean lem:cuho-prime
:::

::: lemma lem:cuho-truth (Lemma della verità)
Nel modello canonico di $A$, per ogni teoria prima $w$ e ogni $B \in S$: $w \Vdash B$ se e solo se $B \in w$.
:::

::: proof
Per induzione su $B$. Per una variabile è la definizione di $V$. Per $\bot$: nessun mondo forza $\bot$, e $\bot \notin w$ poiché $w$ è coerente. Per $B \wedge C$: poiché $w$ è chiuso e $B$ e $C$ stanno in $S$, le regole ${\wedge}\mathrm{E}$ e ${\wedge}\mathrm{I}$ danno che $B \wedge C \in w$ se e solo se $B \in w$ e $C \in w$, e l'ipotesi induttiva si applica. Per $B \vee C$: se $B \vee C \in w$, allora $B \in w$ oppure $C \in w$ poiché $w$ è primo; se $B \in w$, allora $w \vdash_{\mathrm{i}} B \vee C$ per ${\vee}\mathrm{I}$, quindi $B \vee C \in w$, e analogamente per $C$.

Per $B \to C$, supponiamo prima $B \to C \in w$, e sia $v \supseteq w$ una teoria prima con $v \Vdash B$. Allora $B \in v$ per l'ipotesi induttiva, e $B \to C \in v$, quindi $v \vdash_{\mathrm{i}} C$ per ${\to}\mathrm{E}$ e $C \in v$. Per l'ipotesi induttiva, $v \Vdash C$. Quindi $w \Vdash B \to C$. Ora supponiamo $B \to C \notin w$. Poiché $w$ è chiuso, $w \nvdash_{\mathrm{i}} B \to C$, e quindi $w \cup \{B\} \nvdash_{\mathrm{i}} C$, altrimenti ${\to}\mathrm{I}$ darebbe $w \vdash_{\mathrm{i}} B \to C$. Per il @lem:cuho-prime esiste una teoria prima $v \supseteq w \cup \{B\}$ con $v \nvdash_{\mathrm{i}} C$, quindi $C \notin v$. Per l'ipotesi induttiva $v \Vdash B$ e $v \nVdash C$, e $v \geq w$. Quindi $w \nVdash B \to C$.
:::

::: lean lem:cuho-truth
:::

::: proof
Dimostriamo il @thm:cuho-kripke-complete. Il modello canonico è un modello di Kripke: l'inclusione è un ordine parziale, e $w \subseteq v$ dà $V(w) \subseteq V(v)$. Ha al massimo $2^{s}$ mondi. Se $\nvdash_{\mathrm{i}} A$, allora il @lem:cuho-prime con $\Delta = \emptyset$ e $C = A$ dà una teoria prima $w$ con $A \notin w$, e per il @lem:cuho-truth, $w \nVdash A$.
:::

La funzione `Canonical` costruisce il modello canonico di una formula senza $\vee$, per la quale ogni insieme chiuso e coerente è primo. Decide $w \vdash_{\mathrm{i}} B$ mediante la ricerca della @sec:cuho-inhabitation sulla formula $w_1 \to \cdots \to w_k \to B$, dove $w_1, \dots, w_k$ sono le formule di $w$. `ExampleCanonical` lo costruisce per $\neg\neg p \to p$, le cui sottoformule sono $\neg\neg p \to p$, $\neg\neg p$, $\neg p$, $p$ e $\bot$, e stampa se ogni mondo forza $\neg\neg p \to p$:

```text
w0 = {}  false
w1 = {¬¬p → p}  true
w2 = {¬¬p}  false
w3 = {¬¬p → p, ¬p}  true
w4 = {¬¬p → p, ¬¬p, p}  true
w0 {}; w1 > w0 {}; w2 > w0 {}; w3 > w1 {}; w4 > w1, w2 {p}
```

La @fig:cuho-canonical disegna il modello. Il mondo $w_2$ conosce $\neg\neg p$ ma non $p$, e $w_4$ sopra di esso conosce $p$; quindi $w_2$ non forza $\neg\neg p \to p$, e nemmeno $w_0$ sotto di esso. Si ritrova il contromodello a due mondi, dentro un modello più grande.

::: figure fig:cuho-canonical {fig=f7-cuho-canonical width=0.8}
Il modello canonico di $\neg\neg p \to p$. Ogni mondo è una teoria prima delle cinque sottoformule, disegnata come un riquadro con le sue formule. Una linea unisce due mondi quando quello inferiore è un sottoinsieme di quello superiore senza mondi intermedi. I mondi che non forzano $\neg\neg p \to p$, $w_0$ e $w_2$, sono contrassegnati. Solo $w_4$ contiene $p$.
:::

Il teorema fornisce un secondo metodo decisionale, che funziona per tutte le formule: per la dimostrazione del teorema, $A$ è derivabile se e solo se ogni mondo del modello canonico di $A$ forza $A$.

L'@exr:cuho-glue dimostra con i modelli anche la proprietà della disgiunzione.

::: check chk:cuho-kripke
1. Nel modello a due mondi con $p$ solo in $w_1$, quali mondi forzano $\neg p$, $\neg\neg p$ e $p \to \neg\neg p$?
2. Trova un modello che confuti $(\neg q \to \neg p) \to p \to q$, e spiega perché.
3. Perché un modello con un solo mondo non confuta mai una tautologia classica?
:::
