---
title: "Candidati di riducibilità"
source: content/F7-type-theory/06-girard-normalization/02-girsn-candidates.md
source_hash: "20e81ea7"
translator: agent
reviewed_by: ""
---

Un candidato è un insieme di termini con le tre proprietà usate dalla dimostrazione di Tait. Questa sezione definisce i candidati, dimostra che sono chiusi rispetto alle due costruzioni di cui hanno bisogno i tipi e trova quello minimo.

## Termini neutri e candidati

::: definition def:girsn-neutral (Termine neutro)
Un **termine neutro** è un termine che non è un'astrazione: una variabile o un'applicazione, come nella @def:stlc-reducible.
:::

::: lean def:girsn-neutral
:::

Un termine neutro $M$ non crea nuovi redex quando gli si dà un argomento: i redex di $M N$ sono quelli di $M$ e di $N$. È il motivo della condizione CR3 qui sotto, come nella dimostrazione della @prop:stlc-reducible-sn.

::: definition def:girsn-candidate (Candidato di riducibilità)
Un **candidato di riducibilità** è un insieme $R$ di termini con tre proprietà.

1. (CR1) $R \subseteq \mathrm{SN}$.
2. (CR2) Se $M \in R$ e $M \to_\beta M'$, allora $M' \in R$.
3. (CR3) Se $M$ è neutro e ogni $M'$ con $M \to_\beta M'$ è in $R$, allora $M \in R$.

Scriviamo $\mathcal{C}$ per l'insieme di tutti i candidati.
:::

::: lean def:girsn-candidate
:::

Un termine neutro in forma normale non ha ridotti, quindi CR3 lo mette in ogni candidato. In particolare ogni candidato contiene ogni variabile, e quindi non è vuoto.

CR3 riempie anche un candidato dal basso. Prendiamo un termine neutro in SN che raggiunge solo termini neutri. Allora CR3 mette prima quelli in forma normale e poi ogni termine i cui ridotti sono già dentro, nell'ordine di $\nu$ (@fig:girsn-conditions). Un'astrazione blocca questo processo, poiché CR3 non dice nulla su di essa.

::: figure fig:girsn-conditions {fig=f7-girsn-conditions width=1.0}
CR3 su due grafi di riduzione. A sinistra, i quattro termini che $(\lambda x.x\,y)\,((\lambda z.z)\,w)$ raggiunge sono tutti neutri. I numeri danno l'ordine in cui CR3 li mette in ogni candidato: prima $w\,y$, che non ha ridotti, poi i due termini con $\nu = 1$, in qualsiasi ordine, poi il termine in cima con $\nu = 2$. A destra, l'unico ridotto di $(\lambda x.x)\,(\lambda y.y)$ è l'astrazione $\lambda y.y$, quindi CR3 non obbliga nessuno dei due termini a stare in ogni candidato.
:::

::: proposition prop:girsn-sn-candidate (SN è un candidato)
L'insieme SN è un candidato, e contiene ogni candidato.
:::

::: proof
CR1 vale per definizione. Per CR2, una riduzione infinita di $M'$ darebbe una riduzione infinita di $M$, con il passo $M \to_\beta M'$ davanti. Per CR3, una riduzione infinita di $M$ inizia con un passo verso qualche $M'$ e prosegue come una riduzione infinita di $M'$; se tutti questi $M'$ sono in SN, non ce ne sono. Ogni candidato è un sottoinsieme di SN per CR1.
:::

::: lean prop:girsn-sn-candidate
:::

## La freccia e l'intersezione

Per gli insiemi di termini $R$ e $S$, sia
$$ R \to S = \{ M \mid M N \in S \text{ per ogni } N \in R \}. $$
Per i candidati $R$ e $S$ questo è l'insieme che il metodo di Tait assegna a un tipo freccia, con $R$ e $S$ al posto di $\mathrm{Red}_A$ e $\mathrm{Red}_B$.

::: proposition prop:girsn-arrow (Freccia di candidati)
Se $R$ e $S$ sono candidati, allora anche $R \to S$ lo è.
:::

::: proof
La dimostrazione della @prop:stlc-reducible-sn per il tipo $A \to B$ usa solo CR1, CR2 e CR3 per $\mathrm{Red}_A$ e $\mathrm{Red}_B$. La ripetiamo con $R$ e $S$. Per CR1, sia $M \in R \to S$. Una variabile $x$ è in $R$, quindi $M x \in S \subseteq \mathrm{SN}$, e una riduzione infinita di $M$ darebbe una riduzione infinita di $M x$. Per CR2, se $M \in R \to S$ e $M \to_\beta M'$, allora per $N \in R$ si ha $M N \in S$ e $M N \to_\beta M' N$, quindi $M' N \in S$ per CR2 per $S$. Per CR3, sia $M$ neutro con tutti i suoi ridotti in un passo in $R \to S$, e sia $N \in R$. Dimostriamo $M N \in S$ per induzione su $\nu(N)$, che esiste per CR1 per $R$. Il termine $M N$ è neutro, quindi per CR3 per $S$ basta che ogni ridotto in un passo di $M N$ sia in $S$. Poiché $M$ non è un'astrazione, $M N$ non è un redex, quindi un passo di $M N$ è un passo di $M$ o di $N$. Un passo verso $M' N$ ha $M' \in R \to S$, quindi $M' N \in S$. Un passo verso $M N'$ ha $N' \in R$ per CR2 per $R$ e $\nu(N') < \nu(N)$, quindi $M N' \in S$ per l'ipotesi induttiva.
:::

::: lean prop:girsn-arrow
:::

::: proposition prop:girsn-forall (Intersezioni di candidati)
1. L'intersezione di una famiglia non vuota di candidati è un candidato.
2. Sia $\mathrm{N}_0$ l'insieme dei termini $M \in \mathrm{SN}$ tali che nessuna riduzione di $M$ termini in un'astrazione. Allora $\mathrm{N}_0$ è un candidato, ed è contenuto in ogni candidato. Quindi $\mathrm{N}_0$ è l'intersezione di tutti i candidati.
:::

::: proof
1. Sia $R = \bigcap_i R_i$, con almeno un indice $i_0$. Allora $R \subseteq R_{i_0} \subseteq \mathrm{SN}$. Se $M \in R$ e $M \to_\beta M'$, allora $M' \in R_i$ per ogni $i$ per CR2 per $R_i$. Se $M$ è neutro e i suoi ridotti sono in $R$, allora sono in ogni $R_i$, quindi $M \in R_i$ per CR3 per $R_i$, per ogni $i$.
2. CR1 vale per definizione. Per CR2, le riduzioni di un ridotto $M'$ di $M$ sono parti di riduzioni di $M$. Per CR3, sia $M$ neutro con tutti i suoi ridotti in un passo in $\mathrm{N}_0$. Allora $M \in \mathrm{SN}$, come nella @prop:girsn-sn-candidate. Una riduzione di $M$ è vuota, e termina nel neutro $M$, oppure inizia con un passo verso un ridotto, e allora non termina in un'astrazione. Quindi $M \in \mathrm{N}_0$. Ora sia $R$ un candidato. Mostriamo che ogni $M \in \mathrm{N}_0$ è in $R$, per induzione su $\nu(M)$. Il termine $M$ è neutro, poiché la riduzione vuota termina in $M$. I suoi ridotti in un passo sono in $\mathrm{N}_0$ per CR2, con una $\nu$ minore, quindi sono in $R$ per l'ipotesi induttiva, e $M \in R$ per CR3 per $R$.
:::

::: lean prop:girsn-forall
:::

Quindi i candidati, ordinati per inclusione, stanno tra il candidato minimo $\mathrm{N}_0$ e il candidato massimo SN (@fig:girsn-lattice). Ogni famiglia di candidati ha un estremo inferiore, la sua intersezione, oppure SN per la famiglia vuota. Ogni famiglia ha anche un estremo superiore, l'intersezione dei candidati che contengono tutti i suoi membri, quindi $\mathcal{C}$ è un reticolo completo. L'@exr:girsn-reach fornisce molti candidati tra i due estremi.

::: figure fig:girsn-lattice {fig=f7-girsn-lattice width=1.0}
I candidati tra $\mathrm{N}_0$ e SN. L'insieme interno $\mathrm{N}_0$ contiene le variabili, $x\,(\lambda y.y)$ e $(\lambda y.y)\,x$, termini in SN che non raggiungono mai un'astrazione. Il candidato $\mathrm{N}_0 \to \mathrm{N}_0$ della @prop:girsn-arrow aggiunge $\lambda y.y$ e $\lambda x.x\,x$, che mandano ogni termine di $\mathrm{N}_0$ in un termine di $\mathrm{N}_0$. Il candidato SN contiene tutti i termini fortemente normalizzanti, tra cui $\lambda x.\lambda y.y$, che manda $x$ in $\lambda y.y$. Il termine $\Omega$ non è in nessun candidato.
:::

## Verificare le condizioni

Un candidato è un insieme infinito, quindi un programma non può controllarlo. Può verificare le condizioni su un insieme finito $U$ di termini in SN che è chiuso rispetto alla riduzione in un passo. Se $R$ è un candidato, allora $R \cap U$ supera le dimostrazioni di CR2 e CR3 all'interno di $U$, poiché i ridotti di un termine di $U$ sono in $U$. La funzione `Close` costruisce un $U$ di questo genere a partire da una lista di termini, con $\nu$ di ogni termine. `Check` verifica un sottoinsieme, e `Least` calcola $\mathrm{N}_0 \cap U$ con CR3, nell'ordine di $\nu$:

```go file=examples/F7/girsn/cand.go region=girsn-neutral
// Neutral tells whether m is neutral: a variable or an application, and not
// an abstraction. Put in front of an argument, a neutral term makes no redex.
func Neutral(m *ulc.Term) bool { return m.Kind != ulc.Lam }

// Universe is a finite set of strongly normalizing terms that is closed under
// one-step reduction: Next[i] lists the reducts of Terms[i], and Nu[i] is ν.
type Universe struct {
    Terms []*ulc.Term
    Next  [][]int
    Nu    []int
}

// Check tests CR2 and CR3 for the subset r of u, where r[i] says whether
// Terms[i] is in it. CR1 holds since every term of u is strongly normalizing.
// It gives "" when r passes, or the first failure.
func (u *Universe) Check(r []bool) string {
    for i, m := range u.Terms {
        all := true
        for _, j := range u.Next[i] {
            if r[i] && !r[j] {
                return fmt.Sprintf("CR2 fails: %s is in, its reduct %s is not", ulc.Show(m), ulc.Show(u.Terms[j]))
            }
            all = all && r[j]
        }
        if !r[i] && Neutral(m) && all {
            return fmt.Sprintf("CR3 fails: %s is neutral, its reducts are in, it is not", ulc.Show(m))
        }
    }
    return ""
}

// Least gives the least subset of u that satisfies CR3: a term is in it when
// it is neutral and all its reducts are in it. The reducts of a term have a
// smaller ν, so the terms are decided in the order of ν.
func (u *Universe) Least() []bool {
    r := make([]bool, len(u.Terms))
    for v := 0; ; v++ {
        more := false
        for i, m := range u.Terms {
            if u.Nu[i] != v {
                more = more || u.Nu[i] > v
                continue
            }
            r[i] = Neutral(m)
            for _, j := range u.Next[i] {
                r[i] = r[i] && r[j]
            }
        }
        if !more {
            return r
        }
    }
}
```

`ExampleUniverse` prende come $U$ i termini raggiunti da cinque termini. L'insieme di tutti loro supera le dimostrazioni. L'insieme dei termini in forma normale fallisce al primo termine che CR3 obbliga a includere, e l'insieme minimo contiene i termini neutri che non raggiungono un'astrazione:

```text
U: (λx.x)y, (λx.x)(λy.y), (λx.xx)(λy.y), x(λy.y), λx.(λy.y)x, y, λy.y
all of U: passes
normal terms: CR3 fails: (λx.x)y is neutral, its reducts are in, it is not
least: (λx.x)y, x(λy.y), y
least set: passes
```

::: check chk:girsn-candidates
1. Quali tra $(\lambda x.x)\,y$ e $(\lambda x.x)\,(\lambda y.y)$ sono in $\mathrm{N}_0$?
2. Perché ogni candidato contiene $x\,y$?
3. Perché l'insieme dei termini neutri in SN non è un candidato?
:::
