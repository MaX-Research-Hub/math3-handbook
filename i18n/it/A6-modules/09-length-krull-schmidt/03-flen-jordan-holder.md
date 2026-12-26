---
title: Serie di composizione di moduli
source: content/A6-modules/09-length-krull-schmidt/03-flen-jordan-holder.md
source_hash: "fba4b725"
translator: agent
reviewed_by: ""
---

## Moduli semplici e serie di composizione

Un modulo $S$ è *semplice* quando $S \neq 0$ e i suoi unici sottomoduli sono $0$ e $S$. I $\mathbb{Z}$-moduli semplici sono i gruppi $\mathbb{Z}/p$ per $p$ primo, e su un campo $k$ i moduli semplici sono le rette. Il Capitolo 10 studia i moduli semplici. Qui ci serve un solo fatto: per la corrispondenza del @thm:modh-isomorphism-theorems, $M/N$ è semplice esattamente quando $N \neq M$ e nessun sottomodulo sta strettamente tra $N$ e $M$. Allora $N$ è un *sottomodulo massimale* di $M$.

::: definition def:flen-composition-series (Serie di composizione di un modulo)
Una [[composition-series|serie di composizione]] di un modulo $M$ è una catena di sottomoduli
$$ M = M_0 \supset M_1 \supset \dots \supset M_n = 0 $$
in cui ogni fattore $M_{i-1}/M_i$ è semplice. Il numero $n$ è la sua lunghezza, e i fattori sono i [[composition-factor|fattori di composizione]]. Due serie di composizione sono [[equivalent-series|equivalenti]] quando hanno la stessa lunghezza ed esiste una biiezione tra i loro fattori che associa ogni fattore a uno isomorfo.
:::

::: lean def:flen-composition-series
:::

Questa è la @def:jh-composition-series con i sottomoduli al posto dei sottogruppi. Per i $\mathbb{Z}$-moduli, le due definizioni coincidono, poiché ogni sottogruppo di un gruppo abeliano è normale. Una serie di composizione non può essere allungata, poiché nessun sottomodulo sta tra $M_i$ e $M_{i-1}$. Il modulo nullo ha la serie $0$ di lunghezza $0$.

::: example ex:flen-z60 (Due serie di composizione di $\mathbb{Z}/60$)
Scriviamo $(d)$ per il sottogruppo di $\mathbb{Z}/60$ generato da $d$. Due serie di composizione sono
$$ \mathbb{Z}/60 \supset (2) \supset (4) \supset (12) \supset 0 , \qquad \mathbb{Z}/60 \supset (5) \supset (15) \supset (30) \supset 0 . $$
La prima ha i fattori $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/5$, in quest'ordine, e la seconda ha i fattori $\mathbb{Z}/5$, $\mathbb{Z}/3$, $\mathbb{Z}/2$, $\mathbb{Z}/2$. Quindi le due serie sono equivalenti (@fig:flen-jordan-holder).
:::

::: figure fig:flen-jordan-holder {fig=a6-flen-jordan-holder width=0.9}
Due serie di composizione di $\mathbb{Z}/60$, con l'ordine di ciascun sottogruppo. Ogni passo è etichettato con il suo fattore $\mathbb{Z}/p$. Le linee al centro associano ogni fattore della serie di sinistra a un fattore isomorfo della serie di destra.
:::

## Il teorema di Jordan-Hölder

A3 ha dimostrato il teorema di Jordan-Hölder per i gruppi finiti a partire dal lemma di Zassenhaus (@lem:jh-zassenhaus). Per i moduli la stessa dimostrazione funziona, con le somme di sottomoduli al posto dei prodotti di sottogruppi. La diamo per esteso, poiché i moduli possono essere infiniti.

::: lemma lem:flen-zassenhaus (Il lemma di Zassenhaus per i moduli) {lean="none: Mathlib has no Zassenhaus butterfly lemma for modules"}
Siano $A' \subseteq A$ e $B' \subseteq B$ sottomoduli di $M$. Allora
$$ \frac{A' + (A \cap B)}{A' + (A \cap B')} \cong \frac{A \cap B}{(A' \cap B) + (A \cap B')} \cong \frac{B' + (A \cap B)}{B' + (A' \cap B)} . $$
:::

::: proof
Mandiamo $A \cap B$ nel membro di sinistra con $x \mapsto x + A' + (A \cap B')$. Ogni elemento di $A' + (A \cap B)$ è $a + x$ con $a \in A'$ e $x \in A \cap B$, e $a$ va in $0$. Quindi l'applicazione è suriettiva. Il suo nucleo è l'insieme degli $x \in A \cap B$ tali che $x = a + y$ per un certo $a \in A'$ e $y \in A \cap B'$. Allora $a = x - y \in B$, quindi $a \in A' \cap B$. Viceversa, $(A' \cap B) + (A \cap B')$ sta in $A \cap B$ e in $A' + (A \cap B')$. Quindi il nucleo è $(A' \cap B) + (A \cap B')$, e il primo teorema di isomorfismo dà il primo $\cong$. Il secondo $\cong$ è il primo con $A$ e $B$ scambiati.
:::

::: theorem thm:flen-jordan-holder (Jordan-Hölder per i moduli)
Sia $M$ dotato di una serie di composizione di lunghezza $n$.

1. Ogni serie di composizione di $M$ è equivalente a essa.
2. Ogni catena propria $L_0 \supset L_1 \supset \dots \supset L_r$ di sottomoduli di $M$ ha $r \leq n$, e le si possono aggiungere termini fino a ottenere una serie di composizione.
:::

::: proof
Sia $M = M_0 \supset \dots \supset M_n = 0$ una serie di composizione. Per il punto 2, innanzitutto aggiungiamo $M$ in cima e $0$ in fondo alla catena se mancano. Questo non rende $r$ più piccolo. Quindi sia $M = L_0 \supset \dots \supset L_r = 0$ una catena propria. Per $0 \leq i \leq n$ e $0 \leq j \leq r$, poniamo
$$ M_{i,j} = M_{i+1} + (M_i \cap L_j) , \qquad L_{j,i} = L_{j+1} + (L_j \cap M_i) , $$
con $i < n$ nella prima e $j < r$ nella seconda. Allora $M_{i,0} = M_i$, $M_{i,r} = M_{i+1}$, $L_{j,0} = L_j$, $L_{j,n} = L_{j+1}$, e i termini decrescono in $j$ e in $i$. Per il @lem:flen-zassenhaus con $A = M_i$, $A' = M_{i+1}$, $B = L_j$ e $B' = L_{j+1}$,
$$ M_{i,j}/M_{i,j+1} \cong L_{j,i}/L_{j,i+1} \qquad (0 \leq i < n,\ 0 \leq j < r) . $$ {#eq:flen-match}
Quindi la catena degli $M_{i,j}$, un raffinamento degli $M_i$, e la catena degli $L_{j,i}$, un raffinamento degli $L_j$, hanno gli stessi $nr$ fattori a meno di isomorfismo.

Poiché $M_i/M_{i+1}$ è semplice, la catena $M_i = M_{i,0} \supseteq \dots \supseteq M_{i,r} = M_{i+1}$ ha esattamente un passo con fattore non nullo, e quel fattore è $M_i/M_{i+1}$. Quindi il primo raffinamento ha esattamente $n$ fattori non nulli, i fattori di composizione. Per l'@eq:flen-match, anche il secondo raffinamento ha esattamente $n$ fattori non nulli, e sono gli stessi a meno di isomorfismo. Ogni passo $L_j \supset L_{j+1}$ ne fornisce almeno uno, quindi $r \leq n$. Eliminiamo i termini ripetuti dalla catena degli $L_{j,i}$. Si ottiene una catena attraverso tutti gli $L_j$ con $n$ passi, i cui fattori sono isomorfi agli $M_i/M_{i+1}$, quindi sono semplici. Questo è il punto 2. Se gli $L_j$ formano già una serie di composizione, non si aggiunge nulla, quindi $r = n$ e i fattori corrispondono. Questo è il punto 1.
:::

::: lean thm:flen-jordan-holder
:::

## Lunghezza

::: definition def:flen-length (Lunghezza di un modulo)
Un modulo $M$ ha **lunghezza finita** quando possiede una serie di composizione. Allora la **lunghezza di un modulo** $M$, scritta $\ell(M)$, è la lunghezza di una serie di composizione. Se $M$ non ha una serie di composizione, poniamo $\ell(M) = \infty$.
:::

::: lean def:flen-length
:::

La lunghezza è ben definita per il @thm:flen-jordan-holder, e lo sono anche i fattori di composizione, con le loro molteplicità. Per esempio $\ell(\mathbb{Z}/60) = 4$. Un modulo è semplice esattamente quando la sua lunghezza è $1$.

::: theorem thm:flen-finite-length (Lunghezza finita equivale a entrambe le condizioni sulle catene)
Un modulo ha lunghezza finita esattamente quando è noetheriano e artiniano.
:::

::: proof
Se $\ell(M) = n$, ogni catena propria ha al più $n$ passi per il punto 2 del @thm:flen-jordan-holder. Quindi ogni catena si arresta, in entrambe le direzioni.

Ora sia $M$ noetheriano e artiniano, e $M \neq 0$. L'insieme dei sottomoduli diversi da $M$ contiene $0$, quindi ha un elemento massimale $M_1$, e $M/M_1$ è semplice. Se $M_1 \neq 0$, allora $M_1$ è noetheriano per la @prop:flen-extension, e ha un sottomodulo massimale $M_2$ nello stesso modo. Si ottiene una catena $M \supset M_1 \supset M_2 \supset \cdots$ con fattori semplici. Poiché $M$ è artiniano, la catena si arresta, e può arrestarsi solo in $M_n = 0$. Questa è una serie di composizione.
:::

::: lean thm:flen-finite-length
:::

Quindi $\mathbb{Z}$, che non è artiniano, ha lunghezza infinita, e questo dà di nuovo la @prop:jh-z-no-series. Il gruppo $\mathbb{Z}(p^\infty)$, che non è noetheriano, ha anch'esso lunghezza infinita.

::: check chk:flen-jordan-holder
1. Scrivi tutte le serie di composizione di $\mathbb{Z}/12$. Quante sono?
2. Trova una serie di composizione di $\mathbb{Z}/2 \oplus \mathbb{Z}/4$, e i suoi fattori.
3. Sia $V = k^2$ su $k$, con $k$ infinito. Quante serie di composizione ha $V$?
:::
