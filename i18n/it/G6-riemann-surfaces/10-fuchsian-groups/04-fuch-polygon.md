---
title: Il teorema del poligono di Poincaré
source: content/G6-riemann-surfaces/10-fuchsian-groups/04-fuch-polygon.md
source_hash: "5fe03f57"
translator: agent
reviewed_by: ""
---

Nella Sezione 10.3 siamo passati da un gruppo a un poligono. Ora partiamo da un poligono e da un accoppiamento dei lati e ci chiediamo se il poligono è una piastrella. L'unica cosa da controllare è la somma degli angoli nei vertici che vengono incollati insieme.

## Cicli di vertici

Sia $P$ un poligono geodetico compatto con un accoppiamento dei lati $s \mapsto g_s$. Percorri $P$ in senso antiorario. Sia $s$ il lato che parte dal vertice $v$. Poiché $P$ e $g_s P$ stanno da parti opposte di $s'$, l'applicazione $g_s$ inverte la direzione, e $\sigma(v) = g_s(v)$ è il vertice in cui $s'$ termina. Quindi $\sigma$ è una permutazione dei vertici, e i suoi cicli sono i *cicli di vertici* di $P$. Sono gli insiemi di vertici che vengono incollati in un unico punto.

Sia $v_0$ un vertice, $v_k = \sigma^k(v_0)$, sia $s_k$ il lato che parte da $v_k$, e sia $n$ la lunghezza del ciclo, quindi $v_n = v_0$. Poni
$$ h_0 = 1 , \qquad h_k = g_{s_0}^{-1} g_{s_1}^{-1} \cdots g_{s_{k-1}}^{-1} . $$ {#eq:fuch-cycle}
Allora $h_k v_k = v_0$. I poligoni $h_k P$ e $h_{k+1} P$ hanno in comune il lato $h_k s_k$ e stanno da parti opposte. Quindi $P, h_1 P, h_2 P, \dots$ si dispongono attorno a $v_0$ in ordine orario, ognuno adiacente al precedente (@fig:fuch-triangle). Dal lato $s_0$ al lato $h_n s_n = h_n s_0$ ruotiamo per la somma degli angoli di $P$ nei punti $v_1, \dots, v_n$, la *somma degli angoli* del ciclo. Quindi $h_n$ è la rotazione attorno a $v_0$ in senso orario di un angolo uguale alla somma degli angoli.

## Il teorema

::: theorem thm:fuch-poincare-polygon (Teorema del poligono di Poincaré, caso compatto) {lean="none: the proof needs a covering argument for the tiling by the images of the polygon, which Mathlib does not have"}
Sia $P$ un poligono geodetico compatto con un accoppiamento dei lati $s \mapsto g_s$. Supponi che per ogni ciclo di vertici la somma degli angoli sia $\frac{2 \pi}{m}$ con un intero $m \geq 1$. Sia $\Gamma$ il gruppo generato dai $g_s$.
1. $\Gamma$ è un gruppo fuchsiano, $P$ è un suo dominio fondamentale e $H/\Gamma$ è lo spazio ottenuto da $P$ incollando $s$ a $s'$ con $g_s$ per ogni $s$.
2. Lo stabilizzatore $\Gamma_v$ di un vertice $v$ ha $m$ elementi, dove $\frac{2 \pi}{m}$ è la somma degli angoli del suo ciclo. Ogni punto di $P$ che non è un vertice ha stabilizzatore banale.
3. Tutte le relazioni tra i $g_s$ seguono da $g_{s'} = g_s^{-1}$ e dalle relazioni $h_n^m = 1$, una per ogni ciclo.
:::

::: proof
Sia $G$ il gruppo con un generatore per ogni lato e con le relazioni della parte 3. Valgono in $\Gamma$, poiché $h_n$ è una rotazione di $\frac{2 \pi}{m}$. Quindi esiste un omomorfismo da $G$ su $\Gamma$, e con questo $G$ agisce su $H$. Incolliamo copie $\{ g \} \times P$ di $P$, una per ogni $g \in G$. Sia $Z$ il quoziente di $G \times P$, con $G$ discreto, rispetto alla relazione di equivalenza generata da
$$ (g, x) \sim (g g_s^{-1}, g_s x) \qquad (x \in s) . $$ {#eq:fuch-gluing}
L'applicazione $\varphi(g, x) = gx$ è ben definita su $Z$. Dimostriamo che $\varphi \colon Z \to H$ è un omeomorfismo.

*Dischi.* Affermiamo che ogni punto $z = [(g, x)]$ di $Z$ ha un intorno $N_\varepsilon(z)$ che $\varphi$ manda omeomorficamente sul disco $B(gx, \varepsilon)$ di raggio $\varepsilon$ attorno a $gx$, se $\varepsilon$ è abbastanza piccolo. Per l'azione di $G$ possiamo supporre $g = 1$. Se $x$ è un punto interno di $P$, la sua classe ha un solo elemento. Se $x$ è interno a un lato, la classe è formata da $(1, x)$ e $(g_s^{-1}, g_s x)$, e incolliamo due semidischi. Sia $x = v_0$ un vertice. La classe è formata dagli elementi $(h_k, v_k)$, $k \geq 0$, dove $h_k$ è ora il prodotto @eq:fuch-cycle in $G$. Vale $v_{nm} = v_0$ e $h_{nm} = h_n^m = 1$. Per $0 < k < nm$ si ha $(h_k, v_k) \neq (1, v_0)$. Questo è chiaro se $v_k \neq v_0$, e altrimenti $k = nj$ e $h_n^j$ agisce come rotazione di angolo $\frac{2 \pi j}{m}$. Quindi la classe ha $nm$ elementi. Gli $nm$ settori $h_k (P \cap B(v_k, \varepsilon))$ si dispongono attorno a $v_0$, ognuno incollato al successivo lungo un raggio, con somma degli angoli $m \cdot \frac{2 \pi}{m} = 2 \pi$. Quindi ricoprono esattamente una volta il disco $B(v_0, \varepsilon)$.

*Hausdorff.* Siano $z \neq z'$ in $Z$. Se $\varphi(z) \neq \varphi(z')$, le controimmagini di dischi disgiunti li separano. Se $\varphi(z) = \varphi(z') = w$, prendi $\varepsilon$ abbastanza piccolo per tutti e due. Un punto comune di $N_\varepsilon(z)$ e $N_\varepsilon(z')$ appartiene a una copia $\{ g \} \times P$ che appartiene a tutte e due. Allora tutte e due le classi contengono $(g, g^{-1} w)$, e $z = z'$.

*Un raggio.* Troviamo $r > 0$ tale che $\varepsilon = r$ sia ammissibile per ogni $z$. Per $x \in P$ sia $\varepsilon_x$ un valore ammissibile per $[(1, x)]$. Se $y \in P$ e $d(x, y) < \frac{1}{2} \varepsilon_x$, allora la controimmagine di $B(y, \frac{1}{2} \varepsilon_x)$ in $N_{\varepsilon_x}$ mostra che $\frac{1}{2} \varepsilon_x$ è ammissibile per $[(1, y)]$. Un numero finito di dischi $B(x, \frac{1}{2} \varepsilon_x)$ ricopre il compatto $P$. Sia $r$ il minimo dei loro raggi.

*Rivestimento.* Sia $w \in H$ e $U = B(w, \frac{r}{2})$. Se $\varphi(z) \in U$, allora $U \subset B(\varphi(z), r)$, e $N_r(z)$ contiene un aperto $V_z$ con $z \in V_z$ che $\varphi$ manda omeomorficamente su $U$. Se $V_z$ incontra $V_{z'}$, allora sono uguali, poiché le due inverse $U \to Z$ coincidono su un insieme aperto, chiuso e non vuoto. Per dimostrare che è chiuso usiamo che $Z$ è di Hausdorff. Quindi $\varphi^{-1}(U)$ è un'unione disgiunta di questi fogli. Se è vuoto per un $w$, allora nessun punto di $U$ è nell'immagine. Quindi l'immagine è aperta e chiusa, e $\varphi$ è suriettiva. Quindi $\varphi$ è un'applicazione di rivestimento.

Lo spazio $Z$ è connesso, poiché lo è $P$, e le copie di $g$ e $g g_s^{-1}$ hanno un lato in comune. Poiché $H$ è semplicemente connesso, l'identità di $H$ ha un sollevamento $H \to Z$ attraverso un punto qualsiasi $z$ (@cor:covr-simply-connected-lift). La sua immagine è aperta e chiusa, quindi è $Z$, e $\varphi$ è un omeomorfismo.

*Le affermazioni.* Se $g \in G$ agisce come identità, allora $\varphi(g, x) = \varphi(1, x)$ per un punto interno $x$ di $P$, quindi $(g, x) \sim (1, x)$ e $g = 1$. Quindi $G = \Gamma$, il che dimostra la parte 3. Gli insiemi $gP$ ricoprono $H$. Se $x$ è un punto interno di $P$ e $x = gy$ con $y \in P$, allora $(1, x) \sim (g, y)$, quindi $g = 1$. Quindi $P$ è un dominio fondamentale. In particolare $gx$ sta fuori da un intorno fissato di $x$ per ogni $g \neq 1$, quindi $\Gamma$ è discreto. Lo stabilizzatore di $x \in P$ è formato dai $g$ tali che $(g, x) \sim (1, x)$. Le classi sopra danno la parte 2. Due punti $x$, $y$ di $P$ stanno nella stessa orbita esattamente quando $(1, x) \sim (g, y)$ per qualche $g$, cioè quando sono incollati. Quindi $P \to H/\Gamma$ induce una biiezione continua dallo spazio incollato su $H/\Gamma$. Lo spazio incollato è compatto. Lo spazio $H/\Gamma$ è di Hausdorff per ogni gruppo fuchsiano $\Gamma$: siano $x$ e $y$ punti di orbite diverse, e $K$ un disco chiuso che li contiene tutti e due nel suo interno. Per il @thm:fuch-discrete solo un numero finito di $gK$ incontra $K$, e $gx \neq y$ per ogni $g$. Quindi dischi piccoli attorno a $x$ e $y$ hanno orbite disgiunte. Quindi la biiezione è un omeomorfismo.
:::

Questo è il caso compatto del **teorema del poligono di Poincaré** [@poincare1882]. Il teorema vale anche per un poligono con vertici all'infinito, purché per ogni ciclo di questi vertici l'elemento $h_n$ dell'@eq:fuch-cycle sia parabolico. Enunciamo il risultato senza dimostrazione [@beardon1983] e lo usiamo solo nei commenti.

::: figure fig:fuch-triangle {fig=g6-fuch-triangle width=1.0}
(a) Un ciclo di vertici di lunghezza $n = 2$ con somma degli angoli $\frac{2 \pi}{3}$. Tre volte due copie di $P$ riempiono il disco attorno a $v_0$. (b) La tassellazione del disco con triangoli di angoli $\frac{\pi}{2}$, $\frac{\pi}{3}$, $\frac{\pi}{7}$. Un triangolo ombreggiato e un vicino bianco insieme formano un dominio fondamentale del gruppo $\Delta(2, 3, 7)$. Quattordici triangoli attorno a un punto con angoli $\frac{\pi}{7}$ formano un ettagono della tassellazione $\{ 7, 3 \}$.
:::

::: example ex:fuch-octagon-group (Il gruppo dell'ottagono)
Sia $P$ l'ottagono dell'@ex:fuch-octagon. Per la @prop:svk-surfaces la sua parola di incollamento fa di tutti i vertici un solo punto, quindi c'è un solo ciclo, con somma degli angoli $8 \cdot \frac{\pi}{4} = 2 \pi$ e $m = 1$. Quindi le immagini di $P$ formano una tassellazione del disco. Il gruppo $\Gamma$ non ha elementi ellittici, e $\mathbb{D}/\Gamma$ è una superficie compatta di genere $2$. Per la parte 3 l'unica relazione è $h_8 = 1$, che ha la forma della relazione di $\pi_1(M_2)$ nella @prop:svk-surfaces.
:::

Allo stesso modo il poligono regolare con $4g$ lati e angoli $\frac{2 \pi}{4g}$ dà una superficie di ogni genere $g \geq 2$.

## Gruppi triangolari

::: proposition prop:fuch-triangle-groups (Gruppi triangolari) {lean="none: the proof uses the polygon theorem of Poincaré and hyperbolic area, which Mathlib does not have"}
Siano $p, q, r \geq 2$ interi con $\frac{1}{p} + \frac{1}{q} + \frac{1}{r} < 1$. Esiste un triangolo geodetico $ABC$ con angoli $\frac{\pi}{p}$, $\frac{\pi}{q}$, $\frac{\pi}{r}$ in $A$, $B$, $C$. Siano $x$ e $y$ le rotazioni attorno ad $A$ e $B$ di angoli $\frac{2 \pi}{p}$ e $\frac{2 \pi}{q}$, tutte e due antiorarie. Il gruppo $\Delta(p, q, r)$ generato da $x$ e $y$ è fuchsiano, con le relazioni $x^p = y^q = (xy)^r = 1$, dalle quali seguono tutte le altre. Il triangolo e la sua immagine speculare rispetto ad $AB$ formano un dominio fondamentale di area $2 \pi \big( 1 - \frac{1}{p} - \frac{1}{q} - \frac{1}{r} \big)$.
:::

::: proof
Poni $A = 0$ in $\mathbb{D}$, un lato sul raggio $[0, 1)$ e un altro sulla semiretta di angolo $\frac{\pi}{p}$. Sia $B$ su $[0, 1)$, e traccia la geodetica per $B$ che forma l'angolo $\frac{\pi}{q}$ con $BA$. Se $B$ è vicino a $0$, il triangolo è piccolo e la sua area tende a $0$, quindi l'angolo in $C$ tende a $\pi - \frac{\pi}{p} - \frac{\pi}{q} > \frac{\pi}{r}$. Se $B$ è vicino alla circonferenza unitaria, la geodetica per $B$ resta vicina al punto $1$ e non incontra la semiretta. Quindi, mentre $B$ si allontana da $0$, a un certo momento il punto $C$ raggiunge la circonferenza unitaria. Fino ad allora l'angolo in $C$ varia in modo continuo, e tende a $0$. Quindi assume il valore $\frac{\pi}{r}$.

Etichetta $A$, $B$, $C$ in senso antiorario. Sia $C'$ l'immagine speculare di $C$, e sia $P$ il quadrilatero $A C' B C$. I suoi angoli in $A$, $C'$, $B$, $C$ sono $\frac{2 \pi}{p}$, $\frac{\pi}{r}$, $\frac{2 \pi}{q}$, $\frac{\pi}{r}$. Sono tutti al più $\pi$, quindi $P$ è convesso. L'applicazione $x$ porta il lato $AC'$ in $AC$, e $y$ porta $BC$ in $BC'$. Questo è un accoppiamento dei lati con cicli $\{ A \}$, $\{ B \}$ e $\{ C, C' \}$, le cui somme degli angoli sono $\frac{2 \pi}{p}$, $\frac{2 \pi}{q}$ e $\frac{2 \pi}{r}$. Le relazioni dei cicli sono, a meno di inversi, $x^p = 1$, $y^q = 1$ e $(xy)^r = 1$, poiché $y$ porta $C$ in $C'$ e $x$ riporta $C'$ in $C$. Applica ora il @thm:fuch-poincare-polygon e la @prop:fuch-triangle-area.
:::

I gruppi $\Delta(p, q, r)$ sono i **gruppi triangolari**. La @fig:fuch-triangle (b) mostra $(2, 3, 7)$.

::: check chk:fuch-polygon
1. Un quadrato con lati opposti incollati ha un ciclo di vertici. Perché nessun quadrato di $H$ soddisfa la condizione del teorema con questo incollamento e $m = 1$? Quali angoli danno $m = 2$?
2. Per quali $n \geq 3$ esiste l'ettagono regolare con angoli $\frac{2 \pi}{n}$?
3. Calcola l'area del dominio fondamentale di $\Delta(2, 4, 5)$.
:::
