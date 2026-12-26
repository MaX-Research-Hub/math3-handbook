---
title: Sistemi di funzioni iterate
source: content/N3-real-analysis/08-contractions/06-cmap-fractals.md
source_hash: "daa00c58"
translator: agent
reviewed_by: ""
---

L'insieme di Cantor del Capitolo 4 è formato da due copie di se stesso, ciascuna grande un terzo. Molti altri insiemi sono unioni di copie più piccole di se stessi, e il principio delle contrazioni li costruisce tutti. I punti dello spazio sono ora insiemi, quindi abbiamo bisogno anzitutto di una distanza tra insiemi.

## La distanza di Hausdorff

Sia $(X, d)$ uno spazio metrico e sia $\mathcal{K}(X)$ l'insieme dei sottoinsiemi non vuoti e compatti di $X$. Per $A \subseteq X$ e $\varepsilon \ge 0$, sia $A_\varepsilon = \{ x \in X : d(x, A) \le \varepsilon \}$ l'insieme dei punti a distanza al più $\varepsilon$ da $A$, dove $d(x, A)$ è la distanza da un punto a un insieme (@def:ms-distance-to-set).

::: definition def:cmap-hausdorff-distance (Distanza di Hausdorff)
La **distanza di Hausdorff** di $A, B \in \mathcal{K}(X)$ è
$$ d_H(A, B) = \max \Big( \sup_{a \in A} d(a, B), \ \sup_{b \in B} d(b, A) \Big) . $$
:::

::: lean def:cmap-hausdorff-distance
:::

Quindi $d_H(A, B) \le \varepsilon$ esattamente quando $A \subseteq B_\varepsilon$ e $B \subseteq A_\varepsilon$. Una sola inclusione non basta. Nella @fig:cmap-hausdorff-distance il disco è vicino al segmento, mentre un estremo del segmento è lontano dal disco.

::: figure fig:cmap-hausdorff-distance {fig=n3-cmap-hausdorff-distance width=0.7}
Il disco unitario $A$ e il segmento $B$ da $(-0.8, 0)$ a $(2.8, 0)$, con gli intorni $A_\varepsilon$ e $B_\varepsilon$ per $\varepsilon = 1.1$. L'insieme $B_\varepsilon$ contiene $A$, ma $A_\varepsilon$ non contiene la parte destra di $B$, quindi $d_H(A, B) > 1.1$. La distanza è $1.8$, la lunghezza del segmento tratteggiato dall'estremo destro di $B$ al punto di $A$ più vicino.
:::

::: proposition prop:cmap-hausdorff-metric (La distanza di Hausdorff è una metrica)
La distanza di Hausdorff è una metrica su $\mathcal{K}(X)$.
:::

::: proof
Gli insiemi compatti sono limitati (@prop:cpt-closed-bounded), quindi $d_H(A, B)$ è finita. È simmetrica per la sua definizione. Se $d_H(A, B) = 0$, allora $d(a, B) = 0$ per ogni $a \in A$. Quindi $a$ appartiene alla chiusura di $B$, che è $B$. Allo stesso modo $B \subseteq A$, dunque $A = B$.

Per la disuguaglianza triangolare, siano $A, B, C \in \mathcal{K}(X)$ e $a \in A$. Per il @cor:mcont-nearest-point esiste un $b \in B$ tale che $d(a, b) = d(a, B)$. Allora
$$ d(a, C) \le d(a, b) + d(b, C) \le d_H(A, B) + d_H(B, C) . $$
La stima per $d(c, A)$ con $c \in C$ è analoga, con i ruoli di $A$ e $C$ scambiati.
:::

::: lean prop:cmap-hausdorff-metric
:::

::: example ex:cmap-hausdorff-cantor (Gli stadi dell'insieme di Cantor)
Sia $C_n$ lo stadio $n$ dell'insieme di Cantor $C$ (@def:cpt-cantor-set). Ciascun punto di $C_n$ appartiene a un intervallo di $C_n$ di lunghezza $3^{-n}$, i cui estremi appartengono a $C$, quindi $d(x, C) \le \tfrac12 3^{-n}$. Poiché $C \subseteq C_n$, ciò dà $d_H(C_n, C) \le \tfrac12 3^{-n}$, e $C_n \to C$ in $\mathcal{K}(\mathbb{R})$. D'altra parte, $d_H(C_n, [0, 1]) = \tfrac16$ per ogni $n \ge 1$: il punto $\tfrac12$ dista $\tfrac16$ da $C_n$, e nessun punto di $[0, 1]$ è più lontano.
:::

Hausdorff definì questa distanza nel suo libro del 1914 [@hausdorff1914]. La sua proprietà principale è quella che ci serve per il principio delle contrazioni.

::: theorem thm:cmap-hausdorff-complete (Gli insiemi compatti formano uno spazio completo)
Se $X$ è completo, allora $\mathcal{K}(X)$ con la distanza di Hausdorff è completo.
:::

::: proof
Sia $(A_n)$ una successione di Cauchy in $\mathcal{K}(X)$. Una successione di Cauchy con una sottosuccessione convergente converge allo stesso limite, per la disuguaglianza triangolare. Quindi possiamo passare a una sottosuccessione e supporre $d_H(A_k, A_{k+1}) < 2^{-k}$ per ogni $k$. Allora $d_H(A_k, A_j) < 2^{1-k}$ per $j > k$. Sia
$$ A = \{ x \in X : d(x, A_k) \to 0 \text{ per } k \to \infty \} . $$

*Passo 1: ogni punto di $A_k$ è vicino ad $A$.* Sia $x_k \in A_k$. Poiché $d(x_k, A_{k+1}) < 2^{-k}$, esiste un $x_{k+1} \in A_{k+1}$ con $d(x_k, x_{k+1}) < 2^{-k}$. Procediamo allo stesso modo. Per la @prop:cmpl-geometric-steps la successione $(x_j)_{j \ge k}$ è di Cauchy e ha un limite $x$ con $d(x_k, x) \le 2^{1-k}$. Poiché $d(x, A_j) \le d(x, x_j) \to 0$, il punto $x$ appartiene ad $A$. Quindi $A$ non è vuoto, e $d(y, A) \le 2^{1-k}$ per ogni $y \in A_k$.

*Passo 2: ogni punto di $A$ è vicino ad $A_k$.* Sia $x \in A$ e $j > k$. Per un punto $z \in A_j$ più vicino a $x$, $d(z, A_k) \le d_H(A_j, A_k) < 2^{1-k}$, quindi $d(x, A_k) \le d(x, A_j) + 2^{1-k}$. Per $j \to \infty$: $d(x, A_k) \le 2^{1-k}$. Con il passo 1, $d_H(A_k, A) \le 2^{1-k}$, una volta che sappiamo che $A$ è compatto.

*Passo 3: $A$ è compatto.* La funzione $x \mapsto d(x, A_k)$ è lipschitziana con costante $1$ (@prop:ms-distance-to-set-lipschitz). Sia $y_m \in A$ con $y_m \to y$. Allora $d(y, A_k) \le d(y, y_m) + d(y_m, A_k) \le d(y, y_m) + 2^{1-k}$ per il passo 2, quindi $d(y, A_k) \to 0$ e $y \in A$. Dunque $A$ è chiuso, e completo per il @thm:cmpl-closed-subspace. Dato $\varepsilon > 0$, prendiamo $k$ con $2^{1-k} < \varepsilon$ e una $\varepsilon$-rete finita $N$ dell'insieme compatto $A_k$. Ogni punto di $A$ è a distanza al più $2^{1-k}$ da $A_k$ per il passo 2, quindi a distanza minore di $2\varepsilon$ da $N$. Dunque $A$ è totalmente limitato, e compatto per il @cor:cpt-closed-totally-bounded. Per i passi 1 e 2, $d_H(A_k, A) \le 2^{1-k} \to 0$.
:::

::: lean thm:cmap-hausdorff-complete
:::

## Sistemi di funzioni iterate

::: definition def:cmap-ifs (Sistema di funzioni iterate)
Sia $X$ uno spazio metrico completo. Un **sistema di funzioni iterate** su $X$ è un elenco finito $f_1, \dots, f_m$ di contrazioni di $X$. Il suo operatore di Hutchinson associa a un insieme $A \subseteq X$ l'insieme
$$ H(A) = f_1(A) \cup f_2(A) \cup \cdots \cup f_m(A) . $$
:::

::: lean def:cmap-ifs
:::

::: theorem thm:cmap-hutchinson (Teorema di Hutchinson)
Sia $f_1, \dots, f_m$ un sistema di funzioni iterate su uno spazio metrico completo $X$, con costanti di contrazione $L_1, \dots, L_m$, e sia $L = \max_i L_i$. Allora $H$ manda $\mathcal{K}(X)$ in se stesso, e
$$ d_H(H(A), H(B)) \le L \, d_H(A, B) \qquad (A, B \in \mathcal{K}(X)) . $$
Esiste esattamente un compatto non vuoto $F$ tale che $H(F) = F$, e $H^n(B) \to F$ nella distanza di Hausdorff per ogni $B \in \mathcal{K}(X)$.
:::

::: proof
Ogni $f_i(A)$ è compatto per il @thm:mcont-compact-image, e un'unione finita di insiemi compatti è compatta. Quindi $H(A) \in \mathcal{K}(X)$. Sia $d_H(A, B) = r$ e sia $y \in H(A)$, diciamo $y = f_i(a)$ con $a \in A$. Esiste un $b \in B$ con $d(a, b) \le r$, e allora $d(y, f_i(b)) \le L_i r \le Lr$ con $f_i(b) \in H(B)$. Quindi $d(y, H(B)) \le Lr$. Lo stesso vale con $A$ e $B$ scambiati, il che dimostra la stima. Il resto segue dal @thm:cmap-banach e dal @thm:cmap-hausdorff-complete.
:::

::: definition def:cmap-attractor (Attrattore)
L'insieme $F$ del @thm:cmap-hutchinson è l'**attrattore** del sistema di funzioni iterate.
:::

L'attrattore delle due applicazioni $x/3$ e $x/3 + \tfrac23$ su $\mathbb{R}$ è l'insieme di Cantor (@exr:cmap-cantor-ifs). Le tre applicazioni $f_i(x) = \tfrac12 (x + v_i)$ del piano, per i vertici $v_1, v_2, v_3$ di un triangolo, hanno come attrattore il triangolo di Sierpiński. La @fig:cmap-sierpinski comincia l'iterazione da un quadrato, che non è nemmeno contenuto nel triangolo.

::: figure fig:cmap-sierpinski {fig=n3-cmap-sierpinski width=1}
Gli insiemi $B$, $H(B)$, $H^2(B)$, $H^3(B)$ e $H^5(B)$ per le tre applicazioni $x \mapsto \tfrac12 (x + v_i)$ con i vertici $v_i$ di un triangolo, a partire dal quadrato $B$. Ogni passo sostituisce ogni copia con tre copie grandi la metà. Gli insiemi convergono nella distanza di Hausdorff al triangolo di Sierpiński, qualunque sia il punto di partenza.
:::

Le applicazioni affini $x \mapsto Ax + b$ del piano danno molte forme. La costante di un'applicazione di questo tipo è la norma $\lVert A \rVert$ della matrice rispetto alla norma euclidea. Quattro applicazioni affini, con costanti $0.16$, $0.85$, $0.34$ e $0.38$, danno la felce di Barnsley nella @fig:cmap-fern [@barnsley1993].

::: figure fig:cmap-fern {fig=n3-cmap-fern width=0.45}
L'attrattore delle quattro applicazioni affini di Barnsley, disegnato con il gioco del caos mediante $50\,000$ punti, ciascuno dei quale segna un quadratino. L'intera felce, ogni foglia e ogni fogliolina di una foglia sono copie l'una dell'altra.
:::

## Disegnare un attrattore

Due algoritmi disegnano un attrattore. Il primo segue un singolo punto e applica a ogni passo un'applicazione scelta a caso.

::: algorithm alg:cmap-chaos-game (Il gioco del caos)
1. date contrazioni $f_1, \dots, f_m$ con probabilità $p_1, \dots, p_m > 0$, un punto $x_0$ e i numeri $N$ e $s$
2. per $k = 1, \dots, N + s$
3. | scegli un indice $i$ a caso, con probabilità $p_i$
4. | poni $x_k = f_i(x_{k-1})$
5. restituisci $x_{s+1}, \dots, x_{s+N}$
:::

```go file=examples/N3/ifs/ifs.go region=chaos
i := s.pick(rng)
x = s.Maps[i].Apply(x)
if k > skip {
    out = append(out, x)
}
```

Ogni punto si avvicina all'attrattore $F$. Poiché $f_i(F) \subseteq F$,
$$ d(f_i(x), F) \le d \big( f_i(x), f_i(F) \big) \le L \, d(x, F) , $$
perché l'immagine del punto di $F$ più vicino a $x$ sta in $f_i(F)$. Quindi $d(x_k, F) \le L^k d(x_0, F)$, e dopo i primi $s$ passi i punti distano da $F$ meno di un pixel. Che i punti riempiano $F$ è un teorema di probabilità: con probabilità $1$ i punti si avvicinano a ogni punto di $F$. La @fig:cmap-chaos-game mostra i primi mille punti per il triangolo di Sierpiński. Barnsley e Demko introdussero questa iterazione casuale [@barnsleydemko1985].

::: figure fig:cmap-chaos-game {fig=n3-cmap-chaos-game width=0.55}
I primi $1000$ punti del gioco del caos per il triangolo di Sierpiński, a partire da un punto esterno al triangolo. I primi punti, uniti da una linea tratteggiata, si avvicinano al triangolo e dimezzano la loro distanza da esso a ogni passo. I punti successivi si distribuiscono su tutto il triangolo.
:::

Il secondo algoritmo itera l'operatore di Hutchinson su un insieme di pixel.

::: algorithm alg:cmap-set-iteration (Iterazione di insiemi)
1. date contrazioni $f_1, \dots, f_m$, una finestra divisa in pixel e un insieme $S_0$ di pixel
2. per $n = 0, 1, 2, \dots$
3. | sia $S_{n+1}$ l'insieme dei pixel che contengono un punto $f_i(c)$, per un indice $i$ e per il centro $c$ di un pixel di $S_n$
4. | fermati e restituisci $S_{n+1}$ se $S_{n+1} = S_n$
:::

```go file=examples/N3/ifs/ifs.go region=sets
for j := 0; j < g.NY; j++ {
    for i := 0; i < g.NX; i++ {
        if !g.On[j*g.NX+i] {
            continue
        }
        c := g.Centre(i, j)
        for _, f := range s.Maps {
            next.Mark(f.Apply(c))
        }
    }
}
```

Sia $\delta$ metà della diagonale di un pixel e identifichiamo un insieme di pixel con l'insieme dei loro centri. Il passo 3 calcola $H(S_n)$ e sposta ogni punto al più di $\delta$, quindi $d_H(S_{n+1}, H(S_n)) \le \delta$. Per la disuguaglianza triangolare e per il @thm:cmap-hutchinson,
$$ d_H(S_{n+1}, F) \le \delta + L \, d_H(S_n, F) , \qquad \text{quindi} \qquad d_H(S_n, F) \le L^n d_H(S_0, F) + \frac{\delta}{1 - L} . $$
I test usano il triangolo di Sierpiński con vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$ su una griglia di $2^k \times 2^k$ pixel. I test verificano che l'iterazione si ferma sui $3^k$ pixel $(i, j)$ in cui $i$ e $j$ non hanno cifre binarie $1$ in comune. Per $k = 8$ si ferma dopo $9$ passi.

::: check chk:cmap-fractals
1. Calcola $d_H(\{ 0 \}, [0, 1])$ e $d_H([0, 1], [0, 2])$ in $\mathbb{R}$.
2. Trova l'attrattore del sistema $f_1(x) = x/2$, $f_2(x) = x/2 + \tfrac12$ su $\mathbb{R}$.
3. Trova i punti fissi delle tre applicazioni del triangolo di Sierpiński e dimostra che appartengono all'attrattore.
:::
