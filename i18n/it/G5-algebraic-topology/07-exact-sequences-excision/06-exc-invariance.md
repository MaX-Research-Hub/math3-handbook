---
title: Omologia locale e invarianza del dominio
source: content/G5-algebraic-topology/07-exact-sequences-excision/06-exc-invariance.md
source_hash: "3cb65c63"
translator: agent
reviewed_by: ""
---

L'escissione dice che l'omologia di una coppia $(X, A)$ non cambia quando togli un insieme che sta ben dentro $A$. Con $A = X \setminus \{ x \}$, i gruppi $H_n(X, A)$ vedono solo lo spazio vicino a $x$. Distinguono un punto interno di una varietà da un punto di bordo, e danno i teoremi classici di Jordan e Brouwer sulle sfere in $S^n$.

## Omologia locale

::: definition def:exc-local-homology (Omologia locale) {lean="none: the definition uses relative homology, which Mathlib does not have"}
Sia $X$ uno spazio e $x \in X$. I **gruppi di omologia locale** di $X$ in $x$ sono i gruppi $H_n(X, X \setminus \{ x \})$, che scriviamo $H_n(X, X - x)$.
:::

Sia $X$ di Hausdorff, così che $\{ x \}$ sia chiuso, e sia $U$ un insieme aperto che contiene $x$. Allora $Z = X \setminus U$ è chiuso, e sta nell'insieme aperto $X - x$. Quindi l'escissione (@thm:exc-excision) dà
$$ H_n(U, U - x) \cong H_n(X, X - x) . $$ {#eq:exc-local-excision}
Un omeomorfismo $f \colon X \to Y$ manda la coppia $(X, X - x)$ sulla coppia $(Y, Y - f(x))$, e quindi induce isomorfismi tra i gruppi di omologia locale. Con l'@eq:exc-local-excision, lo stesso vale per un omeomorfismo tra intorni aperti di $x$ e di $f(x)$. I due casi nel piano sono nella @fig:exc-local-homology.

::: figure fig:exc-local-homology {fig=g5-exc-local-homology width=0.85}
Omologia locale nel piano. (a) In un punto $x$ di $\mathbb{R}^2$, un piccolo disco privato di $x$ si retrae su una circonferenza attorno a $x$, quindi $H_2(\mathbb{R}^2, \mathbb{R}^2 - x) \cong \tilde{H}_1(S^1) \cong \mathbb{Z}$. (b) In un punto $p$ della retta di bordo del semipiano $\mathbb{H}^2$, un piccolo semidisco privato di $p$ si retrae su una semicirconferenza, che è contraibile. Quindi tutti i gruppi di omologia locale in $p$ sono $0$.
:::

Sia $\mathbb{H}^n = \{ y \in \mathbb{R}^n : y_n \ge 0 \}$ il semispazio chiuso, con l'iperpiano di bordo $y_n = 0$.

::: proposition prop:exc-manifold-local (Omologia locale di una varietà) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Sia $X$ uno spazio di Hausdorff, $x \in X$ e $n \ge 1$.

1. Se $x$ ha un intorno aperto omeomorfo a $\mathbb{R}^n$, allora $H_k(X, X - x)$ è $\mathbb{Z}$ per $k = n$ e $0$ per $k \ne n$.
2. Se $x$ ha un intorno aperto $U$ con un omeomorfismo $h$ su un sottoinsieme aperto di $\mathbb{H}^n$, e $h(x)$ sta sull'iperpiano $y_n = 0$, allora $H_k(X, X - x) = 0$ per ogni $k$.
:::

::: proof
1. Per l'@eq:exc-local-excision possiamo supporre $X = \mathbb{R}^n$ e $x = 0$. Nella successione ridotta della coppia (@prop:exc-pair-sequence),
$$ \tilde{H}_k(\mathbb{R}^n) \to H_k(\mathbb{R}^n, \mathbb{R}^n - 0) \xrightarrow{\partial} \tilde{H}_{k-1}(\mathbb{R}^n - 0) \to \tilde{H}_{k-1}(\mathbb{R}^n) , $$
i gruppi esterni sono $0$, poiché $\mathbb{R}^n$ è contraibile. Quindi $\partial$ è un isomorfismo. Lo spazio $\mathbb{R}^n - 0$ ha il tipo omotopico di $S^{n-1}$ (@prop:htpy-punctured-space) e il @thm:exc-spheres dà i gruppi.
2. Sia $p = h(x)$ e sia $\varepsilon > 0$ sufficientemente piccolo perché la semipalla $B = \{ y \in \mathbb{H}^n : |y - p| < \varepsilon \}$ sia contenuta in $h(U)$. Applicando due volte l'@eq:exc-local-excision ottieni $H_k(X, X - x) \cong H_k(B, B - p)$. L'insieme $B$ è convesso, quindi è contraibile. L'insieme $B - p$ è stellato rispetto a $q = p + \frac{\varepsilon}{2} e_n$. Il segmento da $y \in B - p$ a $q$ sta in $B$ e i suoi punti diversi da $y$ hanno ultima coordinata positiva, quindi non sono uguali a $p$. Perciò $B - p$ è contraibile e la successione ridotta della coppia dà $H_k(B, B - p) = 0$.
:::

Una varietà $n$-dimensionale con bordo è uno spazio di Hausdorff $M$ in cui ogni punto ha un intorno aperto omeomorfo a un sottoinsieme aperto di $\mathbb{H}^n$. Un punto è interno se qualche omeomorfismo di questo tipo lo manda in un punto con $y_n > 0$, ed è un punto di bordo se qualche omeomorfismo di questo tipo lo manda in un punto con $y_n = 0$. La Sezione 1.7 di G4 usa questo corollario per definire il bordo.

::: corollary cor:exc-boundary (Il bordo è ben definito) {lean="none: the proof needs local homology, which Mathlib does not have"}
Sia $M$ una varietà $n$-dimensionale con bordo, $n \ge 1$. Nessun punto di $M$ è insieme interno e di bordo. Un omeomorfismo tra varietà con bordo manda i punti di bordo nei punti di bordo.
:::

::: proof
In un punto interno, una piccola palla aperta intorno all'immagine del punto sta in $\{ y_n > 0 \}$ e nell'immagine aperta della carta. Quindi il punto ha un intorno omeomorfo a $\mathbb{R}^n$, e il suo gruppo $H_n(M, M - x)$ è $\mathbb{Z}$ per la parte 1 della @prop:exc-manifold-local. In un punto di bordo tutti i gruppi di omologia locale sono $0$ per la parte 2. Gli omeomorfismi conservano l'omologia locale, e da qui viene la seconda affermazione.
:::

L'omologia locale vede anche i vertici di un grafo. Sia $G$ un grafo e $v$ un vertice con $k \ge 1$ lati, nessuno dei quali è un cappio. Una piccola stella aperta $U$ di $v$ è un cono su $k$ punti, quindi è contraibile, e $U - v$ è formato da $k$ archi aperti disgiunti. La successione ridotta di $(G, G - v)$ dà $H_1(G, G - v) \cong \tilde{H}_0(U - v) \cong \mathbb{Z}^{k-1}$. Un punto interno a un lato ha $H_1 \cong \mathbb{Z}$, come per $k = 2$. Quindi un omeomorfismo di grafi manda vertici con $k \ne 2$ lati in vertici con lo stesso numero di lati.

## Sfere e dischi dentro una sfera

::: proposition prop:exc-complements (Il complementare di un disco o di una sfera) {lean="none: the proof needs the Mayer-Vietoris sequence, which Mathlib does not have"}
Sia $n \ge 1$.

1. Per ogni embedding $h \colon I^k \to S^n$, l'insieme $S^n \setminus h(I^k)$ ha $\tilde{H}_i = 0$ per ogni $i$.
2. Per ogni embedding $h \colon S^k \to S^n$ con $k < n$, il gruppo $\tilde{H}_i(S^n \setminus h(S^k))$ è $\mathbb{Z}$ per $i = n - k - 1$, e $0$ per ogni altro $i$.
:::

::: proof
L'immagine di un insieme compatto è compatta e quindi chiusa in $S^n$, quindi tutti i complementari sono aperti in $S^n$. Non sono vuoti, poiché $I^k$ e $S^k$ non sono omeomorfi a $S^n$: $I^k$ è contraibile, mentre $S^n$ no (@thm:exc-spheres).

1. Per induzione su $k$. Per $k = 0$, l'insieme $S^n$ privato di un punto è omeomorfo a $\mathbb{R}^n$ per la proiezione stereografica, quindi è contraibile. Sia $k \ge 1$ e supponi che esista una classe $\alpha \ne 0$ di $\tilde{H}_i(S^n \setminus h(I^k))$. Siano $A$ e $B$ i complementari di $h(I^{k-1} \times [0, \frac{1}{2}])$ e di $h(I^{k-1} \times [\frac{1}{2}, 1])$. Allora $A \cap B$ è il complementare di $h(I^k)$. L'unione $A \cup B$ è il complementare del disco $h(I^{k-1} \times \{ \frac{1}{2} \})$, quindi i suoi gruppi ridotti sono $0$ per induzione. Per la forma ridotta del @thm:exc-mayer-vietoris, $\Phi$ è un isomorfismo, quindi $\alpha$ è non nulla almeno in uno tra $\tilde{H}_i(A)$ e $\tilde{H}_i(B)$. Ripeti con la metà dell'intervallo in cui questo succede. Ottieni intervalli $J_1 \supset J_2 \supset \cdots$ di lunghezze $2^{-m}$, tali che $\alpha$ non è $0$ nell'omologia del complementare di $h(I^{k-1} \times J_m)$. Sia $\{ t \}$ l'intersezione degli intervalli. Per induzione, $\alpha$ è $0$ nell'omologia del complementare di $h(I^{k-1} \times \{ t \})$. Quindi lì un ciclo $z$ di $\alpha$ è il bordo di una catena $c$. L'immagine $C$ di $c$ è compatta. Gli insiemi compatti $h(I^{k-1} \times J_m)$ sono uno dentro l'altro, e la loro intersezione non incontra $C$. Quindi uno di loro non incontra $C$, e $\alpha$ è $0$ nell'omologia del suo complementare. Questa è una contraddizione.
2. Per induzione su $k$. Per $k = 0$, l'insieme $S^n$ privato di due punti è omeomorfo a $\mathbb{R}^n$ privato di un punto, che ha lo stesso tipo omotopico di $S^{n-1}$. Sia $k \ge 1$ e scrivi $S^k$ come unione degli emisferi chiusi superiore e inferiore $D_+$ e $D_-$, due dischi che si incontrano in $S^{k-1}$. Sia $A = S^n \setminus h(D_+)$ e $B = S^n \setminus h(D_-)$. Allora $A \cap B = S^n \setminus h(S^k)$ e $A \cup B = S^n \setminus h(S^{k-1})$. Per la parte 1, $A$ e $B$ non hanno omologia ridotta. Inoltre $A \cap B$ non è vuoto, poiché $S^k$ non è omeomorfo a $S^n$ per il @thm:exc-spheres. Quindi la successione ridotta dà $\tilde{H}_i(A \cap B) \cong \tilde{H}_{i+1}(A \cup B)$, e l'induzione dà i gruppi.
:::

Per $k = 1$ e $n = 3$, il complementare di ogni nodo in $S^3$ ha l'omologia di una circonferenza, $\tilde{H}_1 \cong \mathbb{Z}$. Quindi l'omologia non distingue i nodi. Il gruppo fondamentale del Capitolo 3 può distinguere alcuni nodi, come il nodo trifoglio dal nodo banale (@exr:exc-knot-complement).

## Il teorema di Jordan-Brouwer

::: theorem thm:exc-jordan-brouwer (Teorema di separazione di Jordan-Brouwer) {lean="none: the proof needs the Mayer-Vietoris sequence, which Mathlib does not have"}
Sia $n \ge 1$, e sia $h \colon S^{n-1} \to S^n$ un embedding, con immagine $C$. Allora $S^n \setminus C$ ha esattamente due componenti per archi. Sono aperte, e $C$ è il bordo di ognuna delle due.
:::

::: proof
Per la parte 2 della @prop:exc-complements con $k = n - 1$, $\tilde{H}_0(S^n \setminus C) \cong \mathbb{Z}$. Quindi $H_0 \cong \mathbb{Z}^2$, e ci sono due componenti per archi $W_1$ e $W_2$ (@thm:shom-h0). L'insieme $S^n \setminus C$ è aperto in $S^n$, e ogni punto ha intorno una piccola palla, che è connessa per archi. Quindi $W_1$ e $W_2$ sono aperti. La chiusura di $W_1$ non incontra l'insieme aperto $W_2$, quindi il bordo di $W_1$ sta in $C$. Viceversa, sia $x = h(s) \in C$, e sia $N$ un intorno aperto di $x$. Scegli un piccolo disco chiuso $D \subseteq S^{n-1}$ intorno a $s$ con $h(D) \subseteq N$. Il resto della sfera, la chiusura di $S^{n-1} \setminus D$, è un disco chiuso. Quindi la sua immagine non separa $S^n$, per la parte 1 della @prop:exc-complements. Prendi un cammino $\gamma$ da un punto di $W_1$ a un punto di $W_2$ che non incontra questa immagine. Deve incontrare $C$, e il primo istante $t$ in cui incontra $C$ dà $\gamma(t) \in h(D) \subseteq N$. Per $s < t$ vicino a $t$, $\gamma(s)$ sta in $N$ e in $W_1$. Quindi $x$ sta nella chiusura di $W_1$, e nel suo bordo. Lo stesso vale per $W_2$.
:::

Se $C$ non contiene un punto di $S^n$, allora togliendo quel punto ottieni $\mathbb{R}^n$. Quindi ogni sfera immersa in modo iniettivo $C \subseteq \mathbb{R}^n$ di dimensione $n - 1$ ha due componenti nel suo complementare. Una contiene l'esterno di una palla grande, e l'altra è limitata (@fig:exc-jordan). Per $n = 2$ questo è il teorema della curva di Jordan [@jordan1887; @veblen1905]. Alexander dimostrò il teorema in tutte le dimensioni con l'omologia, con il metodo della @prop:exc-complements [@alexander1922]. Per $n = 3$ le parti possono non essere palle: l'esterno della sfera con corna di Alexander non è semplicemente connesso.

::: figure fig:exc-jordan {fig=g5-exc-jordan width=0.75}
Il teorema di Jordan-Brouwer per $n = 2$. Una curva chiusa semplice $C$, disegnata nel piano, che è la sfera privata di un punto. Il suo complementare ha due parti: l'interno $W_1$, che è limitato, e l'esterno $W_2$. Ogni punto di $C$ è limite di punti di $W_1$ e di punti di $W_2$.
:::

## Invarianza del dominio

::: theorem thm:exc-invariance-domain (Invarianza del dominio) {lean="none: Mathlib has no theorem of invariance of domain"}
Sia $U \subseteq \mathbb{R}^n$ aperto, e sia $f \colon U \to \mathbb{R}^n$ continua e iniettiva. Allora $f(U)$ è aperto, e $f$ è un omeomorfismo di $U$ su $f(U)$.
:::

Questa è l'**invarianza del dominio** di Brouwer [@brouwer1912]. La Sezione 2.6 di G4 la usa per le carte delle varietà.

::: proof
Considera $\mathbb{R}^n$ come $S^n$ privato di un punto. Sia $x \in U$, sia $D \subseteq U$ una palla chiusa intorno a $x$, e sia $S$ la sua sfera di bordo. Le restrizioni di $f$ a $D$ e a $S$ sono embedding, per il @thm:tcpt-homeomorphism. Per il @thm:exc-jordan-brouwer, $S^n \setminus f(S)$ ha due componenti per archi. È l'unione disgiunta di $S^n \setminus f(D)$ e $f(D \setminus S)$. Il primo insieme è connesso per archi per la parte 1 della @prop:exc-complements, poiché $D$ è omeomorfo a $I^n$. Il secondo è l'immagine di una palla aperta, quindi è connesso per archi. Ognuno dei due insiemi sta in una componente, e insieme riempiono tutte e due le componenti. Quindi $f(D \setminus S)$ è una componente per archi, che è aperta per il @thm:exc-jordan-brouwer. Contiene $f(x)$ e sta in $f(U)$. Quindi $f(U)$ è aperto in $\mathbb{R}^n$. Lo stesso ragionamento per ogni sottoinsieme aperto di $U$ mostra che $f$ manda insiemi aperti in insiemi aperti. Quindi l'inversa di $f$ è continua.
:::

Le due dimensioni devono coincidere. L'applicazione $t \mapsto (\cos t, \sin t)$ dall'intervallo aperto $(0, 2 \pi)$ in $\mathbb{R}^2$ è continua e iniettiva, ma la sua immagine non è aperta. L'invarianza del dominio dà di nuovo il @cor:exc-invariance-dimension. Sia $g \colon \mathbb{R}^n \to \mathbb{R}^m$ un omeomorfismo con $m < n$. Allora $g$ seguita dall'inclusione di $\mathbb{R}^m$ in $\mathbb{R}^n$ è continua e iniettiva, ma la sua immagine sta in un iperpiano e non è aperta.

::: check chk:exc-invariance
1. Quali sono i gruppi di omologia locale di $\mathbb{R}$ in un punto, e della semiretta chiusa $[0, \infty)$ in $0$?
2. Qual è l'omologia di $S^4$ privato di una circonferenza topologica, cioè dell'immagine di un embedding di $S^1$?
3. Un'applicazione continua e iniettiva $\mathbb{R}^2 \to \mathbb{R}^2$ può avere come immagine il semipiano chiuso $\mathbb{H}^2$?
:::
