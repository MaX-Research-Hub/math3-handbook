---
title: Algebra di Boole
source: content/F2-logic/02-boolean-algebras-sat/03-bool-algebras.md
source_hash: "bfa40e3c"
translator: agent
reviewed_by: ""
---

Le leggi della logica in F1 e le leggi degli insiemi in F1 sono lo stesso elenco con simboli diversi: $\wedge$ per $\cap$, $\vee$ per $\cup$, $\neg$ per il complementare. G. Boole trattò la logica come un'algebra delle classi nel 1854 [@boole1854], e la struttura comune ai due elenchi si chiama ora algebra di Boole. Questa sezione dà gli assiomi, quattro esempi e le leggi che ne conseguono.

## Gli assiomi

::: definition def:bool-algebra (Algebra di Boole)
Un'**algebra di Boole** è un insieme $B$ con operazioni $\vee$ (unione, in inglese *join*), $\wedge$ (intersezione, in inglese *meet*) e $a \mapsto a'$ (complemento), e con due elementi $0 \neq 1$, tali che per ogni $a, b, c \in B$:

1. $a \vee b = b \vee a$ e $a \wedge b = b \wedge a$;
2. $a \vee (b \wedge c) = (a \vee b) \wedge (a \vee c)$ e $a \wedge (b \vee c) = (a \wedge b) \vee (a \wedge c)$;
3. $a \vee 0 = a$ e $a \wedge 1 = a$;
4. $a \vee a' = 1$ e $a \wedge a' = 0$.
:::

::: lean def:bool-algebra
:::

Questi sono vicini ai postulati che E. V. Huntington diede nel 1904 [@huntington1904]. L'associatività non è tra essi, poiché segue dagli altri (@exr:bool-huntington). Ogni assioma compare in una coppia, e la seconda metà di ogni coppia è la prima metà con $\vee$ e $\wedge$ scambiati e $0$ e $1$ scambiati. Quindi lo stesso scambio trasforma ogni legge che segue dagli assiomi in un'altra legge, con la dimostrazione scambiata. Questo è il principio di dualità.

## Esempi

1. L'insieme delle parti $\mathcal{P}(X)$ di un insieme non vuoto $X$, con $\cup$, $\cap$, il complementare $A' = X \setminus A$, $0 = \varnothing$ e $1 = X$. Gli assiomi sono le leggi degli insiemi di F1.
2. L'insieme $\mathbf{2} = \{0, 1\}$ con $a \vee b = \max(a, b)$, $a \wedge b = \min(a, b)$ e $a' = 1 - a$. È $\mathcal{P}(X)$ per un insieme $X$ con un elemento, tramite la biiezione che manda $\varnothing$ in 0 e $X$ in 1.
3. I sottoinsiemi $A$ di $\mathbb{N}$ tali che $A$ o $\mathbb{N} \setminus A$ è finito, con le operazioni di $\mathcal{P}(\mathbb{N})$. L'unione, l'intersezione e il complementare di insiemi così sono ancora insiemi di questo tipo (@exr:bool-finite-cofinite).
4. Le formule modulo l'equivalenza, che costruiamo ora.

Sia $V$ un insieme di variabili e $F_V$ l'insieme delle formule con variabili in $V$. L'equivalenza logica è una relazione di equivalenza su $F_V$; scrivi $[\varphi]$ per la classe di $\varphi$ e $\mathcal{L}_V$ per l'insieme quoziente (@def:quotient-set).

::: proposition prop:bool-lindenbaum (L'algebra di Lindenbaum)
Le operazioni $[\varphi] \vee [\psi] = [\varphi \vee \psi]$, $[\varphi] \wedge [\psi] = [\varphi \wedge \psi]$ e $[\varphi]' = [\neg \varphi]$ sono ben definite su $\mathcal{L}_V$. Con $0 = [\bot]$ e $1 = [\neg \bot]$ esse rendono $\mathcal{L}_V$ un'algebra di Boole.
:::

::: proof
Se $\varphi \equiv \varphi_1$ e $\psi \equiv \psi_1$, allora $\varphi \vee \psi \equiv \varphi_1 \vee \psi_1$, poiché il valore di una disgiunzione dipende solo dai valori delle sue parti; lo stesso vale per $\wedge$ e $\neg$. Quindi la classe del risultato non dipende dai rappresentanti scelti. Ogni assioma è un'equivalenza di formule, per esempio $\varphi \wedge \neg \varphi \equiv \bot$, e ogni assioma segue dalle tavole di verità. Infine $\bot \not\equiv \neg \bot$.
:::

::: lean prop:bool-lindenbaum
:::

Questa è l'**algebra di Lindenbaum** di $V$. Per $V = \{p, q\}$ essa ha 16 elementi, uno per ogni funzione booleana di due argomenti (@fig:bool-lindenbaum).

::: figure fig:bool-lindenbaum {fig=f2-bool-lindenbaum width=0.8}
I 16 elementi di $\mathcal{L}_{\{p, q\}}$, una formula per ogni classe, in cinque livelli secondo il numero di righe della tavola con valore 1. Una linea unisce $[\varphi]$ a una $[\psi]$ più in alto quando $\varphi \models \psi$ e la tavola di $\psi$ ha esattamente un 1 in più. In basso c'è $[\bot]$ e in alto $[\neg \bot]$.
:::

## L'ordine e le leggi

::: proposition prop:bool-laws (Leggi dell'algebra di Boole)
In ogni algebra di Boole, per ogni $a, b, c$:

1. $a \vee a = a$ e $a \wedge a = a$;
2. $a \vee 1 = 1$ e $a \wedge 0 = 0$;
3. $a \vee (a \wedge b) = a$ e $a \wedge (a \vee b) = a$;
4. se $a \vee b = 1$ e $a \wedge b = 0$, allora $b = a'$; quindi $a'' = a$, $0' = 1$ e $1' = 0$;
5. $(a \vee b) \vee c = a \vee (b \vee c)$ e $(a \wedge b) \wedge c = a \wedge (b \wedge c)$;
6. $(a \vee b)' = a' \wedge b'$ e $(a \wedge b)' = a' \vee b'$.
:::

::: proof
Per dualità dimostriamo la prima metà di ogni punto. (1) $a = a \vee 0 = a \vee (a \wedge a') = (a \vee a) \wedge (a \vee a') = (a \vee a) \wedge 1 = a \vee a$. (2) $a \vee 1 = (a \vee 1) \wedge (a \vee a') = a \vee (1 \wedge a') = a \vee a' = 1$. (3) $a \vee (a \wedge b) = (a \wedge 1) \vee (a \wedge b) = a \wedge (1 \vee b) = a \wedge 1 = a$, per (2). (4) Abbiamo
$$ b = b \wedge (a \vee a') = (b \wedge a) \vee (b \wedge a') = (a \wedge a') \vee (b \wedge a') = (a \vee b) \wedge a' = 1 \wedge a' = a'. $$
Gli elementi $a'$ e $a$ soddisfano $a' \vee a = 1$ e $a' \wedge a = 0$, quindi $a = a''$. Inoltre $0 \vee 1 = 1$, $0 \wedge 1 = 0$ danno $1 = 0'$. Il punto (5) è l'@exr:bool-huntington. (6) Per (4) basta mostrare $(a \vee b) \vee (a' \wedge b') = 1$ e $(a \vee b) \wedge (a' \wedge b') = 0$. Per (2), (5) e la distributività, il primo è $(a \vee b \vee a') \wedge (a \vee b \vee b') = 1 \wedge 1$, e il secondo è $(a \wedge a' \wedge b') \vee (b \wedge a' \wedge b') = 0 \vee 0$.
:::

::: lean prop:bool-laws
:::

Definisci $a \leq b$ quando $a \wedge b = a$. Per (3), ciò vale esattamente quando $a \vee b = b$. È un ordine parziale: $a \leq a$ per (1), e l'antisimmetria e la transitività seguono dalla commutatività e da (5). In esso, $a \vee b$ è l'estremo superiore di $a$ e $b$, $a \wedge b$ è l'estremo inferiore, $0$ è l'elemento minimo e $1$ è quello massimo. In $\mathcal{P}(X)$ l'ordine è $\subseteq$. In $\mathcal{L}_V$ si ha $[\varphi] \leq [\psi]$ esattamente quando $\varphi \models \psi$, poiché entrambi dicono che $\varphi \wedge \psi \equiv \varphi$. Quindi l'ordine dell'algebra di Lindenbaum è la conseguenza semantica.

## Anelli di Boole

Un'algebra di Boole è anche un anello in cui ogni elemento è uguale al proprio quadrato. La somma è l'analogo della differenza simmetrica di insiemi, e del connettivo $\oplus$, «o esclusivo», di F1.

::: proposition prop:bool-ring (Le algebre di Boole sono anelli)
In un'algebra di Boole $B$, poni $a \oplus b = (a \wedge b') \vee (a' \wedge b)$ e $ab = a \wedge b$. Allora $(B, \oplus, \cdot, 0, 1)$ è un anello commutativo con $aa = a$ e $a \oplus a = 0$ per ogni $a$. Viceversa, in un anello $R$ con $aa = a$ per ogni $a$, le operazioni $a \vee b = a + b + ab$, $a \wedge b = ab$ e $a' = 1 + a$ rendono $R$ un'algebra di Boole quando $0 \neq 1$.
:::

::: lean prop:bool-ring
:::

La dimostrazione è un elenco di calcoli (@exr:bool-ring). In $\mathcal{P}(X)$ la somma è la differenza simmetrica $(A \setminus C) \cup (C \setminus A)$, e in $\mathbf{2}$ è l'addizione modulo 2.

::: check chk:bool-algebras
1. In $\mathcal{P}(\{1, 2, 3\})$, calcola $\{1, 2\} \wedge \{2, 3\}'$ e $\{1\} \oplus \{1, 2\}$.
2. Dimostra $a \wedge (a' \vee b) = a \wedge b$ in ogni algebra di Boole.
3. In $\mathcal{L}_{\{p, q\}}$, vale $[p \wedge q] \leq [p \vee q]$? Vale $[p] \leq [q]$?
:::
