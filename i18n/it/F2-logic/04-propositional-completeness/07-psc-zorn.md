---
title: Alberi e lemma di Zorn
source: content/F2-logic/04-propositional-completeness/07-psc-zorn.md
source_hash: "2df9a1f2"
translator: agent
reviewed_by: ""
---

## Lemma di König per i grafi e lemma di Lindenbaum per qualsiasi insieme {#sec:psc-zorn-link link=D1,A2}

Questa sezione collega il capitolo agli alberi di D1 e al [[zorns-lemma|lemma di Zorn]] di A2. Il resto del libro non ne dipende, tranne il Capitolo 7, che usa la seconda parte per linguaggi di qualsiasi cardinalità.

Il lemma di König vale per gli [[rooted-tree|alberi con radice]] di D1 (@def:rooted-tree) al posto degli alberi di stringhe binarie. Sia $T$ un albero con radice con infiniti vertici, in cui ogni vertice ha un numero finito di figli. Diciamo che un vertice è grande se infiniti vertici stanno sotto di esso, cioè lo hanno sul loro cammino verso la radice. La radice è grande. Un vertice grande $u$ ha un numero finito di figli, e ogni vertice rispetto a $u$ diverso da $u$ sta sotto un singolo figlio. Un'unione finita di insiemi finiti è finita, quindi qualche figlio di $u$ è grande. Partendo dalla radice e scegliendo a ogni passo un figlio grande si ottiene un cammino infinito. Quando i vertici sono numerabili, scegliamo il primo figlio grande in una lista fissata dei vertici, come la dimostrazione del @thm:psc-konig sceglieva $0$ prima di $1$. Per alberi più grandi la scelta a ogni passo usa l'assioma della scelta.

La condizione sui figli non si può eliminare. Prendiamo una radice con figli $c_1, c_2, \dots$, e appendiamo a $c_n$ un cammino di $n$ vertici. Questo albero è infinito, e ogni cammino dalla radice è finito. Un albero di stringhe binarie è il caso di al più due figli. Nell'albero delle tassellazioni in fondo alla @sec:psc-konig, un insieme di $k$ tessere dà a un nodo al massimo $k^N$ figli, dove $N$ è il numero delle nuove celle del quadrato successivo.

Il lemma di Lindenbaum vale per qualsiasi insieme di variabili, numerabile o meno. Le formule sono costruite come nel Capitolo 1, a partire da un insieme $V$ di variabili di qualsiasi cardinalità, e le regole e le definizioni di questo capitolo restano invariate.

::: theorem thm:psc-lindenbaum-zorn (Lemma di Lindenbaum per qualsiasi insieme di variabili)
Le variabili formino un insieme qualsiasi $V$. Ogni insieme coerente di formule è contenuto in un insieme coerente massimale.
:::

::: proof
Sia $\Gamma$ coerente e sia $P$ l'insieme degli insiemi coerenti che contengono $\Gamma$, ordinato da $\subseteq$. Non è vuoto, poiché $\Gamma \in P$. Sia $C$ una [[chain-in-order|catena]] non vuota in $P$ (@def:fld-chain) e sia $U$ l'unione dei suoi elementi. Se $U \vdash \bot$, allora un sottoinsieme finito $\{\psi_1, \dots, \psi_k\}$ di $U$ deriva $\bot$. Ciascun $\psi_i$ appartiene a un elemento $C_i$ di $C$ e, poiché $C$ è una catena, uno tra $C_1, \dots, C_k$ contiene gli altri. Quell'elemento deriva $\bot$ per indebolimento, il che è falso. Quindi $U$ è coerente, $U \in P$ e $U$ è un maggiorante di $C$. Per il lemma di Zorn (@thm:fld-zorn), $P$ ha un elemento massimale $\Gamma^*$. Se $\Gamma^* \cup \{\varphi\}$ fosse coerente per un certo $\varphi \notin \Gamma^*$, sarebbe un elemento più grande di $P$. Quindi $\Gamma^*$ è coerente massimale.
:::

::: lean thm:psc-lindenbaum-zorn
:::

Le dimostrazioni del lemma di verità, della completezza e della compattezza non usano che $V$ sia numerabile. Con il @thm:psc-lindenbaum-zorn al posto del @thm:psc-lindenbaum, esse valgono per qualsiasi insieme di variabili. Allora la carta dell'@ex:psc-four-colors può avere un numero qualsiasi di paesi, e un grafo infinito è colorabile con $k$ colori quando lo è ogni suo sottografo finito (@exr:psc-three-colors). Il Capitolo 7 usa la stessa dimostrazione per linguaggi del primo ordine di qualsiasi cardinalità.
