---
title: Esercizi
source: content/F7-type-theory/06-girard-normalization/exercises.md
source_hash: "01c4f990"
translator: agent
reviewed_by: ""
---

::: exercise exr:girsn-sets {level=1}
Quali di questi insiemi sono candidati? Per ciascuno che non lo è, indica la condizione che non vale e un termine che lo mostra.

1. L'insieme dei termini di SN in forma normale.
2. L'insieme dei termini neutri di SN.
3. L'insieme dei termini di SN la cui forma normale non è $\lambda x.\lambda y.y$.
4. L'insieme dei termini $M \in \mathrm{SN}$ con $\nu(M) \le 3$.
:::

::: exercise exr:girsn-universe {level=1}
Esegui `girsn -least` su $(\lambda x.x\,x)\,(\lambda y.y)$, su $(\lambda x.\lambda y.y)\,((\lambda z.z)\,w)$ e su $x\,((\lambda y.y)\,z)$. Per ogni termine di ogni universo, di' perché appartiene o non appartiene a $\mathrm{N}_0$.
:::

::: exercise exr:girsn-arrow-example {level=1}
Dimostra che $\lambda x.x\,x$ appartiene a $\mathrm{N}_0 \to \mathrm{N}_0$ e non appartiene a $\mathrm{SN} \to \mathrm{SN}$.
:::

::: exercise exr:girsn-church-steps {level=1}
Dai un termine $M$ del Sistema F nello stile di Church con una riduzione di tre passi la cui cancellazione ne ha uno. Quali passi della riduzione abbassano il conteggio $\Lambda(M)$ del @lem:girsn-erasure?
:::

::: exercise exr:girsn-k {level=1}
Senza usare il @thm:girsn-adequacy, dimostra che $\lambda x.\lambda y.x$ appartiene a $[\![\forall X.\forall Y.X \to Y \to X]\!]\rho$, e che $\lambda x.\lambda y.y$ non vi appartiene.
:::

::: exercise exr:girsn-neutral {level=1}
Quali tra i termini $x$, $\lambda x.x$, $x\,(\lambda y.y)$, $(\lambda x.\lambda y.y)\,z$, $(\lambda x.x\,x)\,y$ e $\lambda x.(\lambda y.y)\,x$ sono neutri? Quali di essi appartengono a $\mathrm{N}_0$?
:::

::: exercise exr:girsn-cr-graph {level=1}
Disegna il grafo di riduzione di $M = (\lambda x.x\,y)\,((\lambda z.z)\,((\lambda u.u)\,w))$, e scrivi la $\nu$ di ciascuno dei suoi termini. Poi dimostra solo con CR3 che $M$ appartiene a ogni candidato, come nella @fig:girsn-conditions. In che ordine CR3 mette i termini?
:::

::: exercise exr:girsn-tait-agree {level=2}
Leggi gli atomi del λ-calcolo con tipi semplici come variabili di tipo. Sia $\rho X = \mathrm{SN}$ per ogni $X$. Dimostra che $[\![A]\!]\rho = \mathrm{Red}_A$ della @def:stlc-reducible per ogni tipo semplice $A$. Quali passi della dimostrazione del @thm:girsn-girard diventano allora la dimostrazione del @thm:stlc-tait?
:::

::: exercise exr:girsn-reach {level=2}
Sia $E$ un insieme di astrazioni, e sia $R_E$ l'insieme dei termini $M \in \mathrm{SN}$ tali che nessuna riduzione di $M$ termina in un termine di $E$.

1. Dimostra che $R_E$ è un candidato.
2. Dimostra che $R_E = \mathrm{N}_0$ quando $E$ è l'insieme di tutte le astrazioni, e $R_E = \mathrm{SN}$ quando $E$ è vuoto.
3. Trova due insiemi $E$ ed $E'$ di astrazioni tali che $R_E$ e $R_{E'}$ non siano contenuti l'uno nell'altro.
:::

::: exercise exr:girsn-nu {level=2}
Calcola a mano $\nu((\lambda x.x\,x)\,((\lambda y.y)\,z))$, e dai una riduzione di quella lunghezza. Poi scrivi la riduzione più lunga della cancellazione $\overline{2}\,\overline{0}$, e di' perché l'ordine normale è più breve. Verifica entrambi i valori con `girsn -nu`.
:::

::: exercise exr:girsn-ack-steps {level=2}
`ExampleAckF` dà i passi di $\mathrm{ack}\,\overline{3}\,\overline{n}$ per $n \le 3$. Trova i passi per $\mathrm{ack}\,\overline{3}\,\overline{4}$ e per $\mathrm{ack}\,\overline{4}\,\overline{0}$ con `girsn -ack`. Confronta il rapporto tra passi e valore lungo la riga $m = 3$, e spiega perché il calcolo di $\mathrm{ack}\,\overline{4}\,\overline{1}$ è fuori portata.
:::

::: exercise exr:girsn-ack-stlc {level=2}
Prova a dare un tipo al termine $G$ della @prop:girsn-ackermann nel λ-calcolo con tipi semplici, con $f : N_A \to N_A$ per i numerali $N_A = (A \to A) \to A \to A$ del Capitolo 2. Dimostra che $G$ non può avere un tipo $B \to B$ con $B = N_A \to N_A$, quindi l'iterazione $m\,G\,\mathrm{succ}$ non ha un tipo semplice di questa forma. Quale istanza in $\mathrm{ack}$ usa l'impredicatività?
:::

::: exercise exr:girsn-lean-cr2 {level=2}
Aggiungi al codice Lean della @sec:girsn-lean una funzione `App : T → T → T` e l'ipotesi che `Step m m'` dia `Step (App m n) (App m' n)`. Definisci la freccia `Arrow R S` della @sec:girsn-candidates, e dimostra CR2 per essa quando `S` è un candidato. Compilalo sulla tua macchina con `lake env lean`.
:::

::: exercise exr:girsn-closed {level=2}
Questo esercizio mostra perché un candidato deve contenere le variabili.

1. Sia $S_c$ l'insieme dei termini chiusi in SN. Dimostra che $S_c$ soddisfa CR1 e CR2, ma non CR3.
2. Dimostra che l'insieme vuoto soddisfa CR1 e CR2, e che l'insieme $\emptyset \to \mathrm{SN}$ non soddisfa CR1.
3. Indica due passi nelle dimostrazioni di questo capitolo che usano una variabile in un candidato.
:::

::: exercise exr:girsn-adequacy-trace {level=2}
Dai una derivazione di $\vdash \lambda f.\lambda x.f\,(f\,x) : \mathrm{Nat}$ nello stile di Curry. Poi segui la dimostrazione del @thm:girsn-adequacy su di essa, come fa la @fig:girsn-adequacy per $\lambda x.x$: per ogni giudizio, di' quale caso della dimostrazione si applica e quale fatto se ne ricava.
:::

::: exercise exr:girsn-predicative {level=3}
Sia il Sistema F$_0$ il Sistema F con la regola ${\forall}\mathrm{E}$ ristretta ai tipi $C$ che non contengono $\forall$. Definisci gli insiemi $\mathrm{Red}_A$ di termini puri per ricorsione sul numero di simboli $\forall$ in $A$ e poi su $A$. Sia $\mathrm{Red}_X = \mathrm{SN}$, $\mathrm{Red}_{A \to B} = \mathrm{Red}_A \to \mathrm{Red}_B$, e sia $\mathrm{Red}_{\forall X.A}$ l'insieme dei termini che appartengono a $\mathrm{Red}_{A[X := C]}$ per ogni tipo $C$ senza $\forall$. Dimostra con questi insiemi che ogni termine tipabile nel Sistema F$_0$ è fortemente normalizzante. Spiega perché la definizione non richiede un quantificatore su tutti i candidati.
:::

::: exercise exr:girsn-monotone {level=3}
Le occorrenze libere di $X$ in un tipo hanno un segno. L'occorrenza $X$ nel tipo $X$ è positiva. In $A \to B$, le occorrenze positive sono quelle negative di $A$ e quelle positive di $B$, e le occorrenze negative sono quelle positive di $A$ e quelle negative di $B$. In $\forall Y.A$ con $Y \ne X$, sono quelle di $A$. Siano $\rho$ e $\rho'$ valutazioni che coincidono tranne in $X$, con $\rho X \subseteq \rho' X$.

1. Dimostra che $[\![A]\!]\rho \subseteq [\![A]\!]\rho'$ se $X$ non ha occorrenze libere negative in $A$, e che $[\![A]\!]\rho' \subseteq [\![A]\!]\rho$ se $X$ non ha occorrenze libere positive in $A$.
2. Deduci che $[\![\forall Y.(X \to Y) \to Y]\!]\rho$ cresce con $\rho X$.
3. Dimostra che per $\rho X = \mathrm{N}_0$ e $\rho' X = \mathrm{SN}$, né $[\![X \to X]\!]\rho$ né $[\![X \to X]\!]\rho'$ contiene l'altro.
:::

::: exercise exr:girsn-gallier1990 {level=4 source=gallier1990}
Un insieme $S$ di termini è saturo se $S \subseteq \mathrm{SN}$, se $x\,N_1 \cdots N_k \in S$ per ogni variabile $x$ e tutti $N_1, \dots, N_k \in \mathrm{SN}$, e se $(\lambda x.P)\,N\,N_1 \cdots N_k \in S$ ogni volta che $P[x := N]\,N_1 \cdots N_k \in S$ e $N \in \mathrm{SN}$. Dimostra che SN è saturo, che gli insiemi saturi sono chiusi rispetto alla freccia della @sec:girsn-candidates e rispetto a intersezioni non vuote, e che il @lem:girsn-abstraction vale per gli insiemi saturi. Concludi che la dimostrazione del @thm:girsn-girard funziona con gli insiemi saturi al posto dei candidati. Ogni candidato è saturo?
:::
