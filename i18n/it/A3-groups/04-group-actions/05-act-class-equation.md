---
title: Coniugio ed equazione delle classi
source: content/A3-groups/04-group-actions/05-act-class-equation.md
source_hash: "f8faead6"
translator: agent
reviewed_by: ""
---

Ordina i 24 elementi di $S_4$ secondo la forma dei loro cicli: l'identità, 6 trasposizioni, 3 prodotti di due trasposizioni disgiunte, 8 3-cicli e 6 4-cicli (@fig:act-classes-s4). Il coniugio conserva la forma, poiché $\sigma\tau\sigma^{-1}$ è $\tau$ con i numeri cambiati secondo $\sigma$ (@ex:hom-conjugate-permutations). Inoltre due permutazioni qualsiasi di $S_4$ con la stessa forma sono coniugate, poiché qualche $\sigma$ cambia i numeri dell'una nei numeri dell'altra. Quindi i cinque riquadri sono le orbite dell'azione di $S_4$ su sé stesso per coniugio, e le loro dimensioni hanno somma 24.

::: figure fig:act-classes-s4 {fig=a3-act-classes-s4 width=0.95}
Gli elementi di $S_4$ nelle loro classi di coniugio, con la dimensione di ogni classe sopra e la forma dei cicli sotto. Le dimensioni $1, 6, 3, 8, 6$ dividono 24 e hanno somma 24.
:::

## Classi di coniugio, centralizzatori e normalizzatori

::: definition def:act-conjugacy-class (Classe di coniugio)
Sia $G$ un gruppo che agisce su sé stesso per coniugio, $g \cdot x = gxg^{-1}$. L'orbita di $x$ è la **classe di coniugio** di $x$,
$$ \operatorname{cl}(x) = \{ gxg^{-1} : g \in G \} . $$
:::

Per la @prop:act-orbits-partition le classi di coniugio formano una partizione di $G$. La classe di $x$ è $\{x\}$ esattamente quando $x$ commuta con ogni elemento, cioè quando $x$ appartiene al centro $Z(G)$. In un gruppo abeliano ogni classe ha un solo elemento.

::: definition def:act-centralizer (Centralizzatore e normalizzatore)
Sia $G$ un gruppo.

1. Il **centralizzatore** di $x \in G$ è l'insieme $C_G(x) = \{ g \in G : gx = xg \}$ degli elementi che commutano con $x$. È lo stabilizzatore di $x$ rispetto al coniugio.
2. Il **normalizzatore** di un sottogruppo $H$ è l'insieme $N_G(H) = \{ g \in G : gHg^{-1} = H \}$. È lo stabilizzatore di $H$ quando $G$ agisce per coniugio sull'insieme dei suoi sottogruppi.
:::

Entrambi sono sottogruppi, in quanto stabilizzatori (@prop:act-stabilizer-subgroup). Il centro è l'intersezione di tutti i centralizzatori. Il normalizzatore di $H$ contiene $H$, e $H$ è normale in $N_G(H)$; $H$ è normale in $G$ esattamente quando $N_G(H) = G$. Il teorema orbita-stabilizzatore conta ora i coniugati.

::: proposition prop:act-class-size (Conteggio dei coniugati)
Sia $G$ un gruppo finito.

1. La classe di $x$ ha $[G : C_G(x)]$ elementi. In particolare la sua dimensione divide $|G|$.
2. Un sottogruppo $H$ ha $[G : N_G(H)]$ coniugati $gHg^{-1}$.
:::

::: proof
Applichiamo il @thm:act-orbit-stabilizer all'azione di $G$ per coniugio, su $G$ per il punto 1 e sull'insieme dei sottogruppi per il punto 2.
:::

::: example ex:act-classes (Classi di coniugio)
1. In $D_4$, con $r$ il quarto di giro: le classi sono $\{e\}$, $\{r^2\}$, $\{r, r^3\}$, $\{s, r^2 s\}$ e $\{rs, r^3 s\}$, di dimensioni $1, 1, 2, 2, 2$. Per esempio $C_{D_4}(r) = \langle r \rangle$ ha indice 2, e $rsr^{-1} = r^2 s$ (@sec:hom-automorphisms).
2. In $D_n$ con $n$ dispari: $\{e\}$, le $(n - 1)/2$ coppie $\{r^k, r^{-k}\}$, e una classe di tutte le $n$ riflessioni. Per $D_5$: $10 = 1 + 2 + 2 + 5$.
3. In $D_n$ con $n$ pari: $\{e\}$, $\{r^{n/2}\}$, le $(n - 2)/2$ coppie $\{r^k, r^{-k}\}$, e due classi di $n/2$ riflessioni ciascuna. Per $D_6$: $12 = 1 + 1 + 2 + 2 + 3 + 3$.
4. In $S_4$ le classi sono quelle della @fig:act-classes-s4. Il centralizzatore di $(1\ 2\ 3)$ è $\langle (1\ 2\ 3) \rangle$, di indice $24/3 = 8$, la dimensione della classe dei 3-cicli.
5. In $S_4$ il normalizzatore di $\langle (1\ 2\ 3\ 4) \rangle$ è la copia di $D_4$ che lo contiene, quindi questo sottogruppo ciclico ha $24/8 = 3$ coniugati. Ciascuno contiene due dei sei 4-cicli, un 4-ciclo e il suo inverso.
:::

Il Capitolo 6 dimostra che due permutazioni in $S_n$ sono coniugate esattamente quando hanno la stessa forma di cicli, per ogni $n$.

## L'equazione delle classi

Le classi con un solo elemento sono gli elementi del centro. Mettili insieme, e scegli un elemento da ciascuna delle altre classi: siano $x_1, \dots, x_k$. Poiché le classi formano una partizione di $G$, vale l'equazione seguente. È l'**equazione delle classi** di $G$.

::: theorem thm:act-class-equation (L'equazione delle classi)
Sia $G$ un gruppo finito, e siano $x_1, \dots, x_k$ un elemento da ciascuna classe di coniugio con più di un elemento. Allora
$$ |G| = |Z(G)| + \sum_{i = 1}^{k} [G : C_G(x_i)] , $$ {#eq:act-class-equation}
e ogni indice $[G : C_G(x_i)]$ è maggiore di 1 e divide $|G|$.
:::

::: proof
Le classi formano una partizione di $G$. Le classi con un solo elemento sono le $\{z\}$ con $z \in Z(G)$, e danno il termine $|Z(G)|$. La classe di $x_i$ ha $[G : C_G(x_i)]$ elementi per la @prop:act-class-size, e questo è maggiore di 1 per la scelta di $x_i$.
:::

La @fig:act-class-equation-bars disegna due equazioni delle classi. Per $S_3$ l'equazione è $6 = 1 + 2 + 3$: il centro è banale, i due 3-cicli formano una classe, e le tre trasposizioni formano una classe. L'equazione è una condizione forte sulle dimensioni, come mostrano i risultati seguenti e l'@exr:act-order-p-cubed.

::: figure fig:act-class-equation-bars {fig=a3-act-class-equation-bars width=0.85}
Le equazioni delle classi di $D_6$ e di $S_4$ come barre. I pezzi scuri sono il centro. Per $D_6$: $12 = 2 + 2 + 2 + 3 + 3$. Per $S_4$: $24 = 1 + 3 + 6 + 6 + 8$.
:::

## Gruppi di ordine potenza di un primo

::: definition def:act-p-group (p-gruppo)
Sia $p$ un primo. Un **p-gruppo** è un gruppo finito il cui ordine è una potenza $p^k$ di $p$, con $k \geq 0$.
:::

$D_4$ e $Q_8$ sono 2-gruppi di ordine 8, e $\mathbb{Z}/27$ è un 3-gruppo. Quando un $p$-gruppo agisce su un insieme, ogni orbita ha dimensione che divide $p^k$, quindi ogni orbita con più di un punto ha dimensione divisibile per $p$. Questo dà una congruenza.

::: proposition prop:act-fixed-points-mod-p (Punti fissi di un p-gruppo)
Sia $P$ un $p$-gruppo che agisce su un insieme finito $X$. Allora
$$ |X| \equiv |X^P| \pmod p . $$
:::

::: proof
Le orbite formano una partizione di $X$. Le orbite con un solo punto sono i punti di $X^P$. Ogni altra orbita ha dimensione $[P : P_x] > 1$, che divide $|P| = p^k$ (@cor:act-orbit-divides), quindi è un multiplo di $p$. Quindi $|X| - |X^P|$ è un multiplo di $p$.
:::

::: proposition prop:act-p-group-center (Il centro di un p-gruppo)
Un $p$-gruppo $P$ con $|P| > 1$ ha un centro con più di un elemento.
:::

::: proof
Sia $P$ un gruppo che agisce su sé stesso per coniugio. I punti fissi sono gli elementi di $Z(P)$, quindi la @prop:act-fixed-points-mod-p dà $|Z(P)| \equiv |P| \equiv 0 \pmod p$. Poiché $e \in Z(P)$, il centro ha almeno $p$ elementi.
:::

::: corollary cor:act-order-p-squared (Gruppi di ordine $p^2$)
Ogni gruppo di ordine $p^2$, con $p$ primo, è abeliano.
:::

::: proof
Sia $|G| = p^2$. Per la @prop:act-p-group-center, $|Z(G)|$ è $p$ o $p^2$. Se fosse $p$, allora $G/Z(G)$ avrebbe ordine $p$, quindi sarebbe ciclico (@cor:cos-prime-order). Ma se $G/Z(G)$ è ciclico, allora $G$ è abeliano (@exr:hom-center-cyclic-quotient), e quindi $Z(G) = G$, una contraddizione. Quindi $Z(G) = G$.
:::

Quindi i gruppi di ordine 4, 9, 25 e 49 sono abeliani. L'ordine 8 è la prima potenza di un primo con gruppi non abeliani, $D_4$ e $Q_8$; i loro centri hanno ordine 2, come richiede la proposizione.

::: check chk:act-class-equation
1. Scrivi l'equazione delle classi di $Q_8$.
2. Trova il centralizzatore di $s$ in $D_4$ e verifica che il suo indice sia la dimensione della classe di $s$.
3. Un gruppo di ordine 27 può avere un centro di ordine 9?
4. Perché l'equazione delle classi $10 = 1 + 1 + 3 + 5$ è impossibile?
:::
