---
title: "Il teorema di Girard"
source: content/F7-type-theory/06-girard-normalization/04-girsn-girard.md
source_hash: "d2accde5"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che ogni termine tipato appartiene all'interpretazione del suo tipo e deduce la normalizzazione forte. La dimostrazione segue i passi da 2 a 4 della @sec:stlc-tait, con un caso per ogni regola di $\forall$.

## Adeguatezza

Il caso di ${\to}\mathrm{I}$ richiede per i candidati il lemma sulle astrazioni del Capitolo 2.

::: lemma lem:girsn-abstraction (Astrazioni in una freccia)
Siano $R$ e $S$ candidati. Se $P[x := N] \in S$ per ogni $N \in R$, allora $\lambda x.P \in R \to S$.
:::

::: proof
La dimostrazione del @lem:stlc-abstraction usa solo CR1, CR2 e CR3 per $\mathrm{Red}_A$ e $\mathrm{Red}_B$, e il @lem:stlc-subst-step. Con $R$ e $S$ al loro posto dimostra il lemma.
:::

::: lean lem:girsn-abstraction
:::

Come nel @thm:stlc-tait, l'enunciato sostituisce tutte le variabili libere insieme, con la sostituzione simultanea $M[\vec{x} := \vec{N}]$ della @sec:stlc-tait e la sua proprietà @eq:stlc-simultaneous.

::: theorem thm:girsn-adequacy (Adeguatezza)
Sia $x_1 : A_1, \dots, x_n : A_n \vdash M : B$ nel Sistema F nello stile di Curry. Sia $\rho$ una valutazione e sia $N_i \in [\![A_i]\!]\rho$ per $i = 1, \dots, n$. Allora $M[x_1 := N_1, \dots, x_n := N_n] \in [\![B]\!]\rho$.
:::

::: proof
Per induzione sulla derivazione, per tutte le valutazioni $\rho$ e tutte le liste $\vec{N}$ insieme. Sia $\Gamma = x_1 : A_1, \dots, x_n : A_n$.

Se l'ultima regola è var, allora $M = x_i$ e $B = A_i$, e $M[\vec{x} := \vec{N}] = N_i \in [\![A_i]\!]\rho$.

Se l'ultima regola è ${\to}\mathrm{E}$, allora $M = P Q$ con $\Gamma \vdash P : C \to B$ e $\Gamma \vdash Q : C$. L'ipotesi induttiva dà $P[\vec{x} := \vec{N}] \in [\![C]\!]\rho \to [\![B]\!]\rho$ e $Q[\vec{x} := \vec{N}] \in [\![C]\!]\rho$, quindi la loro applicazione $M[\vec{x} := \vec{N}]$ appartiene a $[\![B]\!]\rho$.

Se l'ultima regola è ${\to}\mathrm{I}$, allora $M = \lambda y.P$ e $B = C \to D$ con $\Gamma, y : C \vdash P : D$, dove $y$ è rinominata in modo da differire da ogni $x_i$ e da non essere libera in nessun $N_i$. Per ogni $N \in [\![C]\!]\rho$, l'@eq:stlc-simultaneous e l'ipotesi induttiva con la lista $\vec{N}, N$ danno $P[\vec{x} := \vec{N}][y := N] \in [\![D]\!]\rho$. Gli insiemi $[\![C]\!]\rho$ e $[\![D]\!]\rho$ sono candidati per il @thm:girsn-candidates, quindi il @lem:girsn-abstraction dà $M[\vec{x} := \vec{N}] = \lambda y.P[\vec{x} := \vec{N}] \in [\![C \to D]\!]\rho$.

Se l'ultima regola è ${\forall}\mathrm{I}$, allora $B = \forall X.A$ con $\Gamma \vdash M : A$ e $X \notin \operatorname{FTV}(\Gamma)$. Sia $R$ un candidato. Le valutazioni $\rho$ e $\rho[X \mapsto R]$ coincidono sulle variabili libere di ogni $A_i$, quindi $N_i \in [\![A_i]\!]\rho[X \mapsto R]$ per la @prop:girsn-substitution. L'ipotesi induttiva, con la valutazione $\rho[X \mapsto R]$, dà $M[\vec{x} := \vec{N}] \in [\![A]\!]\rho[X \mapsto R]$. Questo vale per ogni $R$, quindi $M[\vec{x} := \vec{N}]$ appartiene all'intersezione $[\![\forall X.A]\!]\rho$.

Se l'ultima regola è ${\forall}\mathrm{E}$, allora $B = A[X := C]$ con $\Gamma \vdash M : \forall X.A$. L'ipotesi induttiva dà $M[\vec{x} := \vec{N}] \in [\![\forall X.A]\!]\rho$. L'insieme $[\![C]\!]\rho$ è un candidato per il @thm:girsn-candidates, quindi è uno degli $R$ dell'intersezione, e $M[\vec{x} := \vec{N}] \in [\![A]\!]\rho[X \mapsto [\![C]\!]\rho] = [\![A[X := C]]\!]\rho$ per la @prop:girsn-substitution.
:::

::: lean thm:girsn-adequacy
:::

Il caso di ${\forall}\mathrm{E}$ è dove entra l'impredicatività. Il candidato $[\![C]\!]\rho$ può essere l'interpretazione di un tipo più grande di $\forall X.A$, o di $\forall X.A$ stesso, e l'intersezione lo comprende perché percorre tutti i candidati. La condizione di Tait, l'@eq:girsn-tait-forall, falliva proprio in questo punto.

La @fig:girsn-adequacy segue l'induzione su una derivazione di $\vdash \lambda x.x : \mathrm{Nat} \to \mathrm{Nat}$, la cui ultima regola prende $C = \mathrm{Nat}$.

::: figure fig:girsn-adequacy {fig=f7-girsn-adequacy width=1.0}
Adeguatezza su una derivazione di $\vdash \lambda x.x : \mathrm{Nat} \to \mathrm{Nat}$, una riga per ogni giudizio, con la sua regola e il fatto che ne dà il @thm:girsn-adequacy. Le prime due righe sono sotto $\rho[X \mapsto R]$ per un candidato $R$. L'ultima riga evidenziata usa l'intersezione su tutti gli $R$ con il candidato $R = [\![\mathrm{Nat}]\!]\rho$, che è esso stesso un'intersezione su tutti i candidati.
:::

## Normalizzazione forte

::: theorem thm:girsn-girard (Teorema di normalizzazione di Girard)
Ogni termine tipabile nel Sistema F, nello stile di Church o di Curry, è fortemente normalizzante.
:::

::: proof
Sia $x_1 : A_1, \dots, x_n : A_n \vdash M : B$ nello stile di Curry. Sia $\rho$ la valutazione che manda ogni variabile di tipo in SN, un candidato per la @prop:girsn-sn-candidate. Ogni $[\![A_i]\!]\rho$ è un candidato per il @thm:girsn-candidates, quindi contiene la variabile $x_i$. Il @thm:girsn-adequacy con $N_i = x_i$ dà $M \in [\![B]\!]\rho$, e $[\![B]\!]\rho \subseteq \mathrm{SN}$ per CR1. Da una derivazione nello stile di Church si ottiene, cancellando i tipi, una derivazione del termine cancellato nello stile di Curry. Quindi un termine $M$ nello stile di Church ha $|M| \in \mathrm{SN}$, e $M$ è fortemente normalizzante per il @lem:girsn-erasure.
:::

::: lean thm:girsn-girard
:::

Questo è il **teorema di normalizzazione di Girard**. Con il @thm:sysf-church-rosser, ogni termine tipato ha esattamente una forma normale, e ogni riduzione la raggiunge. Quindi i termini chiusi di $\mathrm{Bool}$ si riducono a $\mathrm{true}$ o a $\mathrm{false}$, come aveva annunciato la @sec:sysf-encodings, e due termini tipati sono β-uguali esattamente quando le loro forme normali sono uguali, cosa che un programma può decidere.

## Riduzioni più lunghe

Il teorema dice che $\nu(M)$ è definito per ogni termine tipato, ma non dà un limite. Il tipo $\mathrm{Nat}$ della @sec:sysf-encodings mostra quanto sia grande $\nu$. Il numerale cancellato $\overline{m}$ applicato a $\overline{n}$ è il numerale di $n^m$ per $m \ge 1$, con $m$ iterazioni della moltiplicazione per $n$. `Longest` calcola $\nu$ per ricorsione sui ridotti, con una tabella di memoizzazione, quindi un termine raggiunto da molte riduzioni si esamina una sola volta:

```go file=examples/F7/girsn/nu.go region=girsn-longest
// Longest computes ν(M) = 0 for a normal M, and ν(M) = 1 + max ν(M') over the
// one-step reducts M' of M. The memo table keeps ν of each term met, so a term
// that many reductions reach is searched once. Terms keeps the size of the table.
type Longest struct {
    memo   map[string]int
    active map[string]bool
    Limit  int // the largest number of terms to search
}

func NewLongest(limit int) *Longest {
    return &Longest{memo: map[string]int{}, active: map[string]bool{}, Limit: limit}
}

// Nu gives ν(m), or an error if a reduction of m comes back to a term on
// the current path, so that m is not strongly normalizing, or if the search
// meets more than Limit terms.
func (l *Longest) Nu(m *ulc.Term) (int, error) {
    k := ulc.Key(m)
    if v, ok := l.memo[k]; ok {
        return v, nil
    }
    if l.active[k] {
        return 0, fmt.Errorf("a cycle at %s", ulc.Show(m))
    }
    if len(l.memo)+len(l.active) >= l.Limit {
        return 0, fmt.Errorf("more than %d terms", l.Limit)
    }
    l.active[k] = true
    v := 0
    for _, n := range ulc.Reducts(m, false) {
        w, err := l.Nu(n)
        if err != nil {
            return 0, err
        }
        v = max(v, w+1)
    }
    delete(l.active, k)
    l.memo[k] = v
    return v, nil
}
```

`ExampleLongest` dà $\nu$ del $\overline{m}\,\overline{n}$ cancellato, i passi dell'ordine normale e il numero di termini nella tabella di memoizzazione:

| $m$ | $n$ | valore $n^m$ | $\nu$ | ordine normale | termini |
|---|---|---|---|---|---|
| 1 | 0 a 3 | $n$ | 2 | 2 | 3 |
| 2 | 0 | 0 | 3 | 2 | 4 |
| 2 | 1 | 1 | 4 | 4 | 6 |
| 2 | 2 | 4 | 6 | 6 | 12 |
| 2 | 3 | 9 | 8 | 8 | 30 |
| 3 | 0 | 0 | 4 | 2 | 5 |
| 3 | 1 | 1 | 6 | 6 | 13 |
| 3 | 2 | 8 | 14 | 14 | 412 |

Nella tabella, per $n \ge 1$, l'ordine normale trova una riduzione di lunghezza massima. Per $n = 0$ e $m \ge 2$ no: $\overline{0}$ scarta il suo primo argomento, e l'ordine normale scarta i redex al suo interno prima di contrarli. Il numero di termini cresce più rapidamente di $\nu$ (@fig:girsn-longest). Il comando `girsn -nu` con il termine $\overline{3}\,\overline{3}$ e un limite di $300000$ dà $\nu = 26$ dopo aver esaminato $175646$ termini, in alcuni minuti.

::: figure fig:girsn-longest {fig=f7-girsn-longest width=1.0}
La tabella disegnata, con aggiunta la riga $\overline{3}\,\overline{3}$. A sinistra, $\nu(\overline{m}\,\overline{n})$ in funzione di $n$ per $m = 1, 2, 3$. A destra, il numero di termini nel grafo delle riduzioni, su scala logaritmica. Per $m = 3$, da $n = 2$ a $n = 3$, il conteggio passa da $412$ a $175646$ mentre $\nu$ passa da $14$ a $26$.
:::
