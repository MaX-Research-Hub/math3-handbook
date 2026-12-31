---
title: Criterio di Kesten
source: content/G17-geometric-group-theory/07-amenability/06-amen-kesten.md
source_hash: "6a44a190"
translator: agent
reviewed_by: ""
---

La costante isoperimetrica è un estremo inferiore su tutti gli insiemi finiti. Ora troviamo la stessa informazione in un operatore. Come nella @sec:grow-harmonic, sia $\ell^2(G)$ lo spazio di Hilbert delle funzioni $f \colon G \to \mathbb{C}$ con $\sum |f(x)|^2 < \infty$, e sia
$$ (Af)(x) = \frac{1}{|S|} \sum_{s \in S} f(xs) . $$ {#eq:amen-average}
Quindi $A$ sostituisce il valore in $x$ con la media sui vicini. $A$ è autoaggiunto poiché $S$ è simmetrico, e $\|A\| \leq 1$ poiché $A$ è una media di operatori unitari. Quanto è vicina a $1$ la norma? Per la @prop:sptr-numerical-norm è l'estremo superiore di $|\langle Af, f \rangle|$ su tutte le $f$ con $\|f\| = 1$, e per continuità bastano le $f$ a supporto finito.

Per un insieme finito non vuoto $F$ sia $f = |F|^{-1/2} \, 1_F$, quindi $\|f\| = 1$. Allora $\langle Af, f \rangle$ è $\frac{1}{|S| \, |F|}$ volte il numero di coppie $(x, s)$ con $x \in F$ e $xs \in F$. Ci sono $|S| \, |F|$ coppie con $x \in F$, e per l'@eq:amen-count tra queste $|\partial F|$ hanno $xs \notin F$. Quindi
$$ 1 - \langle Af, f \rangle = \frac{|\partial F|}{|S| \, |F|} . $$ {#eq:amen-indicator}
Questa è un'identità esatta. I lacci che vengono da $1 \in S$ e gli elementi di ordine $2$ sono contati bene in tutti e due i membri. L'identità suggerisce la quantità
$$ \kappa = \frac{h(G, S)}{|S|} , \qquad 0 \leq \kappa \leq 1 . $$

::: theorem thm:amen-cheeger (Bordo e norma)
Per ogni gruppo finitamente generato $G$ e ogni insieme simmetrico finito $S$ di generatori
$$ \frac{\kappa^2}{2} \leq 1 - \sqrt{1 - \kappa^2} \leq 1 - \|A\| \leq \kappa . $$ {#eq:amen-cheeger}
:::

La maggiorazione di $1 - \|A\|$ dice che un insieme con bordo piccolo dà una funzione che $A$ cambia poco. Per la minorazione dobbiamo trovare un insieme a partire da una funzione. Come nella Sezione 7.3 prendiamo gli insiemi di livello.

::: proof
*Maggiorazione.* Per l'@eq:amen-indicator $\|A\| \geq 1 - |\partial F| / (|S| \, |F|)$ per ogni $F$ finito non vuoto. Prendi l'estremo inferiore su $F$ a destra.

*Minorazione.* Sia $f$ a supporto finito con $\|f\| = 1$. Poiché $|\langle Af, f \rangle| \leq \langle A|f|, |f| \rangle$, possiamo supporre che $f \geq 0$. Poni $\theta = \langle Af, f \rangle \geq 0$ e considera la somma
$$ I = \sum_{x \in G} \sum_{s \in S} |f(xs)^2 - f(x)^2| . $$

*La somma $I$ è grande.* Per $t > 0$ sia $F_t = \{ x : f(x)^2 > t \}$. Per una coppia $(x, s)$, il numero $|f(xs)^2 - f(x)^2|$ è la lunghezza dell'insieme dei $t > 0$ per cui esattamente uno tra $x$ e $xs$ sta in $F_t$. Per un $t$ fissato ci sono $2|\partial F_t|$ coppie di questo tipo, poiché ogni lato è visto da tutti e due gli estremi. Quindi
$$ I = 2 \int_0^\infty |\partial F_t| \, dt \geq 2h \int_0^\infty |F_t| \, dt = 2h \sum_x f(x)^2 = 2h , \qquad h = h(G, S) . $$

*La somma $I$ non è troppo grande.* Vale $|f(xs)^2 - f(x)^2| = |f(xs) - f(x)| \cdot (f(xs) + f(x))$. Sviluppa i quadrati e usa $\sum_x f(xs)^2 = 1$ per ogni $s$:
$$ \sum_{x, s} (f(xs) - f(x))^2 = 2|S|(1 - \theta) , \qquad \sum_{x, s} (f(xs) + f(x))^2 = 2|S|(1 + \theta) . $$
Per la disuguaglianza di Cauchy-Schwarz $I \leq 2|S| \sqrt{(1 - \theta)(1 + \theta)}$.

Le due stime insieme danno $h \leq |S| \sqrt{1 - \theta^2}$, quindi $\theta^2 \leq 1 - \kappa^2$. L'estremo superiore su $f$ dà $\|A\| \leq \sqrt{1 - \kappa^2}$. La prima disuguaglianza nell'@eq:amen-cheeger vale poiché $(1 - \frac12\kappa^2)^2 \geq 1 - \kappa^2$.
:::

::: theorem thm:amen-kesten (Criterio di Kesten)
Sia $S$ un insieme simmetrico finito di generatori di $G$, e sia $A$ l'operatore di media su $\ell^2(G)$. Le seguenti condizioni sono equivalenti:

1. $G$ è amenabile;
2. $\|A\| = 1$;
3. $1$ sta nello spettro di $A$.

Questo è il **criterio di Kesten**.
:::

::: proof
Per il @thm:amen-cheeger $\|A\| = 1$ vale esattamente quando $\kappa = 0$, cioè quando $h(G, S) = 0$. Se $1 \in \sigma(A)$, allora $\|A\| \geq 1$. Ora supponi $h(G, S) = 0$. Per l'@eq:amen-indicator l'estremo superiore di $\langle Af, f \rangle$ sui vettori unitari è almeno $1$, ed è al più $\|A\| \leq 1$. L'estremo superiore sta nello spettro di un operatore autoaggiunto (@thm:sptr-self-adjoint), quindi $1 \in \sigma(A)$.
:::

In un gruppo amenabile infinito $1$ sta nello spettro ma non è un autovalore: nessuna funzione di $\ell^2(G)$ è armonica tranne $0$ (@lem:grow-laplacian). In un gruppo finito le funzioni costanti sono autovettori.

## La norma per il gruppo libero

::: proposition prop:amen-free-norm (La norma per $F_2$)
Per $F_2$ con base $a, b$ e $S = \{ a^{\pm 1}, b^{\pm 1} \}$ si ha $\|A\| = \frac{\sqrt3}{2} = 0.8660\dots$
:::

::: proof
*Maggiorazione.* Qui $h = 2$ e $|S| = 4$, quindi $\kappa = \frac12$. Per il @thm:amen-cheeger $\|A\| \leq \sqrt{1 - \frac14} = \frac{\sqrt3}{2}$.

*Minorazione.* Per $n \geq 1$ sia $f_n(x) = 3^{-|x|/2}$ per $1 \leq |x| \leq n$, e $f_n(x) = 0$ per tutti gli altri $x$. Ci sono $4 \cdot 3^{k-1}$ parole di lunghezza $k$, quindi ogni $k$ da $1$ a $n$ contribuisce $\frac43$ a $\|f_n\|^2$, e $\|f_n\|^2 = \frac43 n$. Per $\langle Af_n, f_n \rangle$ sommiamo sui lati tra le lunghezze $k$ e $k + 1$ per $1 \leq k < n$. Ce ne sono $4 \cdot 3^k$, e ognuno è visto da tutti e due gli estremi:
$$ \langle Af_n, f_n \rangle = \frac14 \cdot 2 \sum_{k=1}^{n-1} 4 \cdot 3^k \cdot 3^{-k/2} \cdot 3^{-(k+1)/2} = \frac{2}{\sqrt3}(n - 1) . $$
Quindi $\|A\| \geq \frac{2}{\sqrt3}(n - 1) \cdot \frac{3}{4n} = \frac{\sqrt3}{2} \big( 1 - \frac1n \big)$ per ogni $n$.
:::

Il gruppo libero mostra che in generale la stima $\|A\| \leq \sqrt{1 - \kappa^2}$ non si può migliorare. I numeri nell'@eq:amen-cheeger sono $0.125 \leq 0.1340 \leq 0.1340 \leq 0.5$.

*Una seconda dimostrazione della maggiorazione.* Sia $q(x) = 3^{-|x|/2}$ su tutto $F_2$ (@fig:amen-radial). Un vertice $x \neq 1$ ha un vicino più corto e tre più lunghi, quindi
$$ (Aq)(x) = \tfrac14 \big( \sqrt3 + 3 \cdot \tfrac{1}{\sqrt3} \big) q(x) = \tfrac{\sqrt3}{2} \, q(x) . $$
Il vertice $1$ ha quattro vicini più lunghi, e $(Aq)(1) = \frac{1}{\sqrt3} \leq \frac{\sqrt3}{2}$. Quindi $q$ è una funzione positiva con $Aq \leq \frac{\sqrt3}{2} q$ ovunque. Per il criterio di Schur (@prop:bop-schur) questo dà $\|A\| \leq \frac{\sqrt3}{2}$. La funzione $q$ non sta in $\ell^2(F_2)$, e le funzioni $f_n$ ne sono pezzi finiti.

::: figure fig:amen-radial {fig=g17-amen-radial width=0.8}
La funzione $q(x) = 3^{-|x|/2}$ sull'albero. L'area di un disco è proporzionale a $q(x)^2 = 3^{-|x|}$. Tutte le parole di una stessa lunghezza $k \geq 1$ hanno insieme l'area $\frac43$ del disco in $1$, quindi la somma su tutte le lunghezze è infinita.
:::

::: check chk:amen-kesten
1. Calcola tutti i numeri nell'@eq:amen-cheeger per un gruppo con due elementi, una volta con $S = \{ s \}$ e una volta con $S = \{ 1, s \}$. Nel primo caso $-1$ sta nello spettro?
2. Sia $F_m$ un gruppo libero con base a $m$ elementi. Calcola $\kappa$ e la maggiorazione per $\|A\|$ dal teorema.
3. Perché $1_G$ non è ammessa come funzione $f$ per un $G$ infinito?
:::
