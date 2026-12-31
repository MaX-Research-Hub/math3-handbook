---
title: La costante isoperimetrica
source: content/G17-geometric-group-theory/07-amenability/02-amen-isoperimetric.md
source_hash: "9e7eb95e"
translator: agent
reviewed_by: ""
---

D'ora in poi $S$ è un insieme finito di generatori simmetrico di $G$. Può contenere elementi di ordine $2$ e può contenere $1$. Per $x \in F$ e $y \notin F$ un lato unisce $x$ e $y$ esattamente quando $y = xs$ per qualche $s \in S$, e allora $s = x^{-1}y$ è unico. Quindi
$$ |\partial F| = \big| \{ (x, s) : x \in F, \ s \in S, \ xs \notin F \} \big| = \sum_{s \in S} |Fs \setminus F| . $$ {#eq:amen-count}
L'ultima forma vale perché $x \mapsto xs$ è una biiezione da $\{ x \in F : xs \notin F \}$ a $Fs \setminus F$. Un elemento $s$ di ordine $2$ dà un lato in ogni vertice, e $s = 1$ non ne dà nessuno.

::: definition def:amen-constant (Costante isoperimetrica)
La **costante isoperimetrica di un gruppo** $G$ rispetto a $S$ è
$$ h(G, S) = \inf \Big\{ \frac{|\partial F|}{|F|} : F \subseteq G \text{ finito e non vuoto} \Big\} . $$ {#eq:amen-constant}
:::

::: definition def:amen-group (Gruppo amenabile)
Un **gruppo amenabile finitamente generato** è un gruppo finitamente generato $G$ con $h(G, S) = 0$ per un insieme finito di generatori simmetrico $S$.
:::

Il @thm:amen-invariant mostrerà che la scelta di $S$ non è importante. Per un gruppo finito prendi $F = G$. Nessun lato esce da questo insieme, quindi $h(G, S) = 0$ e $G$ è amenabile. In un gruppo infinito ogni insieme finito non vuoto ha almeno un lato uscente, poiché il grafo di Cayley è connesso. Allora $h(G, S) = 0$ significa che esistono insiemi finiti $F_n$ con $|\partial F_n| / |F_n| \to 0$.

::: example ex:amen-first (Griglie e gruppi liberi)
Per l'@ex:amen-square il gruppo $\mathbb{Z}^2$ è amenabile. Per $F_2$ e la base $a, b$ la @prop:amen-tree-boundary dà $|\partial F| / |F| = 2 + 2c/|F| > 2$ per ogni $F$, e gli insiemi connessi si avvicinano a $2$ quanto si vuole. Quindi $h = 2$. Nessun insieme finito raggiunge l'estremo inferiore.
:::

::: example ex:amen-lamplighter (Il gruppo del lampionaio)
Gli elementi di $L_2$ sono le coppie $(A, p)$ formate da un insieme finito $A$ di lampadine accese e dalla posizione $p$ del lampionaio (@def:wmet-lamplighter). Prendi $S = \{ a, t, t^{-1} \}$, dove $a$ cambia la lampadina in $p$, e $t$ e $t^{-1}$ fanno un passo. Sia $F_n$ l'insieme di tutti gli $(A, p)$ con $A \subseteq \{ 0, \dots, n - 1 \}$ e $0 \leq p < n$. Ha $n2^n$ elementi. Il generatore $a$ non fa uscire da $F_n$. Il generatore $t$ fa uscire solo da $p = n - 1$, e $t^{-1}$ solo da $p = 0$. Quindi $2 \cdot 2^n$ lati escono da $F_n$, e il rapporto è $\frac2n$ (@fig:amen-lamplighter). Il gruppo è amenabile, benché abbia crescita esponenziale (@ex:grow-lamplighter).
:::

::: figure fig:amen-lamplighter {fig=g17-amen-lamplighter width=1.0}
L'insieme $F_3$ nel gruppo del lampionaio. Una colonna è un insieme $A$ di lampadine accese, e una riga è una posizione $p$. I lati dentro una colonna sono passi, e gli archi in una riga sono i cambi $a$ di una lampadina. I lati tratteggiati escono dall'insieme: uno verso l'alto e uno verso il basso in ognuna delle otto colonne, quindi $16$ per $24$ elementi.
:::

## Bordi e intorni

Per $m \geq 1$ sia $N_m(F)$ l'insieme dei punti a distanza al più $m$ da $F$, e sia $b(m) = |B(m)|$.

::: lemma lem:amen-thick (Lati e punti)
Sia $F \subseteq G$ finito e non vuoto, e sia $m \geq 1$. Allora
$$ \frac{|\partial F|}{|S|} \leq |N_1(F) \setminus F| \qquad \text{e} \qquad |N_m(F) \setminus F| \leq b(m) \, |\partial F| . $$
:::

::: proof
Ogni lato di $\partial F$ termina in un punto di $N_1(F) \setminus F$, e un punto ha al più $|S|$ lati. Questa è la prima disuguaglianza. Per la seconda sia $y \in N_m(F) \setminus F$. Un cammino di al più $m$ passi porta da un punto di $F$ a $y$. Esce da $F$ per l'ultima volta su un lato di $\partial F$. Sia $z \notin F$ l'estremo di questo lato. Allora $y = zg$ con $g \in B(m)$. Quindi $y$ è determinato da un lato di $\partial F$ e da un elemento di $B(m)$.
:::

::: theorem thm:amen-invariant (L'amenabilità è un invariante di quasi-isometria)
Siano $G$ e $H$ gruppi finitamente generati con insiemi finiti di generatori simmetrici $S$ e $T$. Se $G$ e $H$ sono quasi-isometrici e $h(H, T) = 0$, allora $h(G, S) = 0$. In particolare, che valga $h(G, S) = 0$ non dipende da $S$.
:::

::: proof
Sia $f \colon G \to H$ una quasi-isometria con costanti $(L, C)$, dove $C \geq 1$ è un intero. Sia $F \subseteq H$ finito e non vuoto. Poni
$$ E = \{ x \in G : d(f(x), F) \leq C \} . $$

*L'insieme $E$ non è piccolo.* Per ogni $y \in F$ esiste $x \in G$ con $d(f(x), y) \leq C$, e questo $x$ sta in $E$. Un dato $x$ è usato per al più $b_H(C)$ punti $y$. Quindi $|E| \geq |F| / b_H(C)$, e $E$ non è vuoto.

*Fibre.* Se $f(x) = f(x')$, allora $d(x, x') \leq LC$ per la minorazione di una quasi-isometria. Quindi ogni punto di $H$ ha al più $b_G(LC)$ controimmagini. In particolare, $E$ è finito.

*Il bordo.* Sia $x \in E$ e $s \in S$ con $xs \notin E$. Allora $f(xs) \notin F$. La distanza tra $f(x)$ e $f(xs)$ è al più $L + C$, quindi $f(xs)$ sta in $N_m(F) \setminus F$ per ogni intero $m \geq L + 2C$. Per un $s$ fissato, il punto $xs$ determina $x$. Con le fibre e il @lem:amen-thick otteniamo
$$ |\partial E| \leq |S| \, b_G(LC) \, |N_m(F) \setminus F| \leq |S| \, b_G(LC) \, b_H(m) \, |\partial F| . $$
In tutto $|\partial E| / |E| \leq K \, |\partial F| / |F|$ con una costante $K$ che non dipende da $F$. Quindi $h(G, S) \leq K \, h(H, T)$, il che dimostra la prima affermazione.

Per due insiemi di generatori $S$ e $S'$ di $G$ l'identità è una quasi-isometria tra le due metriche delle parole (@prop:qiso-first).
:::

Quindi un sottogruppo $H$ di indice finito in $G$ è amenabile esattamente quando lo è $G$, e lo stesso vale per $G$ e $G/N$ con un sottogruppo normale finito $N$ (@prop:qiso-first). Nessun gruppo quasi-isometrico a $\mathbb{Z}^n$ è quasi-isometrico a un gruppo libero di rango $2$. La dimostrazione usa ben poco dei gruppi: palle finite in cui il numero di punti dipende solo dal raggio.

::: proposition prop:amen-growth (Crescita lenta)
Sia $\omega$ il tasso di crescita di $G$ rispetto a $S$. Allora $\omega \geq 1 + h(G, S)/|S|$. Quindi un gruppo finitamente generato di crescita subesponenziale è amenabile.
:::

::: proof
Un lato che esce dalla palla $B(n)$ termina in un punto di lunghezza $n + 1$. Quindi il @lem:amen-thick dà $b(n + 1) - b(n) \geq |\partial B(n)| / |S| \geq b(n) \, h/|S|$, dove $h = h(G, S)$. Per induzione $b(n) \geq (1 + h/|S|)^n$. Se la crescita è subesponenziale, allora $\omega = 1$ e $h = 0$.
:::

Quindi tutti i gruppi abeliani finitamente generati sono amenabili, e così anche il gruppo di Heisenberg e il gruppo di Grigorchuk $\mathfrak{G}$, che ha crescita intermedia (@thm:grow-intermediate). Il viceversa della @prop:amen-growth è falso: il gruppo del lampionaio ha crescita esponenziale, e le sue palle non sono gli insiemi con un rapporto piccolo. Per $F_2$ la disuguaglianza dice $\omega \geq \frac32$, mentre il valore vero è $\omega = 3$.

::: pitfall (Attenzione)
Un rapporto piccolo è una proprietà di insiemi scelti bene. In $L_2$ il rapporto $|\partial B(n)| / |B(n)|$ non tende a $0$, poiché $b(n + 1) - b(n) \leq |\partial B(n)|$ e $b(n) \geq \omega^n$ con $\omega > 1$. Per dimostrare che un gruppo non è amenabile devi considerare tutti gli insiemi finiti.
:::

::: check chk:amen-isoperimetric
1. Sia $S' = S \cup \{ 1 \}$. Confronta $h(G, S')$ e $h(G, S)$.
2. Trova un insieme finito $F$ in $\mathbb{Z} \times \mathbb{Z}/2$ con $|\partial F| / |F| = \frac1n$ per i generatori $(\pm 1, 0)$ e $(0, 1)$.
3. Perché la dimostrazione del @thm:amen-invariant usa l'insieme $E$ e non la controimmagine $f^{-1}(F)$?
:::
