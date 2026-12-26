---
title: L'algoritmo di Schreier-Sims
source: content/A3-groups/06-symmetric-alternating/07-alt-schreier-sims.md
source_hash: "5aa31a04"
translator: agent
reviewed_by: ""
---

Il gruppo del cubo della @sec:alt-puzzles è generato da sei elementi e ha più di $4 \cdot 10^{19}$ elementi. Nessun computer può elencarli. Eppure un breve programma trova l'ordine del gruppo e verifica se una data permutazione gli appartiene, in circa un secondo. L'idea è di scomporre il gruppo in una catena di stabilizzatori e di contare un'orbita alla volta, usando l'algoritmo delle orbite del Capitolo 4 a ogni passo.

## Catene di stabilizzatori

::: definition def:alt-stabilizer-chain (Catena di stabilizzatori)
Sia $G$ un gruppo di permutazioni di un insieme finito $X$. Una [base]{.idx} di $G$ è un elenco $b_1, \dots, b_k$ di punti di $X$ tale che solo l'identità di $G$ li fissa tutti. La **catena di stabilizzatori** della base è
$$ G = G_0 \geq G_1 \geq \cdots \geq G_k = \{e\} , $$
dove $G_i$ è l'insieme degli elementi di $G$ che fissano $b_1, \dots, b_i$. Quindi $G_i$ è lo stabilizzatore di $b_i$ in $G_{i-1}$. L'orbita di $b_i$ rispetto a $G_{i-1}$ è la $i$-esima [orbita elementare]{.idx} $O_i$.
:::

La @fig:alt-stabilizer-chain mostra una catena per le 24 rotazioni di un cubo, che agiscono sui suoi 8 vertici. Il primo punto della base è il vertice 1 e la sua orbita è composta da tutti e 8 i vertici. Lo stabilizzatore $G_1$ è il gruppo delle tre rotazioni attorno alla diagonale per il vertice 1. Il secondo punto della base è il vertice 2, un vicino del vertice 1, e la sua orbita rispetto a $G_1$ è l'insieme $\{2, 4, 5\}$ dei tre vicini. Una rotazione che fissa i vertici 1 e 2 fissa il cubo, quindi $G_2 = \{e\}$, e $24 = 8 \cdot 3$.

::: figure fig:alt-stabilizer-chain {fig=a3-alt-stabilizer-chain width=0.85}
Una catena di stabilizzatori per le rotazioni del cubo. A sinistra: i punti della base 1 e 2, e l'orbita $\{2, 4, 5\}$ di 2 sotto lo stabilizzatore di 1. A destra: la catena $G \geq G_1 \geq G_{12} = \{e\}$, con le dimensioni delle orbite 8 e 3 sui gradini.
:::

::: proposition prop:alt-chain-order (Ordine da una catena)
Per una catena di stabilizzatori come nella @def:alt-stabilizer-chain,
$$ |G| = |O_1| \cdot |O_2| \cdots |O_k| . $$ {#eq:alt-chain-order}
:::

::: proof
Per il @thm:act-orbit-stabilizer, applicato all'azione di $G_{i-1}$ su $X$, l'indice dello stabilizzatore $G_i$ di $b_i$ in $G_{i-1}$ è $|O_i|$. Quindi $|G_{i-1}| = |O_i| \cdot |G_i|$ per ogni $i$. Moltiplicando queste equazioni per $i = 1, \dots, k$ e usando $|G_k| = 1$ si ottiene l'@eq:alt-chain-order.
:::

Per ogni livello $i$ e ogni punto $y \in O_i$, scegli un elemento $u^{(i)}_y \in G_{i-1}$ con $u^{(i)}_y(b_i) = y$, e poni $u^{(i)}_{b_i} = e$. Questi elementi formano un [trasversale]{.idx} del livello $i$. Il vettore di Schreier dell'@alg:act-orbit li fornisce: la funzione `Transversal` del Capitolo 4 risale il vettore da $y$ a $b_i$ e moltiplica i generatori lungo il percorso.

## Il setaccio

Una catena di stabilizzatori con i suoi trasversali verifica se una permutazione $g$ di $X$ appartiene a $G$. Se $g \in G$, allora $g(b_1)$ è un punto di $O_1$, e $(u^{(1)}_{g(b_1)})^{-1} g$ fissa $b_1$, quindi appartiene a $G_1$. Ripeti questo processo lungo la catena.

::: algorithm alg:alt-sift (Il setaccio)
Ingressi: una catena di stabilizzatori di $G$ con trasversali, e una permutazione $g$ di $X$. Output: se $g \in G$.

1. Poni $h = g$.
2. Per $i = 1, \dots, k$:
   | sia $y = h(b_i)$. Se $y \notin O_i$, fermati: $g \notin G$. Altrimenti sostituisci $h$ con $(u^{(i)}_y)^{-1} h$.
3. Restituisci $g \in G$ esattamente quando $h = e$.
:::

Nel pacchetto `schreiersims` i livelli sono numerati a partire da 0, e il ciclo è il seguente.

```go file=examples/A3/schreiersims/schreiersims.go region=sift
for i := start; i < len(c.Base); i++ {
    y := h[c.Base[i]]
    if !c.inOrbit(i, y) {
        return h, i // h is not in G_i
    }
    u := c.transversal(i, y)
    h = perm.Mul(u.Inv(), h) // now h fixes Base[i]
}
```

Se $g \in G$, allora prima del passo $i$ l'elemento $h$ appartiene a $G_{i-1}$, quindi $h(b_i) \in O_i$, e dopo il passo $h$ fissa $b_i$ e appartiene a $G_i$. Alla fine $h \in G_k = \{e\}$. Viceversa, se la discesa nel setaccio supera tutti i livelli e termina con $h = e$, allora
$$ g = u^{(1)} u^{(2)} \cdots u^{(k)} $$ {#eq:alt-sift-product}
con $u^{(i)}$ l'elemento del trasversale usato al livello $i$, quindi $g \in G$. I fattori nell'@eq:alt-sift-product sono determinati da $g$: $u^{(1)}$ è l'elemento per il punto $g(b_1)$, e così via lungo la catena. Quindi ogni elemento di $G$ ha esattamente una scrittura di questo tipo, e questa è una seconda dimostrazione della @prop:alt-chain-order. La discesa nel setaccio richiede $k$ passi, ciascuno con un prodotto di permutazioni, per quanto grande sia $G$.

## Lemma di Schreier

Per costruire una catena ci servono i generatori di ogni stabilizzatore $G_i$, ma ci vengono dati solo i generatori di $G$. Il lemma di Schreier fornisce i generatori di uno stabilizzatore a partire dai generatori del gruppo e da un trasversale.

::: lemma lem:alt-schreier (Lemma di Schreier)
Sia $H = \langle S \rangle$ un gruppo finito di permutazioni di $X$, sia $b \in X$ e sia $O = H \cdot b$. Per ogni $y \in O$ sia $u_y \in H$ tale che $u_y(b) = y$, con $u_b = e$. Allora lo stabilizzatore $H_b$ è generato dai [generatori di Schreier]{.idx}
$$ u_{s(y)}^{-1}\, s\, u_y \qquad (s \in S,\ y \in O) . $$
:::

::: proof
Ogni generatore di Schreier fissa $b$: $u_y$ porta $b$ in $y$, poi $s$ porta $y$ in $s(y)$, e $u_{s(y)}^{-1}$ riporta $s(y)$ in $b$. Quindi questi elementi appartengono a $H_b$.

Viceversa, sia $h \in H_b$. Poiché $H$ è finito, l'inverso di un generatore è una sua potenza, quindi $h = s_m \cdots s_2 s_1$ con tutti $s_j \in S$. Sia $y_0 = b$ e $y_j = s_j(y_{j-1})$, quindi $y_m = h(b) = b$. Allora
$$ h = \bigl(u_{y_m}^{-1} s_m u_{y_{m-1}}\bigr) \cdots \bigl(u_{y_2}^{-1} s_2 u_{y_1}\bigr) \bigl(u_{y_1}^{-1} s_1 u_{y_0}\bigr) , $$
dato che i fattori interni $u_{y_j} u_{y_j}^{-1}$ si annullano e i fattori esterni sono $u_{y_m}^{-1} = u_b^{-1} = e$ e $u_{y_0} = u_b = e$. Ogni parentesi è un generatore di Schreier, poiché $y_j = s_j(y_{j-1})$.
:::

Per il cubo della @fig:alt-stabilizer-chain con $b = 1$, ci sono 8 punti $y$ e pochi generatori $s$, quindi il lemma fornisce poche decine di generatori di Schreier del gruppo $G_1$ di ordine 3. La maggior parte di essi è $e$, e molti degli altri sono ripetuti. L'algoritmo di Schreier-Sims elimina quelli ridondanti mediante la discesa nel setaccio.

## L'algoritmo

L'algoritmo mantiene un elenco di punti della base $b_1, \dots, b_k$ e, per ogni livello $i$, un insieme $S_i$ di elementi di $G$ che fissano $b_1, \dots, b_{i-1}$. Sia $H_i = \langle S_i \rangle$, con l'orbita $O_i = H_i \cdot b_i$ e il suo trasversale dell'@alg:act-orbit. L'obiettivo è $H_i = G_{i-1}$ per ogni $i$. Diciamo che il livello $i$ è completo quando ogni generatore di Schreier del livello $i$, setacciato attraverso i livelli $i + 1, \dots, k$, termina in $e$.

::: algorithm alg:alt-schreier-sims (Schreier-Sims)
Ingressi: generatori di un gruppo $G$ di permutazioni di $X$. Output: una base e una catena di stabilizzatori di $G$.

1. Scegli i punti della base in modo che ogni generatore sposti qualche punto della base. Sia $S_1$ l'insieme dei generatori, e sia $S_i$ l'insieme dei generatori che fissano $b_1, \dots, b_{i-1}$.
2. Poni $i = k$, l'ultimo livello.
3. Finché $i \geq 1$:
   | se il livello $i$ è completo, diminuisci $i$ di 1. Altrimenti prendi un generatore di Schreier del livello $i$ la cui discesa nel setaccio non termina in $e$, e sia $r \neq e$ il suo residuo, l'elemento $h$ dove la discesa nel setaccio si è fermata, al livello $j > i$. Se $j = k + 1$, cioè la discesa nel setaccio ha superato tutti i livelli, aggiungi un punto spostato da $r$ come nuovo punto della base $b_{k+1}$. Aggiungi $r$ a $S_{i+1}, \dots, S_j$, e poni $i = j$.
4. Restituisci la base e gli insiemi $S_i$.
:::

```go file=examples/A3/schreiersims/schreiersims.go region=schreiersims
i := len(c.Base) - 1
for i >= 0 {
    r, j, ok := c.schreier(i)
    if ok {
        i-- // level i is complete
        continue
    }
    if j == len(c.Base) {
        c.addLevel(moved(r)) // r fixes every base point
    }
    for l := i + 1; l <= j; l++ {
        c.Gens[l] = append(c.Gens[l], r)
        c.update(l)
    }
    i = j
}
```

*Perché funziona.* Il residuo $r$ fissa $b_1, \dots, b_{j-1}$, quindi può essere aggiunto a $S_{i+1}, \dots, S_j$. Quando il ciclo lascia il livello $i$, i livelli $i, \dots, k$ sono completi. Per induzione dal basso, i livelli $i + 1, \dots, k$ formano allora una catena di stabilizzatori di $H_{i+1}$, quindi setacciare attraverso di essi verifica l'appartenenza a $H_{i+1}$. La completezza del livello $i$ afferma che ogni generatore di Schreier appartiene a $H_{i+1}$, quindi lo stabilizzatore di $b_i$ in $H_i$ è contenuto in $H_{i+1}$ per il @lem:alt-schreier. L'altra inclusione vale perché gli elementi di $S_{i+1}$ fissano $b_i$ e appartengono a $H_i$. Quando il ciclo termina, $H_1 = G$ e ogni livello è completo, quindi abbiamo una catena di stabilizzatori di $G$.

*Perché termina.* Un $r$ aggiunto non appartiene a $H_j$ al livello $j$ dove la sua discesa nel setaccio si è fermata, oppure $j = k + 1$ e $H_{k+1}$ era $\{e\}$. Quindi ogni passo rende uno dei gruppi $H_j$ strettamente più grande e nessuno più piccolo. Ci sono al più $|X|$ livelli, poiché i punti della base sono distinti, e ogni $|H_j|$ divide $|G|$. Quindi il ciclo termina.

La funzione `New` del pacchetto `schreiersims` esegue l'algoritmo, e `Order` restituisce il prodotto delle dimensioni delle orbite secondo la @prop:alt-chain-order. `Contains` setaccia una permutazione.

## I rompicapo, calcolati

Il test `TestRubik` costruisce la catena per le sei rotazioni delle facce della @fig:alt-rubik-net. La base ha 18 faccette, e le orbite elementari hanno dimensioni
$$ 24,\ 21,\ 18,\ 15,\ 24,\ 12,\ 9,\ 6,\ 22,\ 20,\ 18,\ 16,\ 14,\ 12,\ 10,\ 8,\ 6,\ 2 . $$
Il loro prodotto è $43\,252\,003\,274\,489\,856\,000$, quindi il limite della @sec:alt-puzzles è l'ordine del gruppo del cubo. Il test setaccia anche la torsione $(1\ 9\ 35)$ e il ribaltamento $(2\ 34)$, e trova che non appartengono al gruppo, come affermano gli invarianti. Come controllo, il test verifica che il commutatore di $U$ e della rotazione della faccia destra arrivi a $e$ nel setaccio. Su un piccolo computer il test dura circa un secondo.

Il test `TestFifteen` prende i nove giri del vuoto attorno ai nove blocchi 2 per 2 della scatola, ciascuno percorso partendo dal posto del vuoto e tornandovi, come nella @sec:alt-puzzles. Ogni giro è un 3-ciclo di tessere. La catena dà l'ordine $15!/2 = 653\,837\,184\,000$. Per la @prop:alt-fifteen-puzzle i giri generano un gruppo di permutazioni pari delle 15 caselle delle tessere, e il suo ordine è $|A_{15}|$, quindi è $A_{15}$. Ogni disposizione pari con il vuoto al suo posto è raggiungibile, mentre quelle dispari non lo sono.

Lo stesso pacchetto verifica fatti più semplici di questo capitolo: $\langle (1\ 2), (1\ 2\ \dots\ n) \rangle$ ha ordine $n!$, i 3-cicli $(1\ 2\ k)$ generano un gruppo di ordine $n!/2$, e il gruppo diedrale ha ordine $2n$, per $n \leq 9$. Le forme moderne dell'algoritmo, con elementi casuali e limiti migliori sul lavoro richiesto, sono oggetto del libro di Seress [@seress2003].

::: check chk:alt-schreier-sims
1. Un gruppo di permutazioni ha una catena di stabilizzatori con dimensioni delle orbite 5, 4, 3. Qual è il suo ordine? Quale gruppo di permutazioni di 5 punti potrebbe essere?
2. Nel cubo della @fig:alt-stabilizer-chain, perché l'orbita del vertice 2 rispetto a $G_1$ non è tutto $\{2, \dots, 8\}$?
3. Nel @lem:alt-schreier, sia $H = \langle (1\ 2\ 3) \rangle$ e $b = 1$, con $u_1 = e$, $u_2 = (1\ 2\ 3)$ e $u_3 = (1\ 3\ 2)$. Calcola i tre generatori di Schreier.
:::
