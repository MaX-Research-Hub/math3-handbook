---
title: Il numero
source: content/G9-differential-topology/03-intersection-mod-2/02-mint-number.md
source_hash: "1ca588c7"
translator: agent
reviewed_by: ""
---

Contiamo i punti di un'applicazione trasversale e dimostriamo che la parità dipende solo dalla classe di omotopia dell'applicazione. Tutte le varietà in questo capitolo sono lisce. Una varietà senza l'espressione «con bordo» non ha bordo. L'insieme vuoto è una varietà di ogni dimensione.

## La definizione

::: definition def:mint-intersection-number (Numero di intersezione modulo 2) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $X$ e $N$ varietà senza bordo, con $X$ compatta. Sia $Z \subseteq N$ una sottovarietà senza bordo che è un insieme chiuso di $N$, e sia $\dim X + \dim Z = \dim N$. Sia $f \colon X \to N$ continua. Scegli un'applicazione liscia $g$ omotopa a $f$ e trasversale a $Z$. Il **numero di intersezione modulo 2** di $f$ e $Z$ è il numero $I_2(f, Z) \in \{0, 1\}$ definito da
$$ I_2(f, Z) \equiv \# g^{-1}(Z) \pmod 2 . $$ {#eq:mint-number}
Per una sottovarietà compatta $S \subseteq N$ con $\dim S + \dim Z = \dim N$ e la sua inclusione $i$, scriviamo $S \cdot Z = I_2(i, Z)$.
:::

*Esiste un'applicazione $g$ e il numero è finito.* Per il @thm:trnv-whitney-approximation $f$ è omotopa a un'applicazione liscia, e per il @thm:trnv-homotopy quest'ultima è omotopa a un'applicazione trasversale $g$. Per il @thm:trnv-preimage-boundary l'insieme $g^{-1}(Z)$ è una varietà di dimensione $\dim X - \operatorname{codim} Z = 0$, ed è compatta. Una varietà compatta di dimensione $0$ è un insieme finito. Il fatto che la parità non dipenda da $g$ è il @thm:mint-homotopy qui sotto.

*Contare con $f$ stessa.* Sia $f$ liscia vicino a $f^{-1}(Z)$ e trasversale a $Z$ lì. Allora $I_2(f, Z) \equiv \# f^{-1}(Z)$. Per vederlo, scegli un intorno chiuso $A$ di $f^{-1}(Z)$ tale che $f$ sia liscia vicino ad $A$. L'insieme compatto $f(X \setminus \operatorname{int} A)$ non incontra l'insieme chiuso $Z$, quindi ha distanza positiva da $Z$. Per il @thm:trnv-whitney-approximation $f$ è omotopa a un'applicazione liscia che coincide con $f$ su $A$ e differisce da $f$ di meno di questa distanza. Ha gli stessi punti sopra $Z$ di $f$. In particolare il numero è $0$ se $f(X)$ non incontra $Z$.

*Casi semplici.* Se $X$ o $Z$ è vuoto, il numero è $0$. Se $\dim X = 0$, allora $X$ è un insieme finito e $Z$ ha la dimensione di $N$. Quindi $Z$ è aperto e chiuso, unione di componenti di $N$. Ogni applicazione è trasversale ad esso, e $I_2(f, Z)$ è la parità del numero di punti di $X$ in queste componenti. Se $\dim Z = 0$, allora $Z$ è un insieme chiuso di punti isolati, e la @sec:mint-degree tratta il caso di un solo punto.

## Applicazioni omotope

::: theorem thm:mint-homotopy (Il numero è un invariante di omotopia) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $X$, $N$ e $Z$ come nella @def:mint-intersection-number.

1. Se $g_0, g_1 \colon X \to N$ sono lisce, omotope e trasversali a $Z$, allora $\# g_0^{-1}(Z) \equiv \# g_1^{-1}(Z) \pmod 2$.
2. Quindi $I_2(f, Z)$ è ben definito, e applicazioni continue omotope hanno lo stesso numero.
:::

::: proof
1. Per il @cor:trnv-smooth-homotopy esiste un'applicazione liscia $G \colon X \times \mathbb{R} \to N$ con $G(x, t) = g_0(x)$ per $t \leq 0$ e $G(x, t) = g_1(x)$ per $t \geq 1$. Sia $W = X \times [0, 1]$. Poiché $X$ non ha bordo, $W$ non ha angoli. È una varietà compatta il cui bordo è dato dalle due copie $X \times \{0\}$ e $X \times \{1\}$. Su di esse $G$ è $g_0$ e $g_1$, quindi $\partial (G|_W) \pitchfork Z$. Per il @cor:trnv-fixed-boundary esiste un'applicazione liscia $H \colon W \to N$ con $H \pitchfork Z$ e $H = G$ vicino a $\partial W$.

Per il @thm:trnv-preimage-boundary l'insieme $L = H^{-1}(Z)$ è una varietà compatta con bordo. La sua dimensione è $\dim X + 1 - \operatorname{codim} Z = 1$. Il suo bordo è $L \cap \partial W$, che consiste di $g_0^{-1}(Z) \times \{0\}$ e $g_1^{-1}(Z) \times \{1\}$. Per la @prop:pou-one-manifolds una varietà compatta di dimensione $1$ ha un numero pari di punti sul bordo. Quindi $\# g_0^{-1}(Z) + \# g_1^{-1}(Z)$ è pari.

2. Due applicazioni $g_0$ e $g_1$ che la definizione ammette per $f$ sono tutte e due omotope a $f$, quindi sono omotope tra loro. Per la parte 1 danno la stessa parità. Se $f$ e $f'$ sono omotope, allora un'applicazione $g$ per $f$ è anche un'applicazione per $f'$.
:::

La @fig:mint-homotopy mostra le curve della dimostrazione. Un arco può unire due punti della stessa applicazione. Allora i due incroci possono annullarsi nell'omotopia.

::: figure fig:mint-homotopy {fig=g9-mint-homotopy width=0.9}
L'insieme $L = H^{-1}(Z)$ in $X \times [0, 1]$ per una circonferenza $X$, disegnato come un segmento le cui estremità sono incollate. L'applicazione $g_0$ ha cinque punti sopra $Z$ e $g_1$ ne ha tre. Tre archi passano da un lato all'altro, un arco ritorna al proprio lato e una componente è una circonferenza. Gli archi accoppiano gli otto punti terminali.
:::

::: pitfall pit:mint-hypotheses (I punti possono sfuggire)
Sono necessarie tutte e due le condizioni di compattezza.

*$X$ non è compatta.* Sia $X = N = \mathbb{R}$ e $Z = \{0\}$. Le applicazioni $x \mapsto x$ e $x \mapsto e^x$ sono trasversali a $Z$, e sono omotope con $(1 - t)x + te^x$. La prima ha un punto sopra $Z$, la seconda nessuno. Per $0 < t < 1$ l'equazione $(1 - t)x + te^x = 0$ ha una soluzione, che tende a $-\infty$ per $t \to 1$.

*$Z$ non è chiuso.* Sia $Z = (0, \infty) \times \{0\}$ in $N = \mathbb{R}^2$, e sia $X$ la circonferenza di raggio $1$ centrata in $(c, 0)$. Per $c = 0$ essa incontra $Z$ solo in $(1, 0)$. Per $c = -2$ non incontra $Z$. Per $c$ vicino a $-1$ l'incrocio tende al punto $(0, 0)$, che non sta in $Z$.
:::

::: lemma lem:mint-constant (Applicazioni in un punto) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $X$, $N$ e $Z$ come nella @def:mint-intersection-number, sia $\dim X \geq 1$, e sia $f$ omotopa a un'applicazione costante. Allora $I_2(f, Z) = 0$.
:::

::: proof
Sia $f$ omotopa all'applicazione costante di valore $p$. La codimensione di $Z$ è $\dim X \geq 1$, quindi $Z$ non contiene alcun insieme aperto non vuoto di $N$. Perciò ogni intorno connesso di $p$ contiene un punto $q \notin Z$. Un cammino da $p$ a $q$ è un'omotopia da un'applicazione costante all'altra. L'applicazione costante di valore $q$ è trasversale a $Z$ e non ha punti sopra $Z$.
:::

## Curve rette sul toro

::: example ex:mint-torus (Sei numeri)
Sia $Z_{(c,d)}$ l'immagine in $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ della retta per $\mathbf{0}$ e $(c, d)$, con $c$ e $d$ interi senza fattore comune maggiore di $1$. È una circonferenza, e $s \mapsto s(c, d)$ la percorre una volta per $0 \leq s < 1$. Sia $f \colon S^1 \to T^2$ un laccio della classe $(a, b)$. È omotopo a $t \mapsto t(a, b)$, con un'omotopia di segmenti retti nel piano.

Se $\det \begin{pmatrix} a & c \\ b & d \end{pmatrix} = ad - bc \neq 0$, il laccio retto è trasversale a $Z_{(c,d)}$. I punti sopra $Z_{(c, d)}$ sono le soluzioni di $t(a, b) - s(c, d) \in \mathbb{Z}^2$ con $s$ e $t$ in $[0, 1)$. Sia $A$ la matrice con colonne $(a, b)$ e $-(c, d)$. Le soluzioni sono gli elementi di $A^{-1}\mathbb{Z}^2/\mathbb{Z}^2$, un gruppo isomorfo a $\mathbb{Z}^2 / A\mathbb{Z}^2$. Questo gruppo ha $|\det A|$ elementi. Se $ad - bc = 0$, una traslazione del laccio retto non incontra $Z_{(c, d)}$. Quindi in tutti i casi
$$ I_2(f, Z_{(c, d)}) \equiv ad - bc \pmod 2 . $$ {#eq:mint-torus}
Per le quattro classi $(1, 0)$, $(0, 1)$, $(1, 1)$ e $(2, 1)$ questo dà sei numeri.

| classi | $\lvert ad - bc \rvert$ | $I_2$ |
| --- | --- | --- |
| $(1, 0)$ e $(0, 1)$ | 1 | 1 |
| $(1, 0)$ e $(1, 1)$ | 1 | 1 |
| $(1, 0)$ e $(2, 1)$ | 1 | 1 |
| $(0, 1)$ e $(1, 1)$ | 1 | 1 |
| $(0, 1)$ e $(2, 1)$ | 2 | 0 |
| $(1, 1)$ e $(2, 1)$ | 1 | 1 |

Il numero di una coppia di classi dipende solo dalle classi modulo $2$, e $(2, 1) \equiv (0, 1)$. Il programma della @sec:mint-computing conta gli incroci di lacci retti e trova gli stessi sei numeri. Per lacci spezzati trova le stesse parità.
:::

Nell'esempio i ruoli delle due curve possono essere scambiati. Questo è un fatto generale, e la sua dimostrazione dà anche un numero per due applicazioni.

::: proposition prop:mint-symmetry (Due applicazioni) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $X$ e $Y$ compatte e $N$ una varietà, tutte senza bordo, con $\dim X + \dim Y = \dim N$. Sia $\Delta \subset N \times N$ la diagonale. Per applicazioni continue $f \colon X \to N$ e $g \colon Y \to N$ sia
$$ I_2(f, g) = I_2(f \times g, \Delta) , \qquad (f \times g)(x, y) = (f(x), g(y)) . $$ {#eq:mint-two-maps}

1. $I_2(f, g) = I_2(g, f)$, e il numero dipende solo dalle classi di omotopia di $f$ e $g$.
2. Se $g$ è l'inclusione di una sottovarietà compatta $Z$, allora $I_2(f, g) = I_2(f, Z)$. Quindi $S \cdot Z = Z \cdot S$ per sottovarietà compatte $S$ e $Z$.
:::

::: proof
Le dimensioni sono compatibili, poiché $\Delta$ ha dimensione $\dim N$ ed è chiuso. Per la parte 1 si scambiano i fattori: l'applicazione $(p, q) \mapsto (q, p)$ di $N \times N$ manda $\Delta$ in sé. Le omotopie di $f$ e $g$ danno un'omotopia di $f \times g$.

Per la parte 2 sia $f$ liscia e trasversale a $Z$, con un'omotopia. I punti $(x, z)$ con $f(x) = z$ corrispondono ai punti $x \in f^{-1}(Z)$. In un tale punto sia $V = T_zN$, $A = df_x(T_xX)$ e $B = T_zZ$. Una coppia $(u, w) \in V \times V$ è somma di una coppia $(a, b) \in A \times B$ e di una coppia $(v, v)$ esattamente quando $u - w = a - b$. Quindi $f \times g$ è trasversale a $\Delta$ in $(x, z)$ esattamente quando $A + B = V$, e questo vale. Quindi tutti e due i numeri contano gli stessi punti.
:::

::: proposition prop:mint-torus-loops (Due lacci sul toro) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $f$ e $g$ lacci su $T^2$ delle classi $(a, b)$ e $(c, d)$, con $a, b, c, d$ interi qualsiasi. Allora $I_2(f, g) \equiv ad - bc \pmod 2$.
:::

::: proof
Con omotopie sia $f(t) = t(a, b)$ e $g(s) = s(c, d)$. Se $ad - bc \neq 0$, le coppie $(t, s)$ con $f(t) = g(s)$ formano il gruppo dell'@ex:mint-torus, che ha $|ad - bc|$ elementi per tutti questi interi. I vettori $(a, b)$ e $(c, d)$ generano il piano, quindi $f \times g$ è trasversale a $\Delta$ in ogni coppia, come nell'ultima dimostrazione.

Se $ad - bc = 0$, tutti e due i vettori sono multipli di un vettore intero $\mathbf{e} \neq \mathbf{0}$. Scegli $\mathbf{p} \in \mathbb{R}^2$ con $\det(\mathbf{e}, \mathbf{p}) = \frac12$. Su $\mathbb{Z}^2 + \mathbb{R}\mathbf{e}$ la funzione $\det(\mathbf{e}, \cdot)$ assume solo valori interi, quindi questo insieme non contiene $\mathbf{p}$. Perciò la traslazione $f + \mathbf{p}$, che è omotopa a $f$, non incontra $g$, e il numero è $0$.
:::

## Applicazioni che si prolungano

::: theorem thm:mint-boundary (Applicazioni che si prolungano) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $W$ una varietà compatta con bordo $X = \partial W$, sia $N$ una varietà senza bordo, e sia $Z \subseteq N$ una sottovarietà senza bordo che è un insieme chiuso, con $\dim X + \dim Z = \dim N$. Se $f \colon X \to N$ si prolunga a un'applicazione continua $F \colon W \to N$, allora $I_2(f, Z) = 0$.
:::

::: proof
Per il @thm:trnv-whitney-approximation $F$ è omotopa a un'applicazione liscia, e per il @thm:trnv-homotopy quest'ultima è omotopa a un'applicazione liscia $H \colon W \to N$ con $H \pitchfork Z$ e $\partial H \pitchfork Z$. La restrizione $\partial H$ è omotopa a $f$, quindi $I_2(f, Z) \equiv \# (\partial H)^{-1}(Z)$. Per il @thm:trnv-preimage-boundary $H^{-1}(Z)$ è una varietà compatta di dimensione $1$ con bordo $(\partial H)^{-1}(Z)$. Quindi il numero è pari per la @prop:pou-one-manifolds.
:::

La @fig:mint-boundary illustra il teorema per una superficie $W$ il cui bordo ha tre circonferenze. Il numero per una circonferenza può essere dispari. La somma dei tre numeri è pari.

::: figure fig:mint-boundary {fig=g9-mint-boundary width=0.75}
Un disco con due buchi, $W$, e gli archi di $H^{-1}(Z)$ in esso. La circonferenza esterna ha tre punti terminali, il buco a sinistra ne ha uno e quello a destra due. Gli archi accoppiano tutti e sei i punti.
:::

::: example ex:mint-plane-curves (Curve nel piano)
Sia $f \colon S^1 \to \mathbb{R}^2$ una curva chiusa, con o senza autointersezioni, e sia $Z \subset \mathbb{R}^2$ un insieme chiuso e una sottovarietà di dimensione $1$, per esempio una circonferenza o una retta. La formula $F(r\mathbf{u}) = r f(\mathbf{u})$ prolunga $f$ al disco $D^2$, quindi $I_2(f, Z) = 0$. I segmenti $r f(\mathbf{u})$ sono i triangoli della @sec:mint-opening per $\mathbf{o} = \mathbf{0}$. Due curve chiuse $f$ e $g$ con autointersezioni hanno anch'esse $I_2(f, g) = 0$. Infatti $f$ è omotopa a un'applicazione costante il cui valore è esterno all'insieme compatto $g(S^1)$. Per questa applicazione $f \times g$ non incontra $\Delta$, e la parte 1 della @prop:mint-symmetry dà l'enunciato. Allo stesso modo una curva chiusa in $\mathbb{R}^3$ incontra una superficie chiusa in un numero pari di punti, se sono trasversali.
:::

::: check chk:mint-number
1. Calcola il numero modulo 2 di un laccio della classe $(3, 5)$ sul toro con $Z_{(1, 2)}$. Quanti incroci hanno i lacci retti?
2. Sia $f \colon S^1 \to S^1 \times \mathbb{R}$ definita da $f(\mathbf{u}) = (\mathbf{u}, 0)$ e sia $Z = \{\mathbf{p}\} \times \mathbb{R}$. Trova $I_2(f, Z)$. $f$ si prolunga al disco?
3. Nella dimostrazione del @thm:mint-homotopy, perché serve $H = G$ su $\partial W$, e non solo vicina in senso di distanza?
:::
