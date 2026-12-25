---
title: Il teorema di Church
source: content/F5-computability/07-reductions/06-rice-church.md
source_hash: "377ab2de"
translator: agent
reviewed_by: ""
---

Nel 1928 Hilbert e Ackermann chiesero un metodo che decidesse se un enunciato della logica del primo ordine è valido, e lo chiamarono il problema fondamentale della logica matematica, l'*Entscheidungsproblem*. F2 afferma che un tale metodo non esiste, come nel **teorema di Church** (@thm:henk-church), e rimanda la dimostrazione a questo volume. La dimostrazione scrive l'esecuzione di una macchina come un enunciato.

## L'esecuzione come enunciato

Sia $M$ una macchina a nastro a senso unico, con celle $0, 1, 2, \dots$ e un movimento a sinistra sulla cella $0$ che lascia la testina lì. Per il @thm:turm-one-way, ogni macchina ha una macchina a senso unico che si ferma sugli stessi ingressi. Il linguaggio $\mathcal{L}_M$ ha una costante $0$ e un simbolo di funzione unario $S$. Per ogni stato $q$ e ogni simbolo $a$ del nastro ha simboli di relazione binari $\mathsf{Q}_q$ e $\mathsf{C}_a$. Nella struttura prevista l'universo è $\mathbb{N}$ e $S$ è $n \mapsto n + 1$. Lì $\mathsf{Q}_q(t, x)$ dice «dopo $t$ passi lo stato è $q$ e la testina è sulla cella $x$», e $\mathsf{C}_a(t, x)$ dice «dopo $t$ passi la cella $x$ contiene $a$». Il numerale $\bar{n}$ è $S$ applicato $n$ volte a $0$, come in F2.

Per un ingresso $w = a_0 \cdots a_{n - 1}$, l'enunciato $\sigma_w$ è $(\alpha \wedge \iota \wedge \rho) \to \eta$, costruito da quattro parti.

1. $\alpha$ dice che $S$ è iniettiva e non vale mai $0$:
$$ \forall x \, \forall y \, (S(x) = S(y) \to x = y) \wedge \forall x \, \neg (S(x) = 0). $$
2. $\iota$ descrive l'inizio: $\mathsf{Q}_{q_0}(0, 0)$, le formule $\mathsf{C}_{a_j}(0, \bar{j})$ per $j < n$, e
$$ \forall y \, (\neg (y = \bar{0}) \wedge \cdots \wedge \neg (y = \overline{n - 1}) \to \mathsf{C}_{\sqcup}(0, y)). $$
3. $\rho$ è la congiunzione di una formula per ogni riga di $M$. Sia $F(t, x)$ la formula che dice che ogni cella diversa da $x$ mantiene il suo simbolo:
$$ F(t, x) = \forall y \, \Bigl( \neg (y = x) \to \bigwedge_{c} \bigl( \mathsf{C}_c(t, y) \to \mathsf{C}_c(S(t), y) \bigr) \Bigr), $$
con $c$ che varia sui simboli del nastro. Una riga $q, a \mapsto b, \mathrm{R}, p$ dà
$$ \forall t \, \forall x \, \bigl( \mathsf{Q}_q(t, x) \wedge \mathsf{C}_a(t, x) \to \mathsf{Q}_p(S(t), S(x)) \wedge \mathsf{C}_b(S(t), x) \wedge F(t, x) \bigr). $$
Una riga $q, a \mapsto b, \mathrm{L}, p$ dà
$$ \forall t \, \forall x \, \bigl( \mathsf{Q}_q(t, S(x)) \wedge \mathsf{C}_a(t, S(x)) \to \mathsf{Q}_p(S(t), x) \wedge \mathsf{C}_b(S(t), S(x)) \wedge F(t, S(x)) \bigr), $$
e una seconda formula per la testina sulla cella $0$, dove la testina resta:
$$ \forall t \, \bigl( \mathsf{Q}_q(t, 0) \wedge \mathsf{C}_a(t, 0) \to \mathsf{Q}_p(S(t), 0) \wedge \mathsf{C}_b(S(t), 0) \wedge F(t, 0) \bigr). $$
4. $\eta$ dice che la macchina si ferma a un certo momento: è $\exists t \, \exists x \, \bigvee (\mathsf{Q}_q(t, x) \wedge \mathsf{C}_a(t, x))$, sulle coppie $q, a$ per cui $M$ non ha riga.

L'enunciato $\sigma_w$ si calcola da $M$ e $w$ scrivendo queste parti. La @fig:rice-tableau mostra l'esecuzione che essa descrive, come una tabella con una riga per ogni istante.

::: figure fig:rice-tableau {fig=f5-rice-tableau width=1.0}
L'esecuzione dell'alacre castoro a due stati come macchina a senso unico, in una tabella: la riga $t$ mostra le celle dopo $t$ passi, con lo stato sopra la testina. Nella struttura prevista, $\mathsf{C}_a(t, x)$ vale quando la cella nella riga $t$ e colonna $x$ contiene $a$, e $\mathsf{Q}_q(t, x)$ quando la testina è lì nello stato $q$. Come macchina a senso unico si ferma dopo $4$ passi, non $6$, poiché il suo movimento a sinistra sulla cella $0$ lascia la testina lì. Le frecce mostrano ciò che la formula di $\rho$ per la testina sulla cella $0$ dice sul passo da $t = 2$ a $t = 3$. Nella riga $4$, lo stato $H$ non ha riga, quindi $\eta$ vale.
:::

::: proposition prop:rice-tableau-sentence (Valido esattamente quando la macchina si ferma) {lean="none: the proof needs a first order sentence that describes the runs of a machine, and it is long"}
$\sigma_w$ è valido esattamente quando l'esecuzione di $M$ su $w$ si ferma.
:::

::: proof
Supponiamo che l'esecuzione si fermi dopo $T$ passi. Siano $q_t$, $\tau_t$ e $i_t$ lo stato, il nastro e la testina dopo $t$ passi. Sia $\mathfrak{A}$ una struttura per $\mathcal{L}_M$ che soddisfa $\alpha$, $\iota$ e $\rho$. Per $\alpha$, $\bar{m}$ e $\bar{n}$ hanno valori diversi in $\mathfrak{A}$ quando $m \ne n$, per induzione sul minore dei due. Dimostriamo per induzione su $t \le T$ che
$$ \mathfrak{A} \models \mathsf{Q}_{q_t}(\bar{t}, \bar{i_t}) \quad \text{e} \quad \mathfrak{A} \models \mathsf{C}_{\tau_t(x)}(\bar{t}, \bar{x}) \text{ per ogni cella } x. $$
Per $t = 0$ questa è $\iota$, poiché il valore di $\bar{x}$ per $x \ge n$ è diverso da quelli di $\bar{0}, \dots, \overline{n - 1}$. Per il passo da $t$ a $t + 1$, applichiamo la formula di $\rho$ per la riga che $M$ utilizza, con $\bar{t}$ per $t$ e il numerale della posizione della testina. Dà il nuovo stato e la nuova testina, il nuovo simbolo sotto la testina e, attraverso $F$ e i valori distinti dei numerali, il vecchio simbolo in ogni altra cella. Per $t = T$ la coppia $q_T, \tau_T(i_T)$ non ha riga, quindi $\eta$ vale con $\bar{T}$ e $\bar{i_T}$. Quindi ogni struttura soddisfa $\sigma_w$.

Supponiamo che l'esecuzione non si fermi. Prendiamo la struttura prevista con universo $\mathbb{N}$ e con $\mathsf{Q}_q$ e $\mathsf{C}_a$ letti dall'esecuzione, che prosegue per ogni $t$. Essa soddisfa $\alpha$ e $\iota$. Soddisfa ogni formula di $\rho$: se valgono $\mathsf{Q}_q(t, x)$ e $\mathsf{C}_a(t, x)$, allora dopo $t$ passi la macchina è nello stato $q$ sulla cella $x$, leggendo $a$, e la riga per $q, a$ descrive il passo $t + 1$. Non soddisfa $\eta$, poiché in nessun momento la macchina incontra una coppia senza riga. Quindi $\sigma_w$ è falso in essa, e non è valido.
:::

::: theorem thm:rice-church (Church, Turing) {lean="none: the statement uses a numbering of first order sentences, which Mathlib does not have"}
Esiste un linguaggio finito $\mathcal{L}$ tale che l'insieme degli enunciati validi di $\mathcal{L}$ non è decidibile, e $K$ è m-riducibile ad esso. Ciò dimostra il @thm:henk-church.
:::

::: proof
Sia $M$ una macchina a senso unico che si ferma su $1^e$ esattamente quando $e \in K$, dalla macchina $M_K$ del @thm:rice-pcp e del @thm:turm-one-way. L'applicazione $e \mapsto \sigma_{1^e}$, con gli enunciati codificati da numeri, è calcolabile, e per la @prop:rice-tableau-sentence riduce $K$ all'insieme degli enunciati validi del linguaggio finito $\mathcal{L}_M$.
:::

Il linguaggio richiede solo simboli di relazione binari, un simbolo di funzione unario e una costante. La dimostrazione di Church del 1936 passò per il λ-calcolo, e quella di Turing, nello stesso anno, per le sue macchine.

## Dimostrazioni e loro ricerca

Il teorema di Church non rende difficili da controllare le dimostrazioni. Per la @prop:henk-listable un programma elenca gli enunciati validi, eseguendo un verificatore su ogni stringa. Controllare una data dimostrazione è decidibile, e un assistente di dimostrazione come Lean fa esattamente questo. Trovare una dimostrazione è la parte difficile. Un programma che cerca una dimostrazione di $\sigma$ si ferma quando $\sigma$ è valido, ma finché non si è fermato non si può sapere se $\sigma$ non è valido o se la dimostrazione è lunga. Con la @prop:henk-listable, il teorema mostra che gli enunciati non validi non possono essere elencati. Il Capitolo 8 nomina questi due tipi di insiemi.

::: check chk:rice-church
1. Perché $\alpha$ ha bisogno di $\neg (S(x) = 0)$? Dai una struttura con un solo elemento che soddisfa il resto di $\alpha$.
2. Scrivi la formula di $\rho$ per la riga $A, \sqcup \mapsto 1, \mathrm{R}, B$ dell'alacre castoro.
3. Senza $F$, $\sigma_w$ sarebbe ancora valido per una macchina che si ferma? Sarebbe ancora non valido per una che non si ferma?
:::
