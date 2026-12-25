---
title: Il metodo di Tait
source: content/F7-type-theory/02-simple-types/06-stlc-tait.md
source_hash: "aef9b378"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che ogni riduzione di un termine tipato termina, qualunque redex si contragga a ogni passo. La dimostrazione della @sec:stlc-weak non lo dà, poiché segue una sola strategia. Il metodo è quello di Tait: si definisce per ogni tipo un insieme di termini, i termini riducibili di quel tipo, e si dimostra che sono fortemente normalizzanti e che ogni termine tipato è riducibile. La sezione inizia con un piano e una tabella delle proprietà.

I termini di questa sezione sono λ-termini puri, e la tipizzazione è nello stile di Curry. Una riduzione di un termine alla Church si traduce passo per passo in una riduzione della sua cancellazione, quindi i risultati valgono anche per i termini alla Church. SN è l'insieme dei termini puri fortemente normalizzanti, e $\nu(M)$ per $M \in \mathrm{SN}$ è la lunghezza della riduzione più lunga di $M$ (@def:ulc-normalizing).

## Perché l'induzione sui termini non funziona

Una dimostrazione per induzione sul termine che ogni termine tipato sta in SN si blocca sull'applicazione. Se $M$ e $N$ stanno in SN, non è detto che ci stia $M N$: $\lambda x.x x$ è in forma normale, e $(\lambda x.x x)(\lambda x.x x) = \Omega$ non ha forma normale. La tipizzazione deve entrare nell'induzione, e deve dire di un termine di tipo funzione qualcosa di più forte del fatto che sta in SN. Deve dire che il termine dà un termine fortemente normalizzante quando viene applicato a un argomento fortemente normalizzante del tipo giusto. L'idea di Tait è di prendere questo come definizione, per induzione sul tipo.

::: definition def:stlc-reducible (Termine riducibile)
Per ogni tipo $A$ definiamo, per induzione su $A$, un insieme $\mathrm{Red}_A$ di termini puri:

1. $\mathrm{Red}_A = \mathrm{SN}$ per un atomo $A$;
2. $\mathrm{Red}_{A \to B}$ è l'insieme dei termini $M$ tali che $M N \in \mathrm{Red}_B$ per ogni $N \in \mathrm{Red}_A$.

Un termine in $\mathrm{Red}_A$ è un **termine riducibile** di tipo $A$. Un termine è neutro se non è un'astrazione, cioè se è una variabile o un'applicazione.
:::

::: lean def:stlc-reducible
:::

Gli insiemi $\mathrm{Red}_A$ contengono termini puri, tipati o meno. Un termine neutro $M$ ha la proprietà che metterlo davanti a un argomento non crea redex: i redex di $M N$ sono quelli di $M$ e di $N$, poiché $M$ non è una $\lambda$.

## Il piano

La dimostrazione ha quattro passi.

1. Dimostrare tre proprietà di ogni insieme $\mathrm{Red}_A$, per induzione su $A$ (@prop:stlc-reducible-sn). La prima dice che i termini riducibili sono fortemente normalizzanti; le altre due servono perché l'induzione funzioni.
2. Dimostrare che un'astrazione è riducibile quando il suo corpo è riducibile dopo aver messo un termine riducibile qualsiasi al posto della sua variabile (@lem:stlc-abstraction).
3. Dimostrare che un termine tipato, con termini riducibili al posto delle sue variabili libere, è riducibile (@thm:stlc-tait), per induzione sulla derivazione di tipizzazione. Il passo 2 è il caso di ${\to}\mathrm{I}$.
4. Mettere al posto delle variabili libere le variabili stesse (@thm:stlc-strong-normalization). Le variabili sono riducibili per il passo 1, quindi ogni termine tipato è riducibile, e quindi fortemente normalizzante.

La tabella elenca i predicati. Ogni riga è definita o dimostrata per induzione sul tipo.

| Predicato | Per un atomo $A$ | Per $A \to B$ |
| --- | --- | --- |
| $M \in \mathrm{Red}_A$ | $M \in \mathrm{SN}$ | $M N \in \mathrm{Red}_B$ per ogni $N \in \mathrm{Red}_A$ |
| CR1: $\mathrm{Red}_A \subseteq \mathrm{SN}$ | la definizione | da CR1 per $B$ e CR3 per $A$ |
| CR2: chiuso rispetto a $\to_\beta$ | un ridotto di un termine in SN sta in SN | da CR2 per $B$ |
| CR3: un termine neutro con tutti i suoi ridotti in un passo in $\mathrm{Red}_A$ sta in $\mathrm{Red}_A$ | una riduzione infinita passa per un ridotto in un passo | da CR1 e CR2 per $A$ e CR3 per $B$ |

La @fig:stlc-reducibility disegna gli insiemi.

::: figure fig:stlc-reducibility {fig=f7-stlc-reducibility width=1.0}
I termini riducibili di tre tipi. Per ogni tipo $A$, il riquadro esterno è l'insieme di tutti i termini puri, quello intermedio è SN, e quello interno è $\mathrm{Red}_A$; il termine $\Omega$ è fuori da SN. Per l'atomo $o$ il riquadro interno è tutto SN. Per $o \to o$ è più piccolo: $\lambda x.x x$ sta in SN ma non in $\mathrm{Red}_{o \to o}$, poiché applicato a $\lambda x.x x$, che sta in SN, dà $\Omega$. Per $(o \to o) \to o$, con $\omega = \lambda x.x x$, il termine $\lambda f.f\,\omega\,\omega$ sta in SN ma non in $\mathrm{Red}_{(o \to o) \to o}$, poiché applicato a $\lambda a.a$, che sta in $\mathrm{Red}_{o \to o}$, si riduce a $\Omega$. Invece $\lambda x.x x$ sta in $\mathrm{Red}_{(o \to o) \to o}$, poiché $N N \in \mathrm{SN}$ per ogni $N \in \mathrm{Red}_{o \to o}$. La variabile $y : o$, $\lambda x.x$ e $\lambda f.f y$ sono termini tipati dei tre tipi, e stanno nei riquadri interni.
:::

## Passo 1: le tre proprietà

::: proposition prop:stlc-reducible-sn (Proprietà dei termini riducibili)
Per ogni tipo $A$:

1. (CR1) $\mathrm{Red}_A \subseteq \mathrm{SN}$.
2. (CR2) Se $M \in \mathrm{Red}_A$ e $M \to_\beta M'$, allora $M' \in \mathrm{Red}_A$.
3. (CR3) Se $M$ è neutro e ogni $M'$ con $M \to_\beta M'$ sta in $\mathrm{Red}_A$, allora $M \in \mathrm{Red}_A$.

In particolare, per CR3, ogni variabile sta in $\mathrm{Red}_A$, poiché una variabile è neutra e non ha ridotti in un passo.
:::

::: proof
Per induzione su $A$, dimostrando le tre proprietà insieme.

Sia $A$ un atomo, così che $\mathrm{Red}_A = \mathrm{SN}$. CR1 vale per definizione. Per CR2, una riduzione infinita di $M'$ darebbe una riduzione di $M$, con il passo $M \to_\beta M'$ davanti. Per CR3, una riduzione infinita di $M$ inizia con un passo $M \to_\beta M'$ e prosegue come una riduzione infinita di $M'$; quindi se ogni $M'$ sta in SN, allora anche $M$ ci sta.

Consideriamo il tipo $A \to B$, con le tre proprietà già note per $A$ e per $B$.

Per CR1, sia $M \in \mathrm{Red}_{A \to B}$ e sia $x$ una variabile. Allora $x \in \mathrm{Red}_A$ per CR3 per $A$, quindi $M x \in \mathrm{Red}_B$, e $M x \in \mathrm{SN}$ per CR1 per $B$. Una riduzione infinita $M \to_\beta M_1 \to_\beta M_2 \to_\beta \cdots$ darebbe la riduzione infinita $M x \to_\beta M_1 x \to_\beta M_2 x \to_\beta \cdots$, quindi non esiste, e $M \in \mathrm{SN}$.

Per CR2, sia $M \in \mathrm{Red}_{A \to B}$, $M \to_\beta M'$ e $N \in \mathrm{Red}_A$. Allora $M N \in \mathrm{Red}_B$ e $M N \to_\beta M' N$, quindi $M' N \in \mathrm{Red}_B$ per CR2 per $B$. Quindi $M' \in \mathrm{Red}_{A \to B}$.

Per CR3, dove sta l'idea, sia $M$ neutro con tutti i suoi ridotti in un passo in $\mathrm{Red}_{A \to B}$, e sia $N \in \mathrm{Red}_A$. Dobbiamo mostrare che $M N \in \mathrm{Red}_B$. Per CR1 per $A$, $N \in \mathrm{SN}$, e dimostriamo l'affermazione per induzione su $\nu(N)$. Il termine $M N$ è neutro, quindi per CR3 per $B$ basta mostrare che ogni ridotto in un passo di $M N$ sta in $\mathrm{Red}_B$. Poiché $M$ non è un'astrazione, $M N$ non è un redex, e un passo di $M N$ è un passo dentro $M$ oppure un passo dentro $N$. Un passo $M N \to_\beta M' N$ dà $M' \in \mathrm{Red}_{A \to B}$ per ipotesi, quindi $M' N \in \mathrm{Red}_B$. Un passo $M N \to_\beta M N'$ dà $N' \in \mathrm{Red}_A$ per CR2 per $A$, e $\nu(N') < \nu(N)$, quindi $M N' \in \mathrm{Red}_B$ per ipotesi induttiva.
:::

::: lean prop:stlc-reducible-sn
:::

CR3 è il punto in cui servono i termini neutri. Se $M$ fosse un'astrazione $\lambda x.P$, allora $M N$ avrebbe il passo $(\lambda x.P) N \to_\beta P[x := N]$ alla radice, che non è un passo dentro $M$ né dentro $N$. L'ipotesi sui ridotti di $M$ non direbbe nulla su questo passo. Il passo 2 tratta questo caso.

## Passo 2: astrazioni

Il passo usa un fatto sulla sostituzione e la riduzione.

::: lemma lem:stlc-subst-step (La sostituzione conserva i passi)
Se $P \to_\beta P'$, allora $P[x := N] \to_\beta P'[x := N]$ per ogni termine $N$ e variabile $x$.
:::

::: proof
Per induzione sulla definizione di $\to_\beta$. Per un passo alla radice, $P = (\lambda y.Q) R$ e $P' = Q[y := R]$, con $y$ rinominata in modo che $y \ne x$ e $y \notin \operatorname{FV}(N)$. Allora $P[x := N] = (\lambda y.Q[x := N])(R[x := N])$, che con un passo va in $Q[x := N][y := R[x := N]]$, e questo è $Q[y := R][x := N] = P'[x := N]$ per il lemma di sostituzione (@thm:ulc-substitution-lemma). Un passo dentro una parte di $P$ diventa un passo dentro la stessa parte di $P[x := N]$, per ipotesi induttiva.
:::

::: lean lem:stlc-subst-step
:::

::: lemma lem:stlc-abstraction (Astrazioni riducibili)
Se $P[x := N] \in \mathrm{Red}_B$ per ogni $N \in \mathrm{Red}_A$, allora $\lambda x.P \in \mathrm{Red}_{A \to B}$.
:::

::: proof
Sia $N \in \mathrm{Red}_A$; dobbiamo mostrare $(\lambda x.P) N \in \mathrm{Red}_B$. La variabile $x$ sta in $\mathrm{Red}_A$, quindi $P = P[x := x] \in \mathrm{Red}_B$, e $P \in \mathrm{SN}$ per CR1; inoltre $N \in \mathrm{SN}$. Dimostriamo l'enunciato per induzione su $\nu(P) + \nu(N)$, per ogni $P$ con la proprietà del lemma e ogni $N \in \mathrm{Red}_A$.

Il termine $(\lambda x.P) N$ è neutro, quindi per CR3 per $B$ basta mostrare che ognuno dei suoi ridotti in un passo sta in $\mathrm{Red}_B$. Ce ne sono tre tipi.

1. Il passo alla radice dà $P[x := N]$, che sta in $\mathrm{Red}_B$ per la proprietà di $P$.
2. Un passo dentro $P$ dà $(\lambda x.P') N$ con $P \to_\beta P'$. Per ogni $N'' \in \mathrm{Red}_A$, $P[x := N''] \to_\beta P'[x := N'']$ per il @lem:stlc-subst-step, quindi $P'[x := N''] \in \mathrm{Red}_B$ per CR2. Quindi $P'$ ha la proprietà del lemma, e $\nu(P') < \nu(P)$; l'ipotesi induttiva dà $(\lambda x.P') N \in \mathrm{Red}_B$.
3. Un passo dentro $N$ dà $(\lambda x.P) N'$ con $N \to_\beta N'$. Allora $N' \in \mathrm{Red}_A$ per CR2 e $\nu(N') < \nu(N)$, quindi l'ipotesi induttiva dà $(\lambda x.P) N' \in \mathrm{Red}_B$.
:::

::: lean lem:stlc-abstraction
:::

## Passo 3: ogni termine tipato è riducibile

L'induzione del passo 3 mette termini al posto di tutte le variabili libere in una volta sola. Per variabili diverse $x_1, \dots, x_n$ e termini $N_1, \dots, N_n$, la sostituzione simultanea $M[x_1 := N_1, \dots, x_n := N_n]$ è definita dai punti della @def:ulc-substitution con tutte le variabili insieme. Una variabile $x_i$ diventa $N_i$, un'altra variabile resta, e un'applicazione si tratta parte per parte. Per un'astrazione, $(\lambda y.P)[x_1 := N_1, \dots, x_n := N_n] = \lambda y.P[x_1 := N_1, \dots, x_n := N_n]$ dopo aver rinominato $y$ in modo che differisca da ogni $x_i$ e dalle variabili libere di ogni $N_i$. Scriviamo $\vec{x} := \vec{N}$ per la lista. Con $y$ rinominata in questo modo,
$$ P[\vec{x} := \vec{N}][y := N] = P[\vec{x} := \vec{N}, y := N] $$ {#eq:stlc-simultaneous}
per ogni termine $N$, per induzione su $P$. Entrambi i membri mettono $N_i$ al posto di $x_i$ e $N$ al posto di $y$, e poiché $y$ non è libera in alcun $N_i$, la seconda sostituzione non cambia nulla dentro le copie degli $N_i$.

::: theorem thm:stlc-tait (I termini tipati sono riducibili)
Sia $x_1 : A_1, \dots, x_n : A_n \vdash M : B$, e siano $N_i \in \mathrm{Red}_{A_i}$ per $i = 1, \dots, n$. Allora $M[x_1 := N_1, \dots, x_n := N_n] \in \mathrm{Red}_B$.
:::

::: proof
Per induzione sulla derivazione di $\Gamma \vdash M : B$, con $\Gamma = x_1 : A_1, \dots, x_n : A_n$, per tutte le liste $\vec{N}$ in una volta sola.

Se l'ultima regola è var, allora $M = x_i$ e $B = A_i$ per un certo $i$, e $M[\vec{x} := \vec{N}] = N_i \in \mathrm{Red}_{A_i}$.

Se l'ultima regola è ${\to}\mathrm{E}$, allora $M = P Q$ con $\Gamma \vdash P : C \to B$ e $\Gamma \vdash Q : C$. Per ipotesi induttiva, $P[\vec{x} := \vec{N}] \in \mathrm{Red}_{C \to B}$ e $Q[\vec{x} := \vec{N}] \in \mathrm{Red}_C$, quindi per la definizione di $\mathrm{Red}_{C \to B}$ la loro applicazione, che è $M[\vec{x} := \vec{N}]$, sta in $\mathrm{Red}_B$.

Se l'ultima regola è ${\to}\mathrm{I}$, il caso dove sta l'idea, allora $M = \lambda y.P$ e $B = C \to D$ con $\Gamma, y : C \vdash P : D$. Rinominiamo $y$ nel termine e nella derivazione, come nella dimostrazione della @prop:stlc-weakening, in modo che $y$ differisca da ogni $x_i$ e non sia libera in alcun $N_i$. Allora $M[\vec{x} := \vec{N}] = \lambda y.P[\vec{x} := \vec{N}]$. Sia $N \in \mathrm{Red}_C$. Per l'@eq:stlc-simultaneous, $P[\vec{x} := \vec{N}][y := N] = P[\vec{x} := \vec{N}, y := N]$, e l'ipotesi induttiva per la derivazione di $\Gamma, y : C \vdash P : D$, con la lista $\vec{N}, N$, dice che questo termine sta in $\mathrm{Red}_D$. Quindi il @lem:stlc-abstraction dà $\lambda y.P[\vec{x} := \vec{N}] \in \mathrm{Red}_{C \to D}$.
:::

::: lean thm:stlc-tait
:::

L'induzione è sulla derivazione, e l'enunciato vale per tutte le sostituzioni in una volta sola. Questo è il motivo della sostituzione: con l'enunciato semplice «se $\Gamma \vdash M : B$ allora $M \in \mathrm{Red}_B$», il caso di ${\to}\mathrm{I}$ richiede $P[y := N] \in \mathrm{Red}_D$, che non riguarda $P$ stesso, e l'ipotesi induttiva non si applicherebbe.

## Passo 4: normalizzazione forte

::: theorem thm:stlc-strong-normalization (Normalizzazione forte)
Ogni termine tipabile del λ-calcolo con tipi semplici, nello stile di Church o di Curry, è fortemente normalizzante.
:::

::: proof
Sia $x_1 : A_1, \dots, x_n : A_n \vdash M : B$. Ogni variabile $x_i$ sta in $\mathrm{Red}_{A_i}$ per la @prop:stlc-reducible-sn. Quindi il @thm:stlc-tait, con $N_i = x_i$, dà $M = M[x_1 := x_1, \dots, x_n := x_n] \in \mathrm{Red}_B$, e $M \in \mathrm{SN}$ per CR1. Un termine nello stile di Church ha una cancellazione fortemente normalizzante, e ogni sua riduzione si traduce in una riduzione della stessa lunghezza, quindi è anch'esso fortemente normalizzante.
:::

::: lean thm:stlc-strong-normalization
:::

La normalizzazione debole (@thm:stlc-weak-normalization) segue di nuovo, e si ottiene anche di più: ogni strategia raggiunge la forma normale, e per il teorema di Church-Rosser del Capitolo 1 è la stessa forma normale. Quindi due termini tipati sono β-convertibili esattamente quando hanno la stessa forma normale, e questo è decidibile normalizzando entrambi. Lean controlla la sua uguaglianza definizionale per riduzione in modo analogo, con più regole, benché il suo controllo non sia in generale una procedura di decisione; il Capitolo 12 ci torna sopra.

`ExampleLongest_typed` verifica il teorema sui $6376$ termini chiusi tipabili di dimensione al massimo $10$. Per ciascuno di essi, `Longest` del Capitolo 1 esplora tutto il grafo delle riduzioni e trova che è finito; il più grande $\nu$ è $3$, per il termine $\lambda x.(\lambda y.y(y x))(\lambda y.y)$ di tipo $\alpha \to \alpha$. Il controllo conferma il teorema su questi termini, e la dimostrazione copre tutti gli altri.

Il metodo è quello delle dimostrazioni di normalizzazione successive. Tait lo introdusse nel 1967 per il sistema T di Gödel, che aggiunge i numeri naturali con un ricursore al calcolo con tipi semplici [@tait1967]; la @sec:stlc-expressive mostra perché il ricursore è necessario, e l'@exr:stlc-tait1967 segue la dimostrazione di Tait. Girard lo estese al Sistema F, dove un tipo può essere un tipo quantificato $\forall \alpha.A$ e l'induzione sui tipi non funziona più così com'è. I suoi candidati di riducibilità sostituiscono gli insiemi $\mathrm{Red}_A$ con tutti gli insiemi che soddisfano CR1, CR2 e CR3 [@girard1989]; il Capitolo 6 dà la dimostrazione. Le tre proprietà CR1, CR2 e CR3 prendono il nome dall'esposizione di Girard.

::: check chk:stlc-tait
1. Dimostra che $\lambda x.x$ sta in $\mathrm{Red}_{o \to o}$ dalla definizione, senza il @thm:stlc-tait.
2. $\lambda x.x x$ sta in $\mathrm{Red}_o$? Sta in $\mathrm{Red}_{o \to o}$?
3. Nella dimostrazione di CR3 per $A \to B$, quale proprietà di $A$ rende possibile l'induzione su $\nu(N)$, e quale proprietà di $A$ dà $N' \in \mathrm{Red}_A$?
:::
