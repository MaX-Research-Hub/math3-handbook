---
title: "L'interpretazione dei tipi"
source: content/F7-type-theory/06-girard-normalization/03-girsn-interpretation.md
source_hash: "9f051cf9"
translator: agent
reviewed_by: ""
---

Un tipo con variabili di tipo libere si legge come un candidato una volta che a ogni variabile libera sia assegnato un candidato. La freccia diventa la freccia dei candidati, e $\forall X$ diventa l'intersezione su tutti i candidati.

::: definition def:girsn-interpretation (Interpretazione dei tipi)
Una valutazione $\rho$ assegna un candidato $\rho X$ a ogni variabile di tipo $X$, e $\rho[X \mapsto R]$ è $\rho$ con $X$ mandata in $R$. L'interpretazione $[\![A]\!]\rho$ di un tipo $A$ è definita per ricorsione su $A$:
$$ [\![X]\!]\rho = \rho X, \qquad [\![A \to B]\!]\rho = [\![A]\!]\rho \to [\![B]\!]\rho, \qquad [\![\forall X.A]\!]\rho = \bigcap_{R \in \mathcal{C}} [\![A]\!]\rho[X \mapsto R]. $$
:::

::: lean def:girsn-interpretation
:::

La riga per $\forall X.A$ usa solo $A$, con altre valutazioni, quindi la definizione è una ricorsione sul tipo. La @fig:girsn-interpretation applica le tre righe al tipo $\mathrm{Nat}$. Le interpretazioni dei tipi sono tra i candidati $R$ della terza riga, come mostra il @thm:girsn-candidates, ma la definizione non ha bisogno di questo. Come primo esempio, $[\![\forall X.X]\!]\rho$ è l'intersezione di tutti i candidati, che è $\mathrm{N}_0$ per la @prop:girsn-forall. Il termine $\lambda x.x$ sta in $[\![\forall X.X \to X]\!]\rho$: per ogni candidato $R$ e ogni $N \in R$, il termine $(\lambda x.x) N$ è neutro. I suoi ridotti sono $N$ e i termini $(\lambda x.x) N'$ con $N \to_\beta N'$, quindi sta in $R$ per CR3 e per un'induzione su $\nu(N)$. Il termine $\lambda x.\lambda y.y$ non vi sta, poiché per $R = \mathrm{N}_0$ e $N = x$, il termine $(\lambda x.\lambda y.y)\,x$ si riduce all'astrazione $\lambda y.y$.

::: figure fig:girsn-interpretation {fig=f7-girsn-interpretation width=1.0}
Il tipo $\mathrm{Nat} = \forall X.(X \to X) \to X \to X$ come albero, con l'insieme che la @def:girsn-interpretation assegna a ogni nodo sotto $\rho[X \mapsto R]$. Ogni foglia $X$ dà $R$, ogni freccia dà la freccia dei candidati dei suoi due figli, e la radice prende l'intersezione su tutti i candidati $R$.
:::

::: theorem thm:girsn-candidates (I tipi sono candidati)
Per ogni tipo $A$ e ogni valutazione $\rho$, l'insieme $[\![A]\!]\rho$ è un candidato.
:::

::: proof
Per induzione su $A$. Per una variabile, $\rho X$ è un candidato. Per $A \to B$, gli insiemi $[\![A]\!]\rho$ e $[\![B]\!]\rho$ sono candidati per l'ipotesi induttiva, e la loro freccia lo è per la @prop:girsn-arrow. Per $\forall X.A$, ogni $[\![A]\!]\rho[X \mapsto R]$ è un candidato per l'ipotesi induttiva su $A$, con la valutazione $\rho[X \mapsto R]$. La famiglia ha almeno un elemento, poiché SN è un candidato (@prop:girsn-sn-candidate), quindi la sua intersezione è un candidato per la @prop:girsn-forall.
:::

::: lean thm:girsn-candidates
:::

L'ipotesi induttiva è usata per tutte le valutazioni insieme. Per un tipo $A$ fissato, l'insieme $[\![A]\!]\rho$ è definito da una formula dell'aritmetica del secondo ordine, con termini codificati da numeri e un quantificatore sugli insiemi di termini per ogni $\forall$ di $A$. Il numero di questi quantificatori cresce con $A$, quindi queste formule non danno un'unica formula per tutti i tipi $A$, e l'induzione su $A$ non è un'induzione dell'aritmetica del secondo ordine. La @sec:girsn-consistency mostra che questo non si può evitare: per il @thm:girsn-unprovable, nessuna altra formula può fare il lavoro di tutte loro.

## Sostituzione

La regola ${\forall}\mathrm{E}$ sostituisce $\forall X.A$ con un'istanza $A[X := B]$. Il suo caso nella dimostrazione della sezione successiva richiede l'interpretazione dell'istanza, che la prossima proposizione fornisce.

::: proposition prop:girsn-substitution (Sostituzione nei tipi)
1. Se $\rho X = \sigma X$ per ogni $X \in \operatorname{FTV}(A)$, allora $[\![A]\!]\rho = [\![A]\!]\sigma$.
2. Per tutti i tipi $A$ e $B$, $[\![A[X := B]]\!]\rho = [\![A]\!]\rho[X \mapsto [\![B]\!]\rho]$.
:::

::: proof
Entrambe le parti si dimostrano per induzione su $A$, per tutte le valutazioni insieme.

1. Il caso di una variabile vale per l'ipotesi, e il caso di $\to$ segue dall'ipotesi induttiva. Per $\forall Y.D$, le valutazioni $\rho[Y \mapsto R]$ e $\sigma[Y \mapsto R]$ coincidono su $\operatorname{FTV}(D) \subseteq \operatorname{FTV}(\forall Y.D) \cup \{Y\}$, quindi l'ipotesi induttiva dà lo stesso insieme per ogni $R$, e le intersezioni sono uguali.
2. Sia $\rho' = \rho[X \mapsto [\![B]\!]\rho]$. Per $A = X$ entrambi i membri sono $[\![B]\!]\rho$, e per una variabile $Y \ne X$ entrambi sono $\rho Y$. Il caso di $\to$ segue dall'ipotesi induttiva. Per $A = \forall Y.D$, rinominiamo $Y$ in modo che $Y \ne X$ e $Y \notin \operatorname{FTV}(B)$. Allora $A[X := B] = \forall Y.D[X := B]$, e per ogni candidato $R$ l'ipotesi induttiva dà
$$ [\![D[X := B]]\!]\rho[Y \mapsto R] = [\![D]\!]\rho[Y \mapsto R][X \mapsto [\![B]\!]\rho[Y \mapsto R]]. $$
Per la parte 1, $[\![B]\!]\rho[Y \mapsto R] = [\![B]\!]\rho$, poiché $Y$ non è libera in $B$. Gli aggiornamenti in $X$ e in $Y$ commutano, poiché $X \ne Y$, quindi il membro di destra è $[\![D]\!]\rho'[Y \mapsto R]$. L'intersezione su $R$ dà $[\![A[X := B]]\!]\rho = [\![\forall Y.D]\!]\rho'$.
:::

::: lean prop:girsn-substitution
:::

La proposizione ha la forma del @lem:sysf-relation, parte 3, per l'interpretazione relazionale del Capitolo 5. Lì un tipo si legge come una relazione e qui come un insieme di termini, e in entrambe le letture $\forall$ varia su tutti gli oggetti della lettura.

::: check chk:girsn-interpretation
1. Sia $\rho X = \mathrm{SN}$. Il termine $\lambda x.x\,x$ sta in $[\![X \to X]\!]\rho$?
2. Dimostra che $[\![\forall X.\forall Y.X]\!]\rho = \mathrm{N}_0$.
3. Perché $[\![A]\!]\rho$ non dipende da $\rho$ quando $A$ è chiuso?
:::
