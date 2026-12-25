---
title: Abitabilità
source: content/F7-type-theory/03-curry-howard/05-cuho-inhabitation.md
source_hash: "3fa7b328"
translator: agent
reviewed_by: ""
---

Questa sezione cerca, per un dato tipo, un termine chiuso oppure una dimostrazione che non ne esistono. Per le formule senza $\vee$ una ricerca tra i termini in forma normale risponde alla domanda, e l'albero di ricerca che fallisce spiega perché una formula come la legge di Peirce non ha dimostrazione.

## Il problema

Un tipo $A$ è *abitato* se esiste un termine chiuso $M$ con $\vdash M : A$; in tal caso $M$ è un abitante di $A$. Il **problema dell'abitabilità** chiede, per un dato tipo, se sia abitato. Per la corrispondenza è il problema di decidere $\vdash_{\mathrm{i}} A$, il problema di dimostrabilità della logica intuizionistica.

Per il @thm:cuho-normalization, se $A$ è abitato allora ha un abitante normale, quindi la ricerca può considerare solo termini in forma normale. Inoltre per il @thm:cuho-subformula, tutti i tipi in un abitante normale di $A$ sono sottoformule di $A$, quindi la ricerca incontra solo le formule, in numero finito, di $\operatorname{Sub}(A)$. In questa sezione le formule non hanno $\vee$; la @sec:cuho-kripke tratta tutte le formule.

## Obiettivi e ricerca

La ricerca lavora sugli obiettivi. Un *obiettivo* $\Gamma \vdash A$ è un insieme $\Gamma$ di formule e una formula $A$, e chiede un termine di $A$ in un contesto con una variabile per ogni formula di $\Gamma$. Conta solo l'insieme delle formule: due variabili della stessa formula possono essere usate negli stessi posti.

La forma di un termine in forma normale (@lem:cuho-normal-shape) dice come si può soddisfare un obiettivo. Se $A = B \to C$, come termine si può prendere $\lambda x{:}B.N$, e l'obiettivo diventa $\Gamma, B \vdash C$. Se $A = B \wedge C$, come termine si può prendere una coppia, e ci sono due obiettivi $\Gamma \vdash B$ e $\Gamma \vdash C$. Se $A$ è una variabile o $\bot$, il termine è una spina $x\,E_1 \cdots E_k$, oppure l'abort di una spina di $\bot$. La testa $x$ ha un tipo $H$ in $\Gamma$, e le eliminazioni $E_1, \dots, E_k$ seguono un *cammino* in $H$. Davanti a un'implicazione $D \to D'$ il cammino va a $D'$ e chiede un argomento di $D$, e davanti a una congiunzione $D \wedge D'$ va a $D$ con $\operatorname{fst}$ o a $D'$ con $\operatorname{snd}$. Il cammino deve terminare in $A$ stesso, o in $\bot$ se $A$ non è $\bot$. Gli argomenti diventano nuovi obiettivi con lo stesso $\Gamma$.

Che come termine «si possa prendere» una $\lambda$ o una coppia quando $A$ è un'implicazione o una congiunzione è un'affermazione da dimostrare, dato che un termine in forma normale di $B \to C$ può anche essere una spina. La dimostrazione del @thm:cuho-inhabitation-decidable più avanti mostra che non si perde nulla.

::: algorithm alg:cuho-inhabit (Ricerca di un abitante)
Ingressi: una formula $A$ senza $\vee$. Uscita: un termine chiuso in forma normale di $A$, oppure la risposta che non ne esiste, e l'albero di ricerca.

1. Cerca l'obiettivo $\vdash A$ con la lista degli obiettivi soprastanti vuota. Per cercare un obiettivo $\Gamma \vdash A$:
2. Se l'obiettivo è nella lista degli obiettivi soprastanti, fallisci.
3. Se $A = B \to C$, cerca $\Gamma, B \vdash C$ con una nuova variabile $x$ per $B$; se dà $N$, restituisci $\lambda x{:}B.N$.
4. Se $A = B \wedge C$, cerca $\Gamma \vdash B$ e $\Gamma \vdash C$; se danno $N_1$ e $N_2$, restituisci $\langle N_1, N_2 \rangle$.
5. Se $A$ è una variabile o $\bot$, prendi ogni variabile $x$ di $\Gamma$, partendo dall'ultima, e ogni cammino nel suo tipo che termina in $A$, o in $\bot$ quando $A \neq \bot$. Per ciascuna di queste coppie, cerca gli obiettivi $\Gamma \vdash D$ degli argomenti del cammino. Se tutti danno termini, restituisci la spina, con un abort attorno se il cammino termina in $\bot \neq A$.
6. Se nessun caso dà un termine, fallisci.

Nei passi da 3 a 5, l'obiettivo $\Gamma \vdash A$ si aggiunge alla lista degli obiettivi soprastanti per le ricerche che fa partire.
:::

::: lean alg:cuho-inhabit
:::

```go file=examples/F7/cuho/inhabit.go region=cuho-inhabit
// Inhabit searches for a closed term of the type a, a formula built with →, ∧ and ⊥. It gives the term, or nil if
// there is none, and the search tree. A goal Γ ⊢ A → B becomes Γ, x : A ⊢ B, and Γ ⊢ A ∧ B becomes two goals. For
// a goal Γ ⊢ p with p a variable or ⊥, each y : H of Γ is tried with each way of eliminating H down to p, or down
// to ⊥ followed by abort, the latest y first, and the arguments become goals in the same Γ. A goal that is already
// on the path from the root fails.
func Inhabit(a *Prop) (*Term, *Node, error) {
    for _, b := range Subformulas(a) {
        if b.Kind == Or {
            return nil, nil, fmt.Errorf("the search is for formulas without ∨")
        }
    }
    onPath := map[string]bool{}
    var search func(g Context, a *Prop) (*Term, *Node)
    search = func(g Context, a *Prop) (*Term, *Node) {
        k := key(g, a)
        n := &Node{Goal: k}
        if onPath[k] {
            n.Note = "repeats a goal above: fail"
            return nil, n
        }
        onPath[k] = true
        defer delete(onPath, k)
        switch a.Kind {
        case Imp:
            x := fmt.Sprintf("x%d", len(g)+1)
            m, kid := search(g.extend(x, a.A), a.B)
            n.Kids = []*Node{kid}
            if m == nil {
                n.Note = "λ" + x + ": fail"
                return nil, n
            }
            n.Note = "λ" + x
            return La(x, a.A, m), n
        case And:
            m1, k1 := search(g, a.A)
            n.Kids = []*Node{k1}
            if m1 == nil {
                n.Note = "pair: fail"
                return nil, n
            }
            m2, k2 := search(g, a.B)
            n.Kids = append(n.Kids, k2)
            if m2 == nil {
                n.Note = "pair: fail"
                return nil, n
            }
            n.Note = "pair"
            return &Term{Kind: Pair, M: m1, N: m2}, n
        }
        var tried []string
        for i := len(g) - 1; i >= 0; i-- {
            b := g[i]
            for _, q := range paths(b.Type) {
                abort := false
                switch {
                case Equal(q.target, a):
                case q.target.Kind == Bot && a.Kind != Bot:
                    abort = true
                default:
                    continue
                }
                m := Va(b.Name)
                ok := true
                for _, s := range q.steps {
                    switch s.kind {
                    case "fst":
                        m = &Term{Kind: Fst, M: m}
                    case "snd":
                        m = &Term{Kind: Snd, M: m}
                    default:
                        arg, kid := search(g, s.arg)
                        n.Kids = append(n.Kids, kid)
                        if arg == nil {
                            ok = false
                        } else {
                            m = Ap(m, arg)
                        }
                    }
                    if !ok {
                        break
                    }
                }
                if abort {
                    m = &Term{Kind: Abort, T: a, M: m}
                }
                tried = append(tried, b.Name)
                if ok {
                    n.Note = "try " + strings.Join(tried, ", then ") + ": " + m.String()
                    return m, n
                }
            }
        }
        if len(tried) == 0 {
            n.Note = "no hypothesis ends in " + a.String() + ": fail"
        } else {
            n.Note = "try " + strings.Join(tried, ", then ") + ": fail"
        }
        return nil, n
    }
    m, root := search(nil, a)
    return m, root, nil
}
```

`ExampleInhabit` stampa l'albero di ricerca del sillogismo, con l'obiettivo e la nota di ogni nodo:

```text
⊢ (p → q) → (q → r) → p → r   λx1
  p → q ⊢ (q → r) → p → r   λx2
    p → q, q → r ⊢ p → r   λx3
      p, p → q, q → r ⊢ r   try x2: x2 (x1 x3)
        p, p → q, q → r ⊢ q   try x1: x1 x3
          p, p → q, q → r ⊢ p   try x3: x3
term: λx1:p → q.λx2:q → r.λx3:p.x2 (x1 x3)
```

I primi tre passi introducono delle $\lambda$ finché l'obiettivo è la variabile $r$. Poi l'unica formula che termina in $r$ è $q \to r$, quindi il termine è $x_2$ applicato a un argomento di $q$, e lo stesso ragionamento dà $x_1 x_3$ per $q$. È il termine disegnato nella @fig:cuho-opening.

## La legge di Peirce

F2 ha dimostrato con una tavola di tre valori di verità che la legge di Peirce $((p \to q) \to p) \to p$ non ha una derivazione intuizionistica (@prop:psc-peirce-not-intuitionistic). L'albero di ricerca mostra perché:

```text
⊢ ((p → q) → p) → p   λx1: fail
  (p → q) → p ⊢ p   try x1: fail
    (p → q) → p ⊢ p → q   λx2: fail
      (p → q) → p, p ⊢ q   no hypothesis ends in q: fail
```

La @fig:cuho-search disegna questo albero accanto all'albero del sillogismo.

::: figure fig:cuho-search {fig=f7-cuho-search width=1.0}
Due alberi di ricerca dell'@alg:cuho-inhabit, con la radice in alto. Ogni nodo è un obiettivo $\Gamma \vdash A$, e ogni arco è marcato con ciò che la ricerca fa: una $\lambda$ per un'implicazione, oppure la variabile in testa a una spina. A sinistra: il sillogismo $(p \to q) \to (q \to r) \to p \to r$, dove ogni obiettivo è soddisfatto e il termine $\lambda x_1.\lambda x_2.\lambda x_3.x_2(x_1 x_3)$ si legge dagli archi. A destra: la legge di Peirce $((p \to q) \to p) \to p$, dove l'obiettivo foglia $(p \to q) \to p, p \vdash q$ fallisce, poiché nessuna ipotesi termina in $q$, e il fallimento risale alla radice.
:::

::: proposition prop:cuho-peirce (La legge di Peirce non è abitata)
Il tipo $((p \to q) \to p) \to p$ non ha termini chiusi. Quindi $\nvdash_{\mathrm{i}} ((p \to q) \to p) \to p$.
:::

::: proof
Supponiamo che ne abbia uno. Per il @thm:cuho-normalization ha un termine chiuso in forma normale $N$, e per il @lem:cuho-normal-shape $N$ è un'introduzione, dato che un termine chiuso non è una spina, un abort né un case. Quindi $N = \lambda x{:}(p \to q) \to p.N_1$ con $x : (p \to q) \to p \vdash N_1 : p$. Il termine $N_1$ non è un'introduzione, poiché $p$ è una variabile, e non è un case, poiché non c'è $\vee$. Una spina in questo contesto ha testa $x$, e il suo tipo è $(p \to q) \to p$ oppure $p$; nessuna termina in $\bot$, quindi $N_1$ non è un abort, e $N_1 = x\,M$ con $x : (p \to q) \to p \vdash M : p \to q$. Una spina in questo contesto non ha tipo $p \to q$, e $M$ non è un abort, poiché nessun tipo di spina termina in $\bot$, né un case, poiché non c'è $\vee$. Quindi $M$ è un'introduzione, $M = \lambda y{:}p.M_1$ con $x : (p \to q) \to p, y : p \vdash M_1 : q$. Ora $M_1$ non è un'introduzione, poiché $q$ è una variabile. Non è nemmeno una spina né un abort di una spina. I tipi delle spine con testa $x$ o $y$ sono $(p \to q) \to p$, $p$ e $p$, e nessuno di essi è $q$ o $\bot$: contraddizione.
:::

::: lean prop:cuho-peirce
:::

## Decidibilità

::: theorem thm:cuho-inhabitation-decidable (L'abitabilità è decidibile) {lean="none: the proof that the search stops and is complete needs the subformula property and a long count of the goals"}
Per ogni formula $A$ senza $\vee$, l'@alg:cuho-inhabit si ferma, e restituisce un termine chiuso di $A$ se e solo se $A$ è abitata. Quindi la dimostrabilità delle formule senza $\vee$ nella logica proposizionale intuizionistica è decidibile.
:::

::: proof
La ricerca si ferma. Ogni obiettivo $\Gamma \vdash B$ nell'albero ha $B$ e le formule di $\Gamma$ in $\operatorname{Sub}(A)$. Questo vale alla radice, e i passi da 3 a 5 formano obiettivi solo a partire da parti di $B$ e delle formule di $\Gamma$. Lungo un ramo l'insieme $\Gamma$ cresce soltanto, poiché il passo 3 aggiunge una formula e i passi 4 e 5 mantengono $\Gamma$. Quindi cambia al massimo $s$ volte, dove $s$ è il numero di formule in $\operatorname{Sub}(A)$. Finché $\Gamma$ resta lo stesso, gli obiettivi sul ramo sono diversi tra loro, per il passo 2, quindi ce ne sono al massimo $s$. Quindi ogni ramo ha al massimo $s(s + 1)$ nodi, e ogni nodo ha un numero finito di figli. Quindi l'albero è finito.

La ricerca è corretta: ogni passo restituisce un termine dell'obiettivo per le regole di tipizzazione, quindi un termine restituito dalla ricerca è un termine chiuso di $A$.

La ricerca è completa. Chiamiamo *albero di ricerca* per un obiettivo un albero finito di obiettivi che segue i passi da 3 a 5 e riesce in ogni nodo, senza il controllo del passo 2. Mostriamo tre cose.

(a) Se $\Gamma \vdash N : B$ con $N$ normale, allora l'obiettivo $\Gamma \vdash B$ ha un albero di ricerca. La difficoltà sta in un termine in forma normale di un'implicazione o di una congiunzione che sia una spina, perché il passo 5 forma spine solo per variabili e $\bot$. Mostriamo prima un'affermazione. Se una formula $H$ di $\Gamma$ ha un cammino verso $B$ i cui obiettivi per gli argomenti hanno alberi di ricerca, allora $\Gamma \vdash B$ ha un albero di ricerca. Se inoltre il cammino termina in $\bot$, lo ha anche $\Gamma \vdash C$ per ogni $C$. La dimostrazione è per induzione su $B$, oppure su $C$. Se $B$ è una variabile o $\bot$, il passo 5 usa il cammino. Se $B = D \to D'$, il passo 3 dà l'obiettivo $\Gamma, D \vdash D'$. Il cammino esteso con un argomento di $D$ va da $H$ a $D'$. L'obiettivo $\Gamma, D \vdash D$ del nuovo argomento ha un albero di ricerca per l'affermazione applicata alla formula più corta $D$ con il cammino vuoto da $D$. I vecchi obiettivi per gli argomenti hanno gli stessi alberi con $D$ aggiunto a ogni contesto. L'affermazione per $D'$ dà quindi un albero. Se $B = D \wedge D'$, il passo 4 e i cammini estesi con $\operatorname{fst}$ e $\operatorname{snd}$ lo danno nello stesso modo, e il caso di $C$ è lo stesso. Con questa affermazione, (a) segue per induzione su $N$, usando le forme del @lem:cuho-normal-shape senza il case.

(b) Se un obiettivo ha un albero di ricerca, ne ha uno in cui nessun obiettivo si ripete su un ramo. Se un obiettivo $G$ compare in un nodo $u$ e di nuovo in un nodo $v$ sotto $u$, mettiamo il sottoalbero in $v$ al posto del sottoalbero in $u$. È un albero di ricerca per $G$ nel posto di $u$, poiché un albero di ricerca dipende solo dagli obiettivi, e l'albero ha meno nodi. Ripeti finché nessun obiettivo si ripete.

(c) Supponiamo che un obiettivo $G$ abbia un albero di ricerca in cui nessun obiettivo si ripete su un ramo e nessun obiettivo è in una lista $L$. Allora la ricerca di $G$ con la lista $L$ degli obiettivi soprastanti restituisce un termine. Procediamo per induzione sull'altezza dell'albero. La radice dell'albero usa uno dei casi dei passi da 3 a 5 con alcuni sottoobiettivi, e ogni sottoobiettivo ha un sottoalbero con la stessa proprietà per la lista $L$ con l'aggiunta di $G$. La ricerca prova i casi in qualche ordine. Se raggiunge il caso che l'albero usa, cerca gli stessi sottoobiettivi con la stessa lista, e per l'ipotesi induttiva tutti restituiscono termini. Quindi la ricerca restituisce un termine, in quel caso o in uno precedente.

Se $A$ è abitata, allora ha un termine chiuso in forma normale per il @thm:cuho-normalization, l'obiettivo $\vdash A$ ha un albero di ricerca per (a), e uno senza obiettivi ripetuti per (b). Per (c) con la lista vuota, la ricerca restituisce un termine.
:::

Un ramo è corto, ma l'albero può essere largo: un nodo può provare molte variabili e cammini, ciascuno con il proprio sottoalbero, e il tempo della ricerca può crescere esponenzialmente con $A$. Statman ha dimostrato che nessun metodo fa molto meglio, a meno che una nota domanda aperta della teoria della complessità non abbia una risposta inattesa.

::: theorem thm:cuho-statman (Statman) {lean="none: the proof of PSPACE-hardness needs a reduction from quantified Boolean formulas and a model of PSPACE, which Mathlib does not have"}
Il problema dell'abitabilità per il λ-calcolo con tipi semplici con la sola $\to$, e quindi il problema di dimostrabilità del frammento implicazionale della logica proposizionale intuizionistica, è PSPACE-completo [@statman1979].
:::

PSPACE è la classe dei problemi che una macchina può decidere con una quantità di memoria limitata da un polinomio nella dimensione dell'ingresso. La ricerca dell'@alg:cuho-inhabit sta in questa classe se mantiene solo il ramo corrente, di al massimo $s(s + 1)$ obiettivi, e dimentica ogni sottoalbero quando ha finito di esplorarlo. Non dimostriamo il limite inferiore; l'@exr:cuho-statman1979 dà una riduzione più semplice.

::: check chk:cuho-inhabitation
1. Esegui la ricerca a mano su $(p \to q \to r) \to q \to p \to r$ e da' il termine.
2. In quali formule terminano i cammini di $p \wedge (q \to r)$, e quali argomenti chiede ogni cammino?
3. Perché l'obiettivo $(p \to q) \to p, p \vdash q$ fallisce nell'albero della legge di Peirce?
:::
