---
title: Lemma di König
source: content/F2-logic/04-propositional-completeness/06-psc-konig.md
source_hash: "c462e2c2"
translator: agent
reviewed_by: ""
---

La dimostrazione della compattezza nella @sec:psc-compactness passava per le derivazioni. Questa sezione dà una dimostrazione che usa solo assegnazioni. Costruisce l'assegnazione una variabile alla volta, e ha bisogno di un lemma sugli alberi infiniti di stringhe: il lemma di König.

## Alberi di stringhe binarie

Una stringa binaria è una sequenza finita dei simboli $0$ e $1$. La stringa vuota ha lunghezza $0$. Come nella @sec:plf-formulas, una stringa $\sigma$ è un segmento iniziale di $\sigma \tau$. Per una stringa $\sigma$, le stringhe $\sigma 0$ e $\sigma 1$ sono i suoi due figli.

::: definition def:psc-string-tree (Albero di stringhe binarie)
Un **albero di stringhe binarie** è un insieme $T$ di stringhe binarie tale che ogni segmento iniziale di un elemento di $T$ è un elemento di $T$. Gli elementi di $T$ sono i suoi nodi.
:::

::: lean def:psc-string-tree
:::

Quindi un albero non vuoto contiene la stringa vuota, la sua radice. L'insieme di tutte le stringhe binarie è un albero, così come l'insieme delle stringhe di lunghezza al massimo $5$. L'insieme delle stringhe che non contengono $11$ è un albero: un segmento iniziale di una stringa così non contiene $11$. L'insieme $\{1, 10\}$ non è un albero, poiché non contiene la stringa vuota, segmento iniziale di $1$.

::: definition def:psc-infinite-path (Cammino infinito)
Un *cammino infinito* in un albero $T$ di stringhe binarie è una sequenza infinita $b = (b_0, b_1, b_2, \dots)$ di $0$ e $1$ tale che la stringa $b_0 b_1 \dots b_{n - 1}$ appartiene a $T$ per ogni $n$.
:::

::: lean def:psc-infinite-path
:::

Un cammino infinito è una funzione da $\mathbb{N}$ a $\{0, 1\}$ (@def:sequence). Un albero con un cammino infinito è infinito, poiché contiene un segmento iniziale del cammino di ogni lunghezza. Il lemma dà il viceversa.

::: theorem thm:psc-konig (Lemma di König)
Ogni albero infinito di stringhe binarie ha un cammino infinito.
:::

::: proof
Chiamiamo un nodo $\sigma$ di $T$ grande se infiniti elementi di $T$ hanno $\sigma$ come segmento iniziale. La radice è grande, poiché ogni elemento di $T$ ha la stringa vuota come segmento iniziale e $T$ è infinito.

Sia $\sigma$ grande. Ogni elemento di $T$ con segmento iniziale $\sigma$ è $\sigma$ stesso, oppure ha segmento iniziale $\sigma 0$, oppure ha segmento iniziale $\sigma 1$. Si tratta di tre insiemi con unione infinita, e il primo ha un solo elemento. Quindi uno degli altri due è infinito. Supponiamo che sia quello di $\sigma 0$; l'altro caso è uguale. Non è vuoto, e $\sigma 0$ è un segmento iniziale dei suoi elementi, quindi $\sigma 0 \in T$, e $\sigma 0$ è grande. Quindi ogni nodo grande ha un figlio grande.

Definiamo $b_n$ per ricorsione: $b_n = 0$ se $b_0 \dots b_{n - 1} 0$ è grande, e $b_n = 1$ altrimenti. Per induzione su $n$, la stringa $b_0 \dots b_{n - 1}$ è grande per ogni $n$. La stringa vuota è grande, e se $b_0 \dots b_{n - 1}$ è grande, allora uno dei suoi figli è grande, e la ricorsione sceglie un figlio grande. Ogni stringa grande appartiene a $T$, quindi $b$ è un cammino infinito in $T$.
:::

::: lean thm:psc-konig
:::

Il **lemma di König** dice che un albero infinito con ramificazione finita deve essere infinito in profondità lungo un cammino. La @fig:psc-binary-tree mostra l'albero delle stringhe senza $11$, con uno dei suoi cammini infiniti. La dimostrazione non costruisce il cammino in un tempo finito. Per decidere se un nodo è grande, dobbiamo sapere qualcosa su infiniti nodi sotto di esso.

::: figure fig:psc-binary-tree {fig=f2-psc-binary-tree width=0.9}
L'albero delle stringhe binarie che non contengono $11$, disegnato fino a profondità $4$, con $0$ a sinistra e $1$ a destra. Ogni nodo è etichettato con la sua stringa, e le stringhe che contengono $11$ non sono nell'albero (in chiaro). La linea segnata è l'inizio del cammino infinito $0, 1, 0, 1, \dots$. Ogni nodo di questo cammino è grande.
:::

## Compattezza dal lemma di König

Sia $\Gamma$ un insieme di formule nelle variabili $p_0, p_1, \dots$. Leggi una stringa binaria $\sigma = \sigma_0 \dots \sigma_{n - 1}$ come un'assegnazione parziale: assegna a $p_i$ il valore $\sigma_i$ per $i < n$, e non assegna un valore alle altre variabili. Una formula $\varphi$ è decisa da $\sigma$ quando tutte le variabili di $\varphi$ sono tra $p_0, \dots, p_{n - 1}$. Allora $\sigma$ dà a $\varphi$ un valore, per la @prop:plf-coincidence.

*L'albero delle assegnazioni parziali* di $\Gamma$ è l'insieme $T_\Gamma$ delle stringhe $\sigma$ tali che nessuna formula di $\Gamma$ decisa da $\sigma$ ha valore $0$ rispetto a $\sigma$. È un albero: se $\sigma$ è un segmento iniziale di $\tau$, allora ogni formula che $\sigma$ decide è decisa da $\tau$ con lo stesso valore, quindi $\tau \in T_\Gamma$ implica $\sigma \in T_\Gamma$.

::: theorem thm:psc-compactness-konig (Compattezza con il lemma di König)
Ogni insieme finitamente soddisfacibile di formule è soddisfacibile.
:::

::: proof
Sia $\Gamma$ finitamente soddisfacibile. Mostriamo che $T_\Gamma$ ha un nodo di ogni lunghezza $n$. Sia $\Gamma_n$ l'insieme delle formule di $\Gamma$ che le stringhe di lunghezza $n$ decidono. L'insieme $\Gamma_n$ può essere infinito, ma ci sono solo $2^n$ stringhe di lunghezza $n$. Per ogni $\varphi \in \Gamma_n$, sia $S_\varphi$ l'insieme delle stringhe di lunghezza $n$ per cui $\varphi$ ha valore $1$. Ci sono al massimo $2^{2^n}$ insiemi di questo tipo. Scegliamo, per ogni insieme $S$ che compare come qualche $S_\varphi$, una formula $\varphi \in \Gamma_n$ con $S_\varphi = S$, e sia $\Delta$ l'insieme finito delle formule scelte. Allora una stringa di lunghezza $n$ appartiene a tutti gli $S_\varphi$ con $\varphi \in \Gamma_n$ esattamente quando appartiene a tutti gli $S_\varphi$ con $\varphi \in \Delta$. Poiché $\Delta$ è finito, qualche assegnazione $u$ lo soddisfa. La stringa $\sigma = u(p_0) \dots u(p_{n - 1})$ soddisfa $\Delta$, quindi soddisfa $\Gamma_n$. Ogni formula decisa da un segmento iniziale di $\sigma$ appartiene a $\Gamma_n$, quindi $\sigma \in T_\Gamma$.

Quindi $T_\Gamma$ è infinito, e per il @thm:psc-konig esso ha un cammino infinito $b$. Sia $v(p_i) = b_i$. Ogni $\varphi \in \Gamma$ ha un numero finito di variabili, quindi è decisa da $b_0 \dots b_{n - 1}$ per un certo $n$. Questa stringa è in $T_\Gamma$, quindi $\varphi$ non ha valore $0$ per essa, e $\overline{v}(\varphi) = 1$. Quindi $v$ soddisfa $\Gamma$.
:::

::: lean thm:psc-compactness-konig
:::

Per un $\Gamma$ finito l'albero $T_\Gamma$ è un albero di ricerca. Una visita in profondità, dalla radice, scarta un nodo appena una formula è falsa in esso, e si ferma al primo nodo che decide tutte le formule di $\Gamma$. La @fig:psc-partial-assignments mostra la ricerca su un piccolo esempio, e la funzione `Branch` di examples/F2/sat la realizza:

```go file=examples/F2/sat/countermodel.go region=branch
nodes++
for _, g := range at[n] {
    if g.Eval(v) == 0 {
        return false // the node is cut: a formula of Γ is false under it
    }
}
if n == len(vars) {
    return true // a branch of full length
}
for _, b := range []int{0, 1} {
    v[vars[n]] = b
    if walk(n + 1) {
        return true
    }
}
delete(v, vars[n])
return false
```

Qui `at[n]` elenca le formule di $\Gamma$ che sono decise alla profondità $n$ e non prima. Questa è la ricerca dell'algoritmo DPLL senza propagazione unitaria e letterali puri.

::: figure fig:psc-partial-assignments {fig=f2-psc-partial-assignments width=0.8}
L'albero delle assegnazioni parziali di $\Gamma = \{p \vee q, \neg p, q \to r\}$, con le variabili nell'ordine $p$, $q$, $r$. Una croce segna un nodo in cui una formula di $\Gamma$ è falsa, con quella formula accanto. Il nodo $1$ è scartato per $\neg p$, il nodo $00$ da $p \vee q$, e $010$ da $q \to r$. Il ramo $011$ (segnato) soddisfa $\Gamma$. La ricerca visita sei nodi e non entra mai nel sottoalbero di $1$.
:::

## Colorare carte e tassellare il piano

Una *carta* è un insieme di paesi, alcune coppie dei quali sono confinanti. Una colorazione con quattro colori assegna a ogni paese uno dei colori $1$, $2$, $3$, $4$, in modo che paesi confinanti ricevano colori diversi. Il teorema dei quattro colori afferma che ogni carta con un numero finito di paesi, disegnata nel piano con paesi connessi, ha una colorazione con quattro colori. La sua dimostrazione verifica molti casi al calcolatore, e noi non la diamo.

::: example ex:psc-four-colors (Carte infinite)
Prendiamo una carta nel piano con un'infinità numerabile di paesi $C_0, C_1, \dots$. Prendi le variabili $p_{i, c}$ per ogni paese $C_i$ e ogni colore $c \in \{1, 2, 3, 4\}$, che si legge «$C_i$ ha il colore $c$». L'insieme $\Gamma$ contiene, per ogni $i$, la formula $p_{i, 1} \vee p_{i, 2} \vee p_{i, 3} \vee p_{i, 4}$ e le formule $\neg (p_{i, c} \wedge p_{i, d})$ per $c \neq d$. Per ogni coppia di paesi confinanti $C_i$ e $C_j$, $\Gamma$ contiene anche $\neg (p_{i, c} \wedge p_{j, c})$ per ogni $c$. Un sottoinsieme finito di $\Gamma$ menziona un numero finito di paesi. Questi paesi formano una carta finita, che ha una colorazione con quattro colori per il teorema dei quattro colori, e questa colorazione soddisfa il sottoinsieme. Per compattezza $\Gamma$ è soddisfacibile, e un'assegnazione che lo soddisfa colora l'intera carta.
:::

Una tessera è un quadrato unitario con un colore su ciascuno dei suoi quattro lati. Fissa un insieme finito di tessere. Le celle sono i quadrati unitari con vertici in $\mathbb{Z}^2$, e diamo a ogni cella un nome dal suo vertice in basso a sinistra $(x, y)$. Una tassellazione di una regione del piano mette una copia di una tessera su ogni cella della regione, senza rotazioni. Due celle con un lato in comune devono avere lo stesso colore su quel lato. La @fig:psc-tiles mostra un insieme di tre tessere e una tassellazione di un quadrato.

::: proposition prop:psc-tiling (Tassellare il piano)
Supponiamo che un insieme finito di tessere tasselli ogni quadrato di $n \times n$ celle, per ogni $n \geq 1$. Allora tassella tutto il piano.
:::

::: proof
Siano le tessere $t_1, \dots, t_k$. Prendiamo una variabile $p_{x, y, j}$ per ogni cella $(x, y)$ e ogni $j \leq k$, che si legge «la cella $(x, y)$ porta $t_j$». L'insieme $\Gamma$ contiene, per ogni cella $(x, y)$:

1. $p_{x, y, 1} \vee \dots \vee p_{x, y, k}$, e $\neg (p_{x, y, i} \wedge p_{x, y, j})$ per $i \neq j$;
2. $\neg (p_{x, y, i} \wedge p_{x + 1, y, j})$ quando il lato destro di $t_i$ e il lato sinistro di $t_j$ hanno colori diversi;
3. $\neg (p_{x, y, i} \wedge p_{x, y + 1, j})$ quando il lato superiore di $t_i$ e il lato inferiore di $t_j$ hanno colori diversi.

Un'assegnazione che lo soddisfa è una tassellazione del piano. Un sottoinsieme finito di $\Gamma$ menziona un numero finito di celle, e queste sono contenute in un quadrato di $n \times n$ celle per un certo $n$. Una tassellazione di quel quadrato, spostata nella posizione giusta, soddisfa il sottoinsieme. Per compattezza $\Gamma$ è soddisfacibile.
:::

::: figure fig:psc-tiles {fig=f2-psc-tiles width=0.95}
A sinistra: un insieme di tre tessere, ciascuna con un colore su ogni lato. A destra: una tassellazione di un quadrato di $4 \times 4$ celle con queste tessere. Lungo ogni lato interno le due celle hanno lo stesso colore. Per la @prop:psc-tiling, un insieme di tessere che tassella tutti i quadrati di questo tipo tassella il piano.
:::

Nella dimostrazione le tassellazioni dei quadrati non devono accordarsi tra loro: una tassellazione del quadrato $10 \times 10$ non deve per forza estendere quella scelta per il quadrato $5 \times 5$. La compattezza trova una tassellazione del piano, e il lemma di König spiega come. Le tassellazioni dei quadrati di lato $1, 3, 5, \dots$ centrati in $(0, 0)$ formano un albero con ramificazione finita, e un cammino infinito è una tassellazione del piano. Nessun algoritmo decide, per ogni insieme finito di tessere, se esso tassella il piano. F5 tratta queste domande nella teoria della calcolabilità.

::: check chk:psc-konig
1. L'insieme delle stringhe binarie con al più due simboli $1$ è un albero? Ha un cammino infinito?
2. Nella @fig:psc-partial-assignments, quale nodo visita la ricerca dopo $00$?
3. Perché la carta dell'@ex:psc-four-colors richiede che i paesi siano numerabili, nella nostra dimostrazione?
:::
