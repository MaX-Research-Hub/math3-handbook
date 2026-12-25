---
title: "Il sistema T di Gödel"
source: content/F7-type-theory/08-inductive-types/01-indt-system-t.md
source_hash: "525e5434"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 si è concluso con un calcolo che aggiunge i numeri naturali e un ricursore al λ-calcolo con tipi semplici (@sec:stlc-expressive). Gödel lo usò nel 1958 per interpretare l'aritmetica [@godel1958]. Il suo ricursore è il caso di ℕ nello schema della @sec:indt-recursor, con un motivo che non dipende dal numero.

::: definition def:indt-system-t (sistema T)
I tipi del **sistema T** sono $\mathbb{N}$ e $A \to B$ per tipi $A$ e $B$. I suoi termini sono i termini del λ-calcolo con tipi semplici nello stile di Church, con le costanti $0$ e $S$ e un ricursore $R_A$ per ogni tipo $A$. Le nuove regole sono
$$ \frac{}{\Gamma \vdash 0 : \mathbb{N}} \qquad \frac{\Gamma \vdash n : \mathbb{N}}{\Gamma \vdash S\,n : \mathbb{N}} \qquad \frac{\Gamma \vdash a : A \quad \Gamma \vdash g : \mathbb{N} \to A \to A \quad \Gamma \vdash n : \mathbb{N}}{\Gamma \vdash R_A\,a\,g\,n : A} $$
Le costanti $S$ e $R_A$ si scrivono sempre con tutti i loro argomenti. Oltre al passo β ci sono due passi per il ricursore:
$$ R_A\,a\,g\,0 \to a, \qquad R_A\,a\,g\,(S\,n) \to g\,n\,(R_A\,a\,g\,n). $$
Il numerale $\underline{k}$ è $S(S(\cdots(S\,0)))$ con $k$ simboli $S$.
:::

::: lean def:indt-system-t
:::

Il ricursore è la ricorsione primitiva in ogni tipo. Su un numerale si espande una volta per ogni $S$, e il risultato è $g$ applicata altrettante volte (@fig:indt-system-t). Il predecessore è $\mathit{pred} = \lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,0\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.k)\,n$, e l'addizione e la moltiplicazione sono nell'@exr:indt-add-mul. Un ricursore al tipo $\mathbb{N} \to \mathbb{N}$ definisce la funzione di Ackermann, che non è primitivamente ricorsiva, poiché la riga $m + 1$ è l'iterazione della riga $m$:
$$ \mathit{ack} = \lambda m{:}\mathbb{N}.R_{\mathbb{N} \to \mathbb{N}}\,(\lambda n{:}\mathbb{N}.S\,n)\,(\lambda k{:}\mathbb{N}.\lambda f{:}\mathbb{N} \to \mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,(f\,\underline{1})\,(\lambda j{:}\mathbb{N}.\lambda r{:}\mathbb{N}.f\,r)\,n)\,m. $$

::: figure fig:indt-system-t {fig=f7-indt-system-t width=1.0}
Il ricursore del sistema T sul numerale 3, con variabili libere $a$ e $g$. Tre passi tolgono ciascuno una $S$ dall'argomento di $R$ e aggiungono una $g$, e il quarto sostituisce $R\,a\,g\,\underline{0}$ con $a$, e dà $g\,\underline{2}\,(g\,\underline{1}\,(g\,\underline{0}\,a))$, come stampa `ExampleNormalize`.
:::

Il valutatore di `examples/F7/indt` legge questi termini, ne controlla i tipi e li riduce. Il suo passo alla radice è la definizione del calcolo:

```go file=examples/F7/indt/systemt.go region=indt-system-t
// Contract does the step at the root of m, if m is a redex, and names it.
func Contract(m *Term) (*Term, string, bool) {
    switch {
    case m.Kind == TApp && m.M.Kind == TLam: // (λx:A.b) n → b[x := n]
        return subst(m.M.Name, m.N, m.M.M), "β", true
    case m.Kind == TRec && m.K.Kind == TZero: // R a g 0 → a
        return m.M, "ι", true
    case m.Kind == TRec && m.K.Kind == TSucc: // R a g (S n) → g n (R a g n)
        n := m.K.M
        r := &Term{Kind: TRec, M: m.M, N: m.N, K: n}
        return &Term{Kind: TApp, M: &Term{Kind: TApp, M: m.N, N: n}, N: r}, "ι", true
    }
    return nil, "", false
}
```

`Step` contrae il redex alla radice se ce n'è uno, e altrimenti applica il passo all'interno, in $R_A\,a\,g\,n$ prima in $n$. `ExampleNormalize_counts` dà il tipo, il valore e i passi di ogni termine:

```text
pred 3   : N = 2     3 β   1 ι
ack 2 2  : N = 7    47 β  31 ι
ack 3 1  : N = 13  176 β 117 ι
```

In Lean il ricursore $R_A$ è `Nat.rec` con il motivo `fun _ => A`, e il kernel calcola con esso:

```lean
def predT (n : Nat) : Nat := Nat.rec (motive := fun _ => Nat) 0 (fun k _ => k) n
def ackT (m : Nat) : Nat → Nat :=
  Nat.rec (motive := fun _ => Nat → Nat) (fun n => n + 1)
    (fun _ f n => Nat.rec (motive := fun _ => Nat) (f 1) (fun _ r => f r) n) m
example : predT 3 = 2 := rfl
example : ackT 2 2 = 7 := rfl
```

## Normalizzazione

Tait introdusse il suo metodo del Capitolo 2 per questo calcolo [@tait1967]. La dimostrazione richiede un fatto nuovo, sul ricursore, e il resto della dimostrazione del @thm:stlc-tait resta invariato.

::: theorem thm:indt-system-t-sn (Normalizzazione forte del sistema T) {lean="none: the proof by reducibility for the recursor of System T is long"}
Ogni termine tipato del sistema T è fortemente normalizzante.
:::

::: proof
Prendiamo $\mathrm{Red}_{\mathbb{N}} = \mathrm{SN}$ e $\mathrm{Red}_{A \to B}$ come nella @def:stlc-reducible, e chiamiamo un termine neutro se non è un'astrazione, $0$ o $S\,n$. Un termine neutro applicato a un argomento non produce nuovi redex, poiché $R_A$ ha sempre i suoi tre argomenti, quindi CR1, CR2 e CR3 valgono con la dimostrazione della @prop:stlc-reducible-sn.

Un termine $n \in \mathrm{SN}$ ha un numero finito di ridotti, per il lemma di König, poiché il suo albero delle riduzioni è a ramificazione finita senza cammini infiniti. Sia $\ell(n)$ il massimo numero di simboli $S$ in testa a un ridotto di $n$. Se $n \to n'$ allora $\ell(n') \le \ell(n)$, e $\ell(m) < \ell(S\,m)$.

Il fatto nuovo è che $R_A\,a\,g\,n \in \mathrm{Red}_A$ per $a \in \mathrm{Red}_A$, $g \in \mathrm{Red}_{\mathbb{N} \to A \to A}$ e $n \in \mathrm{SN}$. Procediamo per induzione sulla coppia $(\ell(n), \nu(a) + \nu(g) + \nu(n))$ nell'ordine lessicografico, dove $\nu(M)$ è la lunghezza della riduzione più lunga di $M$, come nel Capitolo 2. Il termine è neutro, quindi per CR3 basta che ogni ridotto in un passo appartenga a $\mathrm{Red}_A$. Un passo interno ad $a$, $g$ o $n$ li mantiene riducibili per CR2, non aumenta $\ell(n)$ e diminuisce la somma. Se $n = 0$, il passo alla radice dà $a \in \mathrm{Red}_A$. Se $n = S\,m$, dà $g\,m\,(R_A\,a\,g\,m)$. Qui $m \in \mathrm{SN}$ e $\ell(m) < \ell(n)$, quindi $R_A\,a\,g\,m \in \mathrm{Red}_A$ per l'ipotesi induttiva, e poi $g\,m\,(R_A\,a\,g\,m) \in \mathrm{Red}_A$ per la definizione di $\mathrm{Red}$ sulle frecce. Questo caso richiede la prima componente, poiché $\nu(m) = \nu(S\,m)$.

La dimostrazione del @thm:stlc-tait mostra allora $M[\vec{x} := \vec{N}] \in \mathrm{Red}_A$ per $M : A$ tipato e $\vec{N}$ riducibili, con i nuovi casi $0$, $S\,n$ e $R_A\,a\,g\,n$ dati dal fatto qui sopra e da $0, S\,n \in \mathrm{SN}$ per $n \in \mathrm{SN}$. Poi CR1 con $\vec{N} = \vec{x}$ dà il teorema.
:::

Lo stesso ragionamento è nell'@exr:stlc-tait1967. La dimostrazione usa l'induzione su formule che parlano degli insiemi $\mathrm{Red}_A$, uno per ogni tipo, e nell'aritmetica del primo ordine nessuna singola induzione copre tutti i tipi. Le funzioni definite dal sistema T corrispondono a questo costo.

::: theorem thm:indt-system-t-pa (Gödel) {lean="none: the statement needs Peano arithmetic and provable totality, which are not defined in Lean"}
Una funzione $f : \mathbb{N}^k \to \mathbb{N}$ è definita da un termine chiuso del sistema T di tipo $\mathbb{N} \to \cdots \to \mathbb{N} \to \mathbb{N}$ se e solo se è dimostrabilmente totale nell'aritmetica di Peano, cioè se esiste una formula $\Sigma_1$ $\varphi(\vec{x}, y)$ che definisce il suo grafo, tale che l'aritmetica di Peano dimostra $\forall \vec{x}\,\exists y\,\varphi(\vec{x}, y)$.
:::

Il teorema è enunciato senza dimostrazione [@godel1958; @girard1989]. Una direzione è l'interpretazione «Dialectica» di Gödel, che trasforma una dimostrazione di $\forall \vec{x}\,\exists y\,\varphi$ in un termine che calcola $y$. L'altra formalizza la normalizzazione di ogni termine separatamente. La funzione che valuta ogni termine chiuso di tipo $\mathbb{N} \to \mathbb{N}$ sul proprio indice è totale ma nessun termine la definisce, per l'argomento diagonale della @sec:stlc-expressive. Quindi l'aritmetica di Peano non la dimostra totale. Il Capitolo 6 ha trovato lo stesso schema per il Sistema F e l'aritmetica del secondo ordine.
