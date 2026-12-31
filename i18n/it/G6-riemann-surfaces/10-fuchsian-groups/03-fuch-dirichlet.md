---
title: Domini di Dirichlet
source: content/G6-riemann-surfaces/10-fuchsian-groups/03-fuch-dirichlet.md
source_hash: "e4f4b867"
translator: agent
reviewed_by: ""
---

Una piastrella di un gruppo fuchsiano si può costruire solo con le distanze. Prendi un punto $p$ e tutte le sue immagini, e assegna a ogni immagine i punti di $H$ più vicini a lei.

## Il dominio di un punto

Sia $\Gamma$ un gruppo fuchsiano. Chiamiamo un insieme chiuso $F \subset H$ un *dominio fondamentale* di $\Gamma$ se gli insiemi $gF$ con $g \in \Gamma$ ricoprono $H$ e i loro interni sono a due a due disgiunti.

::: definition def:fuch-dirichlet-domain (Dominio di Dirichlet)
Sia $p \in H$ un punto con $\Gamma_p = \{ 1 \}$. Il **dominio di Dirichlet** di $\Gamma$ con centro $p$ è
$$ D_p = \{ z \in H : d(z, p) \leq d(z, gp) \text{ per ogni } g \in \Gamma \} . $$
:::

::: lean def:fuch-dirichlet-domain
:::

Punti $p$ di questo tipo esistono. Per il @thm:fuch-discrete in ogni insieme compatto stanno solo un numero finito di punti ellittici. I punti con $d(z, p) = d(z, q)$, per $p \neq q$, formano l'*asse* di $p$ e $q$.

::: lemma lem:fuch-bisector (Assi dei segmenti) {lean="none: a bisector is a geodesic, and Mathlib has no geodesics in the upper half-plane"}
L'asse di due punti $p \neq q$ di $H$ è una geodetica. L'insieme dei punti $z$ con $d(z, p) \leq d(z, q)$ è uno dei suoi due semipiani, ed è convesso.
:::

::: proof
Un automorfismo porta la geodetica per $p$ e $q$ sulla circonferenza unitaria e il punto medio tra loro in $i$. Allora $q = - \bar{p}$, e possiamo supporre $\operatorname{Re} p > 0$. Per l'@eq:unfm-cosh, $d(z, p) \leq d(z, q)$ significa $|z - p| \leq |z + \bar{p}|$, cioè $\operatorname{Re} z \geq 0$. Il bordo è la geodetica $\operatorname{Re} z = 0$. Su una semicirconferenza o su una retta verticale $\operatorname{Re} z$ è monotono. Quindi un segmento con tutti e due gli estremi in $\operatorname{Re} z \geq 0$ resta lì dentro.
:::

::: theorem thm:fuch-dirichlet (Domini di Dirichlet) {lean="none: the sides of a Dirichlet domain are bisectors, which are geodesics, and Mathlib has no geodesics in the upper half-plane"}
Sia $\Gamma$ un gruppo fuchsiano e $D = D_p$ un dominio di Dirichlet.
1. $D$ è chiuso e convesso. In ogni disco chiuso centrato in $p$ è limitato da un numero finito di assi dei segmenti tra $p$ e i punti $gp$.
2. $D$ è un dominio fondamentale di $\Gamma$, e ogni insieme compatto incontra solo un numero finito degli insiemi $gD$.
3. $D$ è compatto se e solo se $H/\Gamma$ è compatto.
:::

::: proof
1. Per il @lem:fuch-bisector $D$ è un'intersezione di insiemi convessi chiusi. Sia $d(z, p) \leq R$. Se $d(z, gp) \leq d(z, p)$, allora $d(p, gp) \leq 2R$. Per il @thm:fuch-discrete questo vale solo per un numero finito di $g$.
2. L'orbita $\Gamma p$ non ha punti di accumulazione in $H$, quindi per ogni $z$ esiste un punto più vicino $gp$. Allora $d(z, gp) \leq d(z, hp)$ per ogni $h$, quindi $g^{-1} z \in D$. Così gli insiemi $gD$ ricoprono $H$. Sia $z$ un punto interno di $D$ e $g \neq 1$. Allora $d(z, p) < d(z, gp)$, poiché su un asse esistono punti vicini a $z$ più vicini a $gp$. Un punto interno sia di $D$ sia di $gD$ soddisferebbe questa disuguaglianza e, con lo stesso ragionamento applicato a $gD$, quella opposta. Se $gD$ contiene un $z$ con $d(z, p) \leq R$, allora $d(z, gp) \leq d(z, p) \leq R$ e $d(p, gp) \leq 2R$, quindi i $g$ di questo tipo sono in numero finito.
3. $D$ va su tutto $H/\Gamma$, quindi una direzione è chiara. Se $H/\Gamma$ è compatto, è coperto dalle immagini di un numero finito di dischi aperti $\{ d(z, p) < n \}$, quindi da uno solo di loro, di raggio $R$. Per $z \in D$ esiste allora un $g$ tale che $d(z, gp) < R$, quindi $d(z, p) < R$. Così $D$ è chiuso e limitato.
:::

La @fig:fuch-dirichlet mostra che la forma dipende da $p$. La Sezione 10.5 dimostra che l'area non dipende da $p$.

::: figure fig:fuch-dirichlet {fig=g6-fuch-dirichlet width=0.95}
Domini di Dirichlet nel disco per il gruppo dell'ottagono della Sezione 10.1. I punti sono le immagini del centro $p$, e le curve sottili sono gli assi dei segmenti tra $p$ e le sue immagini più vicine. (a) $p = 0$ dà l'ottagono regolare. (b) Un altro centro $p$ dà un poligono con più lati e la stessa area.
:::

## Lati e accoppiamenti

Sia $g \neq 1$. L'insieme $D \cap gD$ sta sull'asse di $p$ e $gp$, ed è convesso. Quindi è vuoto, oppure è un punto o un segmento geodetico, che può avere lunghezza infinita. In quest'ultimo caso è un *lato* di $D$. Un insieme $D \cap gD$ ridotto a un punto dà un vertice, e lo dà anche ogni estremo in $H$ di un lato.

Se $s = D \cap gD$ è un lato, allora $g^{-1} s = g^{-1} D \cap D$ è anche un lato. L'applicazione $g_s = g^{-1}$ manda $s$ in un lato $s'$, e $g_{s'} = g = g_s^{-1}$. Può succedere che $s' = s$. Allora $s$ sta sugli assi dei segmenti tra $p, gp$ e tra $p, g^{-1} p$. Quindi $gp = g^{-1} p$, e $g^2 = 1$. Per $z \in s$ il punto medio tra $z$ e $gz$ sta in $s$ ed è fissato da $g$. Quindi $g$ è ellittico di ordine $2$ e fissa il punto medio di $s$. In questo caso aggiungiamo il punto medio come vertice con angolo $\pi$, e $g_s$ scambia le due metà. Dopo questo, nessun lato è accoppiato con se stesso.

::: definition def:fuch-side-pairing (Accoppiamento dei lati) {lean="none: the definition uses the sides of a Dirichlet domain, which are geodesics, and Mathlib has no geodesics in the upper half-plane"}
Sia $P$ un poligono geodetico. Un **accoppiamento dei lati** di $P$ assegna a ogni lato $s$ un lato $s' \neq s$ e un automorfismo $g_s$ di $H$ con $g_s(s) = s'$, tali che $s'' = s$, $g_{s'} = g_s^{-1}$, e che $P$ e $g_s P$ stiano da parti opposte di $s'$.
:::

Quindi un dominio di Dirichlet che è un poligono geodetico ha un accoppiamento dei lati dato da elementi di $\Gamma$. Questi elementi bastano.

::: proposition prop:fuch-pairings-generate (Gli accoppiamenti generano il gruppo) {lean="none: the statement uses the side pairings of a Dirichlet domain, which need geodesics that Mathlib does not have"}
Sia $D$ un dominio di Dirichlet di $\Gamma$. Gli elementi $g_s$, al variare dei lati $s$ di $D$, generano $\Gamma$.
:::

::: proof
Sia $\Gamma'$ il sottogruppo che questi elementi generano. Sia $N$ l'insieme dei punti che appartengono ad almeno tre degli insiemi $gD$. Se $z \in D \cap gD \cap hD$ con $1, g, h$ distinti, allora $z$ sta sugli assi dei segmenti tra $p, gp$ e tra $p, hp$. Sono due geodetiche, poiché $gp$ è l'immagine speculare di $p$ rispetto alla prima. Si incontrano al più in un punto. Per la parte 2 del @thm:fuch-dirichlet ogni insieme compatto contiene solo un numero finito di punti di $N$. Quindi $H \setminus N$ è connesso.

Sia $A$ l'unione degli insiemi $gD$ con $g \in \Gamma'$ e $B$ l'unione degli altri. Tutti e due sono chiusi, poiché ogni insieme compatto incontra solo un numero finito di questi insiemi, e $A \cup B = H$. Supponi che $B$ non sia vuoto. Allora $A \setminus N$ e $B \setminus N$ non sono vuoti, e c'è un punto $z \in A \cap B$ fuori da $N$. Quindi $z$ appartiene esattamente a due insiemi, $gD$ con $g \in \Gamma'$ e $hD$ con $h \notin \Gamma'$. Un piccolo disco $U$ attorno a $z$ è coperto da questi due. Tutti e due hanno punti interni in $U$, poiché sono insiemi convessi con punti interni. Se $gD \cap hD \cap U$ fosse $\{ z \}$, allora l'insieme connesso $U \setminus \{ z \}$ sarebbe l'unione di due insiemi chiusi non vuoti e disgiunti. Quindi $gD \cap hD$ è un segmento, e $D \cap g^{-1} h D$ è un lato. Così $g^{-1} h \in \Gamma'$ e $h \in \Gamma'$: contraddizione.
:::

## Il gruppo modulare

Sia $S(z) = - 1/z$ e $T(z) = z + 1$. N5 mostra che ogni punto di $H$ ha un'immagine in $F = \{ z \in H : |\operatorname{Re} z| \leq \frac{1}{2}, \, |z| \geq 1 \}$ (@prop:ell-fundamental-domain). Non dimostra però che nessuna parte più piccola di $F$ ha questa proprietà. Poni $\rho = e^{2 \pi i/3}$.

::: proposition prop:fuch-modular-domain (Il dominio modulare)
$F$ è il dominio di Dirichlet di $\operatorname{PSL}(2, \mathbb{Z})$ con centro $2i$, e $S$ e $T$ generano $\operatorname{PSL}(2, \mathbb{Z})$. In $F$ i punti ellittici sono $i$, di ordine $2$, e $\rho$ e $\rho + 1$, di ordine $3$.
:::

::: proof
Se $M$ fissa $2i$, allora $4c^2 + d^2 = 1$ per l'@eq:fuch-imaginary-part. Quindi $c = 0$, e $M$ è una traslazione con un punto fisso, quindi $M = 1$. Gli assi dei segmenti tra $2i$ e $2i \pm 1$ sono le rette $\operatorname{Re} z = \pm \frac{1}{2}$. L'applicazione $z \mapsto 1/\bar{z}$ lascia invariata $m_H$, scambia $2i$ e $S(2i) = \frac{i}{2}$, e fissa la circonferenza unitaria. Quindi la circonferenza unitaria è il loro asse. Così $D_{2i} \subset F$.

Per $z \in F$ e interi $c, d$ si ha
$$ |cz + d|^2 = c^2 |z|^2 + 2cd \operatorname{Re} z + d^2 \geq c^2 - |cd| + d^2 , $$ {#eq:fuch-modular-estimate}
e questa è almeno $1$ se $(c, d) \neq (0, 0)$, poiché $c^2 - |cd| + d^2$ è allora un intero positivo. Se $z$ è un punto interno di $F$ e $c \neq 0$, la disuguaglianza è stretta. Supponi che $D_{2i} \neq F$. Allora esiste un punto interno $z$ di $F$ che non sta in $D_{2i}$. Un certo $M \neq 1$ lo porta in $D_{2i} \subset F$. Se $c \neq 0$, allora $\operatorname{Im} Mz < \operatorname{Im} z$. Ma l'@eq:fuch-modular-estimate per $M^{-1}$ e $Mz \in F$ dà $\operatorname{Im} z \leq \operatorname{Im} Mz$. Se $c = 0$, allora $M$ è una traslazione di un intero $b \neq 0$, e $|\operatorname{Re} Mz| > \frac{1}{2}$. Tutte e due le cose sono impossibili. Quindi $D_{2i} = F$. Ogni lato di $F$ sta sull'asse di $2i$ e di uno tra $2i \pm 1$ e $S(2i)$, quindi gli accoppiamenti sono $T^{\pm 1}$ e $S$. Generano il gruppo per la @prop:fuch-pairings-generate.

Sia $M \neq 1$ un elemento che fissa $z \in F$. Allora $c \neq 0$ e $|cz + d| = 1$, quindi c'è uguaglianza nell'@eq:fuch-modular-estimate e $c^2 - |cd| + d^2 = 1$. Quindi $|z| = 1$, e $(c, d) = \pm (1, 0)$, oppure $\pm (1, \pm 1)$ e allora $|\operatorname{Re} z| = \frac{1}{2}$. Nel primo caso $Mz = a - 1/z = a - \bar{z}$, quindi $a = 2 \operatorname{Re} z$ e $z$ è $i$, $\rho$ o $\rho + 1$. In $i$ solo $\pm (c, d) = (1, 0), (0, 1)$ soddisfano $|ci + d| = 1$, e in $\rho$ solo $(1, 0), (0, 1), (1, 1)$. Ogni coppia viene da al più un elemento dello stabilizzatore. Quindi gli ordini sono al più $2$ e $3$. Gli elementi $S$ e $ST$ fissano $i$ e $\rho$ e hanno questi ordini, e $T \rho = \rho + 1$.
:::

::: lean prop:fuch-modular-domain
:::

La @fig:fuch-modular mostra alcune delle immagini. Il punto $i$ è il punto medio dell'arco di $F$ che $S$ accoppia con se stesso.

::: figure fig:fuch-modular {fig=g6-fuch-modular width=0.95}
Il dominio modulare $F$ (in colore) e le sue immagini per parole brevi in $S$ e $T$. Le curve spesse delimitano $F$. Il punto $2i$ è il centro, $i$ ha ordine $2$, e $\rho$ e $\rho + 1$ hanno ordine $3$.
:::

::: algorithm alg:fuch-reduce (Riduzione al dominio modulare)
In ingresso: un punto $z \in H$.

In uscita: un punto $w \in F$ e una matrice $M \in \operatorname{SL}_2(\mathbb{Z})$ con $w = Mz$.
1. Poni $w = z$ e $M = I$.
2. Sia $n$ l'intero più vicino a $\operatorname{Re} w$. Sostituisci $w$ con $w - n$ e $M$ con $T^{-n} M$.
3. Se $|w| \geq 1$, restituisci $w$ e $M$. Altrimenti sostituisci $w$ con $- 1/w$ e $M$ con $SM$, e torna al passo 2.
:::

::: lean alg:fuch-reduce
:::

L'algoritmo si ferma. Al passo 3 la parte immaginaria di $w$ viene divisa per $|w|^2 < 1$, quindi cresce. Tutti i suoi valori sono della forma $\operatorname{Im} z / |cz + d|^2$ con $c$, $d$ interi. Solo un numero finito di coppie $(c, d)$ soddisfa $|cz + d| \leq 1$.

```go file=examples/G6/fuchsian/fuchsian.go region=reduce
// Reduce moves z into the modular domain F. It returns the image w and the
// matrix [a, b, c, d] with w = (az + b)/(cz + d). The tolerance is for
// rounding errors on the boundary arc of F.
func Reduce(z complex128) (complex128, [4]int) {
    w, m := z, [4]int{1, 0, 0, 1}
    for {
        n := int(math.Round(real(w)))
        w -= complex(float64(n), 0)
        m[0], m[1] = m[0]-n*m[2], m[1]-n*m[3]
        if cmplx.Abs(w) >= 1-1e-12 {
            return w, m
        }
        w = -1 / w
        m = [4]int{-m[2], -m[3], m[0], m[1]}
    }
}
```

Per $z = 0.3 + 0.1i$ il passo 2 non fa nulla, e $|z|^2 = 0.1$. Allora $S(z) = - \bar{z}/|z|^2 = - 3 + i$, e $T^3$ porta questo punto in $i$ (@fig:fuch-reduction). Quindi $z$ è un punto ellittico di ordine $2$.

::: figure fig:fuch-reduction {fig=g6-fuch-reduction width=0.9}
La riduzione di $z = 0.3 + 0.1i$. La freccia piena è $S$ e porta $z$ in $-3 + i$. La freccia tratteggiata è $T^3$ e porta questo punto in $i$ sul bordo di $F$ (in colore).
:::

::: check chk:fuch-dirichlet
1. Trova il dominio di Dirichlet del gruppo generato da $z \mapsto 4z$, con centro $i$.
2. Quale elemento di $\operatorname{PSL}(2, \mathbb{Z})$ dà l'asse $|z - 1| = 1$ di $2i$ e di un'immagine di $2i$? Serve per $F$?
3. Riduci $z = \frac{2 + i}{5}$.
:::
