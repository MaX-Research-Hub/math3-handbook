---
title: Soluzioni
source: content/G17-geometric-group-theory/08-property-t/solutions.md
source_hash: "bdd96611"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kazh-opening
1. Il più grande è $\|\pi(3)f_n - f_n\|^2 = \frac6n$. È minore di $\frac{1}{100}$ esattamente per $n > 600$.
2. Sposta $v$ di $|i - 1||v| = \sqrt2\,|v|$. I multipli di $4$ fissano $v$.
3. La media $\bar v$ è una somma finita. Per un gruppo infinito in generale non esiste una media su tutti gli elementi.
:::

::: answer chk:kazh-pairs
1. In una rappresentazione senza vettori fissi $\neq 0$ l'elemento $1$ agisce come $-1$. Quindi sposta $v$ di $2\|v\|$, e le coppie sono quelle con $\varepsilon \leq 2$. Questo è il numero $\sqrt{2m/(m - 1)}$ per $m = 2$.
2. Nessun elemento sposta $v$ di più di $2\|v\|$. Quindi per $\varepsilon > 2$ ogni vettore $\neq 0$ è $(S, \varepsilon)$-invariante, e ogni rappresentazione su uno spazio $\neq 0$ avrebbe un vettore fisso $\neq 0$. Ma in $\ell^2(G)$ con l'azione per traslazioni, il complemento ortogonale dei vettori fissi è una rappresentazione senza vettori fissi, ed è diverso da $0$ poiché $\delta_1$ non è fisso per $G \neq 1$.
3. Per il @lem:kazh-near con $\varepsilon = 1$ e $\delta = \frac{1}{10}$ si ha $\|v - Pv\| \leq \frac{1}{10}$. Quindi $\|Pv\|^2 = 1 - \|v - Pv\|^2 \geq \frac{99}{100}$, e $\|Pv\| \geq 0.994$.
:::

::: answer chk:kazh-first
1. Solo un numero finito di primi divide i denominatori degli elementi di un numero finito di matrici e delle loro inverse. Gli stessi primi bastano per tutti i prodotti, quindi la matrice $e_{12}(\frac1p)$ con un altro primo $p$ non è un loro prodotto. Per il @thm:kazh-generated il gruppo non ha la proprietà (T).
2. È $\mathbb{Z}/2 \times \mathbb{Z}/3$, con $6$ elementi.
3. È finito. Come sottogruppo finitamente generato di un gruppo a crescita polinomiale ha crescita polinomiale, quindi è amenabile, e ha la proprietà (T) come quoziente di $G$.
:::

::: answer chk:kazh-affine
1. $b(k) = kw$. Il punto $x$ è fisso se $x + kw = x$ per ogni $k$, quindi esiste un punto fisso esattamente quando $w = 0$. Allora tutti i punti sono fissi.
2. Il centro è il punto medio, e lì $r = 1 = \varrho$. In $a$ si ha $r(a) = 2$, e $r(b) = 2$. La disuguaglianza dice $4 \leq 8 + 8 - 4 = 12$.
3. $\|u(x) - u(y)\|^2 = 2 - 2e^{-\ln 2} = 1$, quindi la distanza è $1$. Per $\|x - y\| \to \infty$ il prodotto scalare $e^{-\|x - y\|^2/2}$ è positivo e tende a $0$.
:::

::: answer chk:kazh-zuk
1. $1 - (-1) = 2$ non sta in $S$, quindi il grafo ha due vertici e nessun lato. Non è connesso.
2. $2(2 - \frac{1}{\lambda_1}) = 1$ dà $\lambda_1 = \frac23$.
3. I lati sono $\{ a^{-1}, a \}$, $\{ a^{-1}, b \}$ e $\{ b^{-1}, a \}$. Quindi il grafo è il cammino $b, a^{-1}, a, b^{-1}$ con $\lambda_1 = \frac12$. La relazione dice $b = a^{-2}$, quindi il gruppo è $\mathbb{Z}$. Questo è il secondo caso dell'@ex:kazh-zuk-first.
:::

::: answer chk:kazh-sl3
1. Se $\mathbb{Z}^2$ fissa $v$, allora $\mu_v$ ha la massa $\|v\|^2$ nel punto $0$ e niente altrove. Per l'autovettore la massa è in $\theta_0$.
2. Allora confrontiamo solo $\mu(lE_+) = \mu_{\pi(u)v}(E_+)$ con $\mu(E_+)$, e non esiste una seconda immagine disgiunta. Non può esistere nessuna dimostrazione: le matrici $u^k$ e $\mathbb{Z}^2$ formano un gruppo risolubile infinito $G$. Per la dimostrazione del @thm:kazh-amenable $\ell^2(G)$ ha vettori quasi invarianti. Estesi con $0$ sono quasi invarianti per gli stessi elementi in $\ell^2(\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z}))$. Ma $\mathbb{Z}^2$ è infinito e lì non fissa nessuna funzione $\neq 0$.
3. La matrice è $ul$. Manda $E_+$ in $W_+$, poiché $l$ e $u$ mandano $W_+$ in se stesso.
:::

::: answer chk:kazh-expanders
1. $\cos\frac{2\pi}{n} > 0.99$ significa $\frac{2\pi}{n} < 0.14154$, quindi $n \geq 45$.
2. Almeno $\frac42 \cdot 0.1 \cdot 500 = 100$ lati.
3. $\mathbb{Z}$ non ha nessuna coppia di Kazhdan. Le funzioni su $\mathbb{Z}/n$ con somma $0$ non hanno vettori fissi $\neq 0$, ma nessun $\varepsilon > 0$ funziona per tutti gli $n$.
:::

::: answer chk:kazh-computer
1. $\Delta = 1 - s$ e $\Delta^2 = 1 - 2s + s^2 = 2\Delta$. Quindi $\Delta^2 - \varepsilon\Delta = (2 - \varepsilon)\Delta = \frac{2 - \varepsilon}{2}\Delta^*\Delta$. Questa è una somma di quadrati per $\varepsilon \leq 2$. Per $\varepsilon > 2$ è negativa nella rappresentazione con $s \mapsto -1$.
2. Nella rappresentazione in cui ogni $g$ agisce come $1$ l'elemento $b + R\Delta$ è la somma dei $b_g$. Se la somma è negativa, $b + R\Delta$ non è una somma di quadrati. Non è mai positiva, poiché è meno la somma dei quadrati delle somme dei coefficienti degli $\xi_i$. Quindi è $0$ solo se ogni $\xi_i$ ha somma dei coefficienti $0$.
3. $R \leq 10^{-6} \cdot 4^2 \cdot 10^4 = 0.16$.
:::

## Esercizi

::: solution exr:kazh-integers
Sia $M \geq 1$ maggiore di tutti i $|k|$ con $k \in S$. Poiché $|e^{ix} - 1| \leq |x|$, ogni $k \in S$ sposta $1$ di al più $M|\theta|$. Prendi $\theta = \min(1, \frac{\varepsilon}{2M})$. Allora $M|\theta| < \varepsilon$, quindi $v = 1$ è $(S, \varepsilon)$-invariante. Poiché $0 < \theta < 2\pi$, si ha $e^{i\theta} \neq 1$, e $1 \in \mathbb{Z}$ fissa solo $0$. Quindi nessuna coppia $(S, \varepsilon)$ è una coppia di Kazhdan di $\mathbb{Z}$.
:::

::: solution exr:kazh-free
*Un quoziente.* L'applicazione $F_2 \to \mathbb{Z}$ con $a \mapsto 1$ e $b \mapsto 0$ è suriettiva. Per il @cor:kazh-abelian $F_2$ non ha la proprietà (T).

*Un albero.* $F_2$ agisce a sinistra sul suo grafo di Cayley, che è un albero. Un lato da $x$ a $xs$ con $s \in \{ a, b \}$ va nel lato da $gx$ a $gxs$, quindi la direzione è conservata e non ci sono inversioni. Solo $1$ fissa un vertice. Quindi $F_2$ non ha la proprietà FA, e per il @cor:kazh-fa non ha la proprietà (T).
:::

::: solution exr:kazh-complete
Sia $f$ una funzione con somma $0$. Allora $(Af)(x) = \frac{1}{n - 1}\sum_{y \neq x} f(y) = -\frac{f(x)}{n - 1}$. Quindi tutti gli autovalori di $1 - A$ tranne l'autovalore semplice $0$ sono $1 + \frac{1}{n - 1} = \frac{n}{n - 1}$, e questo è il gap. È maggiore di $1$ per ogni $n$. Ma il numero $n - 1$ di lati in un vertice non è limitato, e in una famiglia di espansori è un numero fisso $d$.
:::

::: solution exr:kazh-constant-one
$\varepsilon = \sqrt{2(2 - 1)} = \sqrt2$. Nel grafo bipartito completo $(Af)(x)$ è la media di $f$ sull'altra parte. Quindi $A$ ha rango $2$, ed è $0$ sulle funzioni con media $0$ su ogni parte. La funzione costante ha autovalore $1$ per $A$. La funzione che vale $1$ su una parte e $-1$ sull'altra ha autovalore $-1$. Quindi $1 - A$ ha autovalori $0$, $1$ (con molteplicità $2m - 2 \geq 2$) e $2$, e $\lambda_1 = 1$.
:::

::: solution exr:kazh-generators
Ogni $s \in S$ è un prodotto di elementi di $S'$ e dei loro inversi. Sia $m \geq 1$ un numero tale che al più $m$ fattori bastino per ogni $s \in S$. Prendi $\varepsilon' = \frac{\varepsilon}{m}$. Sia $v$ un vettore $(S', \varepsilon')$-invariante di una rappresentazione $\pi$. Un inverso sposta $v$ della stessa lunghezza: $\|\pi(t^{-1})v - v\| = \|v - \pi(t)v\|$. Per un prodotto vale $\|\pi(gh)v - v\| \leq \|\pi(g)v - v\| + \|\pi(h)v - v\|$. Quindi ogni $s \in S$ sposta $v$ di meno di $m\varepsilon'\|v\| = \varepsilon\|v\|$. Quindi $\pi$ ha un vettore fisso $\neq 0$.
:::

::: solution exr:kazh-plane
Sia $B$ la matrice con una riga per ogni punto e una colonna per ogni retta, con elemento $1$ se il punto sta sulla retta. L'elemento di $BB^{\mathsf T}$ per due punti è il numero delle rette che passano per tutti e due. Quindi $BB^{\mathsf T} = qI + J$, dove tutti gli elementi di $J$ sono $1$. I suoi autovalori sono $q + (q^2 + q + 1) = (q + 1)^2$, una volta, per il vettore costante, e $q$, con molteplicità $q^2 + q$.

Tutti i vertici hanno $q + 1$ vicini, quindi $A = \frac{1}{q + 1}\begin{pmatrix} 0 & B \\ B^{\mathsf T} & 0 \end{pmatrix}$. La matrice $B$ è quadrata e invertibile. Se $BB^{\mathsf T}x = \sigma^2x$ con $\sigma > 0$ e $x \neq 0$, allora $\big( x, \pm\frac1\sigma B^{\mathsf T}x \big)$ sono autovettori della matrice a blocchi per $\pm\sigma$. Una base ortonormale di autovettori $x$ dà in questo modo tanti vettori indipendenti quanti sono i vertici del grafo. Quindi gli autovalori di $A$ sono $\pm1$, una volta ognuno, e $\pm\frac{\sqrt q}{q + 1}$. L'autovalore $1$ è semplice, quindi il grafo è connesso, e
$$ \lambda_1 = 1 - \frac{\sqrt q}{q + 1} . $$
La disuguaglianza $\frac{\sqrt q}{q + 1} < \frac12$ è equivalente a $(\sqrt q - 1)^2 > 0$, che vale per ogni $q \geq 2$.
:::

::: solution exr:kazh-index
Per il @thm:kazh-generated $G$ è finitamente generato, quindi lo è anche $H$ (@thm:wmet-finite-index). Per il @thm:kazh-delorme-guichardet basta mostrare che $H$ ha la proprietà (FH). Sia $\alpha$ un'azione isometrica affine di $H$ su uno spazio di Hilbert reale $\mathcal{H}$.

Sia $\mathcal{K}$ l'insieme delle applicazioni $f \colon G \to \mathcal{H}$ con $f(gh) = \alpha(h)^{-1}f(g)$ per ogni $g \in G$ e $h \in H$. Scegli $g_1, \dots, g_n$ con $G = g_1H \sqcup \dots \sqcup g_nH$. Un'applicazione $f \in \mathcal{K}$ è determinata dai valori $f(g_1), \dots, f(g_n)$, e questi si possono scegliere come vuoi. Quindi $\mathcal{K}$ è una copia dello spazio di Hilbert $\mathcal{H}^n$.

Il gruppo $G$ agisce su $\mathcal{K}$ con $(\gamma f)(x) = f(\gamma^{-1}x)$. Nelle coordinate di $\mathcal{H}^n$ scrivi $\gamma^{-1}g_i = g_jh$ con $h \in H$. Allora $(\gamma f)(g_i) = f(g_jh) = \alpha(h)^{-1}f(g_j)$. L'applicazione $i \mapsto j$ è una permutazione. Quindi $\gamma$ permuta le $n$ coordinate e applica un'isometria affine a ognuna. Questa è un'azione isometrica affine di $G$ su $\mathcal{H}^n$. Poiché $G$ ha la proprietà (FH), $G$ fissa qualche $f \in \mathcal{K}$. Allora $f$ è un'applicazione costante con valore $z$, e $z = f(h) = \alpha(h)^{-1}f(1) = \alpha(h)^{-1}z$ per ogni $h \in H$. Quindi $z$ è un punto fisso di $\alpha$.
:::

::: solution exr:kazh-one-end
Sia $G$ infinito con la proprietà (T). È finitamente generato, quindi per il @thm:gend-number ha uno, due o infinite estremità. Un gruppo infinito non ha $0$ estremità.

Supponi che $G$ abbia due estremità. Per il @thm:gend-two ha un sottogruppo di indice finito isomorfo a $\mathbb{Z}$. Per l'@exr:kazh-index $\mathbb{Z}$ avrebbe la proprietà (T), una contraddizione.

Supponi che $G$ abbia infinite estremità. Per il @thm:bsth-stallings $G$ è un amalgama $A *_C B$ con $C \neq A$ e $C \neq B$, oppure è un'estensione HNN. Nel primo caso il @thm:bsth-fa mostra che $G$ non ha la proprietà FA. Un'estensione HNN ha un omomorfismo suriettivo su $\mathbb{Z}$ che manda la lettera stabile in $1$, quindi lo stesso teorema si applica. Tutti e due i casi contraddicono il @cor:kazh-fa.
:::

::: solution exr:kazh-extension
Tutti e due i gruppi sono finitamente generati per il @thm:kazh-generated. Generatori di $N$ insieme a un elemento di $G$ per ogni generatore di $G/N$ generano $G$. Per il @thm:kazh-delorme-guichardet basta mostrare che $G$ ha la proprietà (FH).

Sia $\alpha$ un'azione isometrica affine di $G$ su $\mathcal{H}$ con parte lineare $\pi$. Il gruppo $N$ ha la proprietà (FH), quindi l'insieme $\mathcal{F}$ dei punti fissati da $N$ non è vuoto. Sia $z \in \mathcal{F}$. Per $y \in \mathcal{H}$ e $n \in N$ si ha $\alpha(n)y - \alpha(n)z = \pi(n)(y - z)$. Quindi $y \in \mathcal{F}$ esattamente quando $y - z$ appartiene al sottospazio chiuso $\mathcal{H}^N$ dei vettori fissati da $\pi(N)$, e $\mathcal{F} = z + \mathcal{H}^N$.

Poiché $N$ è normale, $G$ manda $\mathcal{F}$ in se stesso: per $y \in \mathcal{F}$ si ha $\alpha(n)\alpha(g)y = \alpha(g)\alpha(g^{-1}ng)y = \alpha(g)y$. Il sottogruppo $N$ agisce su $\mathcal{F}$ come identità, quindi $G/N$ agisce su $\mathcal{F}$. Prendi $z$ come origine di $\mathcal{F}$. Allora $\mathcal{F}$ è lo spazio di Hilbert $\mathcal{H}^N$, e $G/N$ agisce su di esso con $x \mapsto \pi(g)x + (\alpha(g)z - z)$, un'azione isometrica affine. Ha un punto fisso per la proprietà (FH) di $G/N$, e questo è un punto fisso di $G$.
:::

::: solution exr:kazh-embedding
Sia $V$ l'insieme dei vertici, $\varphi \colon V \to \mathcal{H}$, e $m = \frac1n\sum_x \varphi(x)$. Come spazio $\mathcal{H}$ possiamo prendere lo spazio generato dai valori, che ha dimensione finita, con coordinate ortonormali. Per ogni coordinata, e quindi per $\varphi$ stesso,
$$ \lambda_1 \sum_x \|\varphi(x) - m\|^2 \leq \frac1d \sum_{\{x,y\}} \|\varphi(x) - \varphi(y)\|^2 , $$
con la somma sui lati a destra. Ci sono $\frac{dn}{2}$ lati, e ognuno ha lunghezza al più $b$ in $\mathcal{H}$. Quindi il secondo membro è al più $\frac{nb^2}{2}$. La media su tutte le coppie $(x, y) \in V \times V$ è quindi
$$ \frac{1}{n^2} \sum_{x,y} \|\varphi(x) - \varphi(y)\|^2 = \frac2n \sum_x \|\varphi(x) - m\|^2 \leq \frac{b^2}{\lambda_1} . $$

A distanza al più $r$ da un vertice ci sono al più $1 + d + \dots + d^r < d^{r+1} \leq \frac n2$ vertici. Quindi per almeno metà di tutte le coppie $d(x, y) > r$, e per queste $\|\varphi(x) - \varphi(y)\| \geq ar$. La media è almeno $\frac12a^2r^2$. Quindi $\frac12a^2r^2 \leq b^2/\lambda_1$, che è la disuguaglianza $\frac ba \geq r\sqrt{\lambda_1/2}$.

In una famiglia di espansori $\lambda_1 \geq c$ e $d$ è fisso. Il più grande $r$ è circa $\log n/\log d$, quindi il rapporto $\frac ba$ cresce almeno come una costante per $\log n$. Nessun numero va bene per tutti i grafi della famiglia.
:::

::: solution exr:kazh-free-pair
Seguiamo la dimostrazione del @thm:kazh-relative con il quadrato $Q$ dei punti con $|x|, |y| < \frac16$. Per $|x| \geq \frac16$ si ha $|e(x) - 1|^2 = 4\sin^2\pi x \geq 1$. Quindi $\mu(|x| \geq \frac16) \leq \varepsilon^2$, e il complementare di $Q$ ha misura al più $2\varepsilon^2$.

Le coordinate di $u^2(x, y) = (x + 2y, y)$ e $l^2(x, y) = (x, 2x + y)$ per $(x, y) \in Q$ sono in valore assoluto minori di $\frac36 = \frac12$, quindi non facciamo il giro del toro. Per $x > 0$, $y \geq 0$ la prima immagine ha una prima coordinata maggiore della seconda, e nella seconda immagine vale il contrario. Quindi $u^2E_+$ e $l^2E_+$ sono sottoinsiemi disgiunti di $W_+$. Per $x \leq 0$, $y > 0$ le immagini con le inverse sono $(x - 2y, y)$ e $(x, y - 2x)$. Stanno in $W_-$, la prima con $|x - 2y| > |y|$ e la seconda con $|y - 2x| > |x|$. Quindi anche queste immagini sono disgiunte.

La matrice trasposta di $u^2$ è $l^2$, quindi l'@eq:kazh-transpose e il @lem:kazh-measure danno come prima $\mu(E_\pm) \leq 2\varepsilon + r_\pm$, ora con $r_+ + r_- \leq 2\varepsilon^2$. In tutto
$$ 1 \leq 4\varepsilon + r_+ + r_- + 2\varepsilon^2 \leq 4\varepsilon + 4\varepsilon^2 . $$
Per $\varepsilon = \frac15$ il secondo membro è $0.96$, una contraddizione.
:::

::: solution exr:kazh-explicit
*Proiezioni per insiemi di Borel.* Per polarizzazione il @lem:kazh-measure dà misure complesse $\mu_{v,w}$ su $\mathbb{T}^2$ con $\langle \pi(m)v, w \rangle = \int e(m \cdot \theta) \, d\mu_{v,w}(\theta)$. Sono le uniche, quindi $\mu_{v,w}$ è lineare in $v$ e lineare coniugata in $w$, e $\mu_{v,v} = \mu_v$ ha massa totale $\|v\|^2$. Quindi ogni funzione di Borel limitata $f$ su $\mathbb{T}^2$ determina un operatore limitato $E(f)$ con $\langle E(f)v, w \rangle = \int f \, d\mu_{v,w}$, e $E(\bar f) = E(f)^*$.

Si ha $E(fh) = E(f)E(h)$ se $f$ e $h$ sono combinazioni delle funzioni $e(m \cdot \theta)$. Per $h$ fisso questo dice che le misure $h\mu_{v,w}$ e $\mu_{E(h)v,w}$ danno gli stessi integrali di queste funzioni $f$. Quindi sono uguali, e la formula vale per tutte le funzioni di Borel limitate $f$. Ora fissa una $f$ così. La formula dice che $f\mu_{v,w}$ e $\mu_{v,E(f)^*w}$ coincidono sulle combinazioni $h$, quindi anche queste sono uguali, e la formula vale per ogni $f$ e $h$.

Per un insieme di Borel $B$ sia $E(B)$ l'operatore della sua funzione indicatrice. Allora $E(B)^2 = E(B) = E(B)^*$, quindi $E(B)$ è una proiezione ortogonale, e $\|E(B)v\|^2 = \mu_v(B)$. Per insiemi disgiunti il prodotto delle proiezioni è $0$, quindi le parti di un vettore in essi sono ortogonali. Per l'@eq:kazh-transpose
$$ E(B)\pi(g) = \pi(g)E(g^{\mathsf T}B) , \qquad \text{quindi} \qquad \|E(B)\pi(g)v\| = \|E(g^{\mathsf T}B)v\| . $$

*La disuguaglianza.* Sia $v$ un vettore unitario che $e_1, e_2, u, l$ spostano di al più $\varepsilon < \frac12$, e supponi che $\mathbb{Z}^2$ non fissi nessun vettore $\neq 0$. Usiamo $Q$ ed $E_\pm = W_\pm \cap Q$ come nel testo. Sia $p_\pm = \|E(E_\pm)v\|$. Il complementare di $Q$ ha misura al più $\varepsilon^2$, quindi
$$ p_+^2 + p_-^2 \geq 1 - \varepsilon^2 . $$
Sia $w = \pi(l)v - v$, quindi $\|w\| \leq \varepsilon$. Poiché $l^{\mathsf T} = u$, la formula sopra con $B = E_+$ e con $B = u^{-1}E_-$ dà
$$ \begin{aligned} \|E(uE_+)v\| &= \|E(E_+)(v + w)\| \geq p_+ - \|E(E_+)w\| , \\ p_- = \|E(E_-)v\| &= \|E(u^{-1}E_-)(v + w)\| \leq \|E(u^{-1}E_-)v\| + \|E(u^{-1}E_-)w\| . \end{aligned} $$
Gli insiemi $E_+ \subseteq W_+$ e $u^{-1}E_- \subseteq W_-$ sono disgiunti, quindi le parti di $w$ in essi sono ortogonali, e la somma dei quadrati delle loro lunghezze è al più $\varepsilon^2$. Per la disuguaglianza triangolare in $\mathbb{R}^2$
$$ \big( \|E(uE_+)v\|^2 + \|E(u^{-1}E_-)v\|^2 \big)^{1/2} \geq (p_+^2 + p_-^2)^{1/2} - \varepsilon \geq \sqrt{1 - \varepsilon^2} - \varepsilon > 0 . $$
Lo stesso vale per $lE_+$ e $l^{-1}E_-$ con $\pi(u)$. I quattro insiemi $uE_+$, $lE_+$, $u^{-1}E_-$, $l^{-1}E_-$ sono disgiunti. Quindi
$$ 1 \geq 2\big( \sqrt{1 - \varepsilon^2} - \varepsilon \big)^2 . $$

*L'angolo.* Sia $\varepsilon = \sin\varphi$ con $0 \leq \varphi < 30^\circ$. Allora $\sqrt{1 - \varepsilon^2} - \varepsilon = \cos\varphi - \sin\varphi = \sqrt2\cos(\varphi + 45^\circ)$. La disuguaglianza dice $\cos(\varphi + 45^\circ) \leq \frac12$, quindi $\varphi \geq 15^\circ$.

Ora sia $v$ un vettore unitario $(S, \sin 15^\circ)$-invariante. Gli elementi di $S$, in numero finito, lo spostano di al più un certo $\varepsilon < \sin 15^\circ$. Quindi $\mathbb{Z}^2$ fissa un vettore $\neq 0$. Il numero in [@shalom1999] è $\frac{1}{10}$.
:::

::: solution exr:kazh-frobenius
*Il numero ottimale.* La matrice della moltiplicazione per $\Delta$ su $\mathbb{R}[G]$ è simmetrica e commuta con le moltiplicazioni dall'altra parte. Se $\varepsilon$ è al più il suo più piccolo autovalore positivo $\varepsilon_0$, allora la matrice di $c = \Delta^2 - \varepsilon\Delta$ è semidefinita positiva. La sua radice quadrata è un polinomio in questa matrice, quindi è la moltiplicazione per un elemento $q = q^*$ di $\mathbb{R}[G]$, e $c = q^*q$. Se $\varepsilon > \varepsilon_0$, allora $c$ ha un autovalore negativo in questa rappresentazione, quindi non è una somma di quadrati. Il programma dà $\varepsilon_0 = 1.835752$.

Possiamo verificare questo a mano. Oltre alle rappresentazioni con $a \mapsto 1$, che danno $0$ e $4 - 2 - 2\cos\frac{2\pi}{3} = 3$, ce ne sono due di dimensione $3$. Lì $a$ è diagonale con elementi $\zeta, \zeta^2, \zeta^4$, per $\zeta = e^{2\pi i/7}$ o il suo inverso, e $t$ permuta le coordinate. Quindi $t + t^{-1} = J - I$, e $\Delta = 5 - (C + J)$ con la matrice diagonale $C$ dei numeri $2\cos\frac{2\pi j}{7}$ per $j = 1, 2, 4$. Questi numeri sono le radici di $h(y) = y^3 + y^2 - 2y - 1$. Il polinomio caratteristico di $C + J$ è $h(y) - h'(y) = y^3 - 2y^2 - 4y + 1$. La sua radice più grande è $3.164248$, e $\varepsilon_0 = 5 - 3.164248$.

*I certificati.* La funzione `Certificate` dà

| denominatore | $10^2$ | $10^3$ | $10^6$ |
|---|---|---|---|
| $\varepsilon'$ | 0.0864 | 1.6859 | 1.8348 |

Tutti e tre sono dimostrazioni con frazioni esatte. Quindi anche due cifre decimali dimostrano la proprietà (T), ma con una costante bassa. Un gruppo finito ce l'ha comunque. Gli stessi passaggi con un programma di ricerca funzionano per gruppi infiniti.
:::

::: solution exr:kazh-lean-gap
La disuguaglianza è equivalente a $\sqrt2 < \frac32$, e questa vale poiché $(\frac32)^2 = \frac94 > 2$.

```lean
theorem seven_generators_gap : (1 : ℝ) / 2 < 1 - √2 / 3 := by
  have h : √2 < 3 / 2 := (Real.sqrt_lt' (by norm_num)).mpr (by norm_num)
  linarith
```
:::
