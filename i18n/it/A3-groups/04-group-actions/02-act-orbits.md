---
title: Orbite e stabilizzatori
source: content/A3-groups/04-group-actions/02-act-orbits.md
source_hash: "b92e18e0"
translator: agent
reviewed_by: ""
---

Ruota il piano di un quarto di giro attorno all'origine e osserva i punti di una griglia. Il punto $(2, 1)$ va in $(-1, 2)$, poi in $(-2, -1)$, poi in $(1, -2)$, e torna al punto di partenza. Questi quattro punti sono quelli che $(2, 1)$ può raggiungere, e i 25 punti della griglia si dividono in insiemi di questo tipo (@fig:act-grid-orbits).

::: figure fig:act-grid-orbits {fig=a3-act-grid-orbits width=0.5}
Il gruppo generato dal quarto di giro attorno all'origine agisce sui 25 punti $(x, y)$ con $|x|, |y| \leq 2$. I punti di un colore formano un'orbita. L'origine è un'orbita con un solo punto, e gli altri 24 punti formano sei orbite di quattro punti ciascuna. Il quadrato tratteggiato unisce l'orbita di $(2, 1)$.
:::

## Orbite

::: definition def:act-orbit (Orbita)
Sia $G$ un gruppo che agisce su $X$ e sia $x \in X$. L'**orbita** di $x$ è l'insieme
$$ G \cdot x = \{ g \cdot x : g \in G \} $$
dei punti a cui un elemento di $G$ manda $x$.
:::

::: proposition prop:act-orbits-partition (Le orbite formano una partizione)
Sia $G$ un gruppo che agisce su $X$. La relazione $x \sim y$ quando $y = g \cdot x$ per un certo $g \in G$ è una [[equivalence-relation|relazione di equivalenza]], e le sue classi sono le orbite. Quindi le orbite formano una [[partition|partizione]] di $X$: ogni punto appartiene a esattamente un'orbita.
:::

::: proof
La relazione è riflessiva, poiché $x = e \cdot x$. È simmetrica: se $y = g \cdot x$, allora $x = g^{-1} \cdot y$. È transitiva: se $y = g \cdot x$ e $z = h \cdot y$, allora $z = (hg) \cdot x$. La classe di $x$ è l'insieme di tutti i $g \cdot x$, cioè l'orbita $G \cdot x$. Le classi di una relazione di equivalenza formano una partizione (@thm:equivalence-partition).
:::

La dimostrazione usa ogni assioma di gruppo una volta: l'identità per la riflessività, gli inversi per la simmetria e i prodotti per la transitività. Le classi laterali di un sottogruppo sono un caso particolare. Il sottogruppo $H$ agisce su $G$ tramite $h \cdot x = xh^{-1}$ (@pit:act-right-multiplication), e l'orbita di $x$ è la classe laterale sinistra $xH$. Quindi la @prop:act-orbits-partition dimostra di nuovo la @prop:cos-cosets-partition.

## Stabilizzatori e punti fissi

::: definition def:act-stabilizer (Stabilizzatore)
Sia $G$ un gruppo che agisce su $X$ e sia $x \in X$. Lo **stabilizzatore** di $x$ è l'insieme
$$ G_x = \{ g \in G : g \cdot x = x \} $$
degli elementi che fissano $x$.
:::

::: proposition prop:act-stabilizer-subgroup (Gli stabilizzatori sono sottogruppi)
Sia $G$ un gruppo che agisce su $X$. Allora:

1. ogni stabilizzatore $G_x$ è un sottogruppo di $G$;
2. per $g \in G$, lo stabilizzatore di $g \cdot x$ è $g G_x g^{-1}$.
:::

::: proof
1. $e \cdot x = x$, quindi $e \in G_x$. Se $g, h \in G_x$, allora $(gh) \cdot x = g \cdot (h \cdot x) = g \cdot x = x$, e $g^{-1} \cdot x = g^{-1} \cdot (g \cdot x) = x$. Quindi $G_x$ è un sottogruppo per la @prop:cos-subgroup-test.
2. Questa parte è l'@exr:act-stabilizer-conjugate.
:::

Quindi i punti della stessa orbita hanno stabilizzatori coniugati. Gli stabilizzatori dei punti di orbite diverse possono essere gruppi diversi, come mostrano gli esempi seguenti.

::: definition def:act-fixed-points (Punti fissi e azioni transitive)
Sia $G$ un gruppo che agisce su $X$.

1. Per $g \in G$, l'**insieme dei punti fissi** di $g$ è $X^g = \{ x \in X : g \cdot x = x \}$. L'insieme dei punti fissati da ogni elemento di $G$ è $X^G$.
2. L'azione è **transitiva** quando c'è una sola orbita, cioè quando per ogni $x, y \in X$ esiste un $g \in G$ tale che $g \cdot x = y$.
:::

Un punto $x$ appartiene a $X^G$ esattamente quando la sua orbita è $\{x\}$, oppure quando $G_x = G$. Il nucleo dell'azione è l'intersezione di tutti gli stabilizzatori.

::: example ex:act-orbit-examples (Orbite e stabilizzatori)
1. I quarti di giro sulla griglia (@fig:act-grid-orbits): le orbite hanno 1 oppure 4 punti. Lo stabilizzatore dell'origine è tutto il gruppo, e lo stabilizzatore di qualsiasi altro punto è $\{e\}$. L'insieme dei punti fissi del mezzo giro è l'origine.
2. L'azione di $S_n$ su $\{1, \dots, n\}$ è transitiva. Lo stabilizzatore di $n$ è l'insieme delle permutazioni che fissano $n$, una copia di $S_{n - 1}$.
3. Il sottogruppo $\langle (1\ 2), (3\ 4\ 5) \rangle$ di $S_5$ ha le due orbite $\{1, 2\}$ e $\{3, 4, 5\}$ su $\{1, \dots, 5\}$.
4. L'azione di $\mathrm{GL}_n(\mathbb{R})$ su $\mathbb{R}^n$ ha due orbite: $\{\mathbf{0}\}$, e l'insieme di tutti i vettori non nulli, poiché ogni vettore non nullo è la prima colonna di una qualche matrice invertibile. Lo stabilizzatore di $\mathbf{e}_1$ è l'insieme delle matrici invertibili la cui prima colonna è $\mathbf{e}_1$.
5. L'azione di $G$ su sé stesso per moltiplicazione a sinistra è transitiva, poiché $(yx^{-1}) \cdot x = y$. Ogni stabilizzatore è $\{e\}$, poiché $gx = x$ dà $g = e$.
6. L'azione di $G$ sulle classi laterali sinistre di $H$ è transitiva, poiché $(ba^{-1}) \cdot aH = bH$. Lo stabilizzatore della classe $H$ è $H$ stesso, e lo stabilizzatore di $aH$ è $aHa^{-1}$.
7. Nell'azione di $G$ su sé stesso per coniugio, l'orbita di $x$ è l'insieme dei suoi coniugati, e lo stabilizzatore di $x$ è l'insieme dei $g$ con $gx = xg$. I punti fissi sono gli elementi del centro. La @sec:act-class-equation studia questa azione.
:::

## Un programma per le orbite

Per trovare l'orbita di $x$ rispetto al gruppo generato da alcune permutazioni, non è necessario elencare il gruppo. Si parte da $x$ e si applicano i generatori finché compaiono punti nuovi. Ogni elemento del gruppo è una parola nei generatori e nei loro inversi (@prop:cos-words). In un gruppo finito l'inverso di $s$ è una potenza $s^{m - 1}$, dove $m$ è l'ordine di $s$, quindi le parole nei generatori raggiungono ogni punto $g \cdot x$, e la ricerca trova l'orbita intera. Lungo il cammino si registra, per ogni nuovo punto, il generatore che lo ha raggiunto e il punto da cui proviene. Questa registrazione è il vettore di Schreier.

::: algorithm alg:act-orbit (Orbita e vettore di Schreier)
Ingressi: generatori $s_1, \dots, s_k$ di un gruppo di permutazioni di $X$, e un punto $x$. Output: l'orbita $G \cdot x$, e per ogni suo punto $y \neq x$ un indice di generatore $\mathrm{gen}(y)$ e un punto $\mathrm{from}(y)$ con $s_{\mathrm{gen}(y)}(\mathrm{from}(y)) = y$.

1. Metti $x$ nell'elenco $O$ e segnalo come visto.
2. Prendi a turno i punti $y$ di $O$. Per ogni generatore $s_j$:
   | se $z = s_j(y)$ non è stato visto, segnalo come visto, poni $\mathrm{gen}(z) = j$ e $\mathrm{from}(z) = y$, e aggiungi $z$ in fondo a $O$.
3. Fermati quando ogni punto di $O$ è stato preso in esame. Restituisci $O$.
:::

```go file=examples/A3/orbit/orbit.go region=orbit
seen := make([]bool, n)
seen[x] = true
orbit = []int{x}
for next := 0; next < len(orbit); next++ {
    y := orbit[next]
    for k, s := range gens {
        z := s[y] // the generator s moves y to z
        if !seen[z] {
            seen[z] = true
            gen[z], from[z] = k, y
            orbit = append(orbit, z)
        }
    }
}
```

Il programma esegue al più $k|X|$ passi, per quanto grande sia il gruppo. Il vettore di Schreier fornisce, per ogni punto $y$ dell'orbita, un elemento $u_y$ del gruppo con $u_y \cdot x = y$: segui $\mathrm{from}$ a ritroso da $y$ a $x$ e moltiplica i generatori lungo il cammino. La funzione `Transversal` del pacchetto fa questo. Il Capitolo 6 usa questi elementi per trovare i generatori dello stabilizzatore, il primo passo del metodo di Schreier-Sims per l'ordine di un gruppo di permutazioni.

::: check chk:act-orbits
1. Trova le orbite di $\langle (1\ 3)(2\ 4\ 5) \rangle$ su $\{1, \dots, 6\}$.
2. Per l'azione di $D_4$ sugli angoli di un quadrato, trova lo stabilizzatore dell'angolo 1 e dell'angolo 2, e verifica il punto 2 della @prop:act-stabilizer-subgroup con $g = r$.
3. L'azione di $D_4$ sugli angoli è transitiva? È transitiva l'azione di $\langle r^2 \rangle$?
:::
