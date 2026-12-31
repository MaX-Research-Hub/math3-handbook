---
title: Incollaggio di poligoni e poliedri
source: content/G8-riemannian-geometry/10-space-forms/08-scc-hyperbolic.md
source_hash: "14c56936"
translator: agent
reviewed_by: ""
---

## Il teorema di incollaggio

Un *poligono convesso* in $M_k^2$ è un'intersezione di un numero finito di semipiani che è compatta e ha punti interni. Per $k > 0$ deve inoltre stare in un emisfero aperto. Un poliedro convesso in $M_k^3$ è definito allo stesso modo.

::: theorem thm:scc-gluing (Incollaggio)
1. Prendi un numero finito di poligoni convessi in $M_k^2$. Raggruppa i loro lati in coppie di lati distinti, che possono appartenere allo stesso poligono, e incolla i due lati di ogni coppia con un'isometria. Supponi che gli angoli in ogni classe di vertici incollati abbiano somma $2\pi$. Allora il risultato $X$ è una superficie chiusa con una metrica di curvatura costante $k$. Su ogni poligono è la metrica data. $X$ può avere più componenti.
2. Prendi un numero finito di poliedri convessi in $M_k^3$. Raggruppa le loro facce in coppie di facce distinte. Incolla la faccia $F$ di $P$ alla faccia compagna $F'$ di $P'$ con un'isometria di $M_k^3$ che conserva l'orientamento. Porta $F$ in $F'$ e $P$ nel lato di $F'$ dove non sta $P'$. Supponi che gli angoli diedri in ogni classe di spigoli incollati abbiano somma $2\pi$. Allora $X$ è una varietà orientabile chiusa di dimensione $3$ con una metrica di curvatura costante $k$. Su ogni poliedro è la metrica data.

Ogni componente di $X$ è completa, quindi è un quoziente di $M_k^2$ o $M_k^3$.
:::

::: proof
*Dimensione 2.* Un punto $x \in X$ è una classe finita di punti dei poligoni. Per $r$ piccolo sia $U_r(x)$ l'immagine di tutti i punti a distanza minore di $r$ da un punto della classe. Costruiamo una carta $\varphi_x$ da $U_r(x)$ su un disco di raggio $r$ in $M_k^2$ che è un'isometria a pezzi su ogni poligono.

Se $x$ è un punto interno di un poligono, questo è chiaro. Se $x$ sta dentro un lato, i pezzi sono due semidischi. Un'isometria di $M_k^2$ prolunga l'applicazione di incollaggio e mette i semidischi sui lati opposti della retta. Se $x$ è una classe di vertici, i pezzi sono settori. Parti da un settore, attraversa uno dei suoi lati verso il settore successivo, esci da questo per l'altro lato, e così via. Ogni settore ha due lati e ogni lato ha un compagno. Così il cammino si chiude dopo aver incontrato ogni settore della classe una volta. Metti i settori in questo ordine attorno a un punto $o$ di $M_k^2$. Le applicazioni di incollaggio conservano la distanza dal vertice, quindi i lati combaciano. La somma degli angoli è $2\pi$, quindi l'ultimo lato cade sul primo, e anche questi due combaciano.

Per $w \in U_r(x)$ e $s$ piccolo i pezzi di $U_s(w)$ stanno in $\varphi_x$ come in $\varphi_w$, perché le applicazioni di incollaggio sono le stesse. Quindi lì $\varphi_x$ è $\varphi_w$ seguita da un'isometria di $M_k^2$. Quindi i cambi di carta sono localmente isometrie di $M_k^2$, e le metriche delle carte coincidono. Due classi diverse $x$, $y$ sono insiemi finiti senza punti comuni, quindi $U_r(x)$ e $U_r(y)$ sono disgiunti per $r$ piccolo, e $X$ è uno spazio di Hausdorff. È l'immagine di un insieme compatto, quindi è compatto, e per il @thm:hori-hopf-rinow ogni componente è completa. L'ultima frase è il @thm:scc-killing-hopf.

*Dimensione 3, facce e spigoli.* Per i punti interni ai poliedri o interni alle facce le carte sono come prima. Per un punto interno a uno spigolo $e$ di $P$ disponi i poliedri della classe di $e$ attorno allo spigolo, come abbiamo fatto con i settori. Gli angoli hanno somma $2\pi$, quindi l'ultima faccia cade sul piano della prima. La composizione $h$ delle applicazioni di incollaggio è un'isometria di $M_k^3$ che porta $e$ in sé, e la prima faccia in sé, e conserva il lato di questa faccia su cui sta $P$. Quindi $h$ è $1$, oppure è la riflessione rispetto al piano ortogonale a $e$ per il suo punto medio. La seconda applicazione cambia l'orientamento. Quindi $h = 1$, l'incollaggio si chiude, e punti diversi di $e$ non vengono incollati.

*Vertici.* Sia $x$ una classe di vertici. Per un vertice $v$ di $P$ nella classe, i versori in $v$ che puntano dentro $P$ formano un poligono convesso nella sfera unitaria $S^2$ dello spazio tangente. I suoi lati corrispondono alle facce in $v$. I suoi vertici corrispondono agli spigoli, e i suoi angoli sono gli angoli diedri. Le derivate delle applicazioni di incollaggio incollano i lati di questi poligoni a coppie. Per il caso degli spigoli, gli angoli in ogni classe hanno somma $2\pi$. Per la parte 1 il risultato $\Sigma$ è una superficie chiusa con $K = 1$. È orientabile, perché le applicazioni di incollaggio conservano l'orientamento. È connessa, perché i punti della classe $x$ sono uniti da catene di applicazioni di incollaggio. Per il @thm:scc-killing-hopf e il @thm:scc-even $\Sigma$ è $S^2$ o $\mathbb{R}P^2$. Poiché è orientabile, esiste un'isometria $I$ da $\Sigma$ alla sfera unitaria di $T_oM_k^3$ per un punto $o$. La carta manda il punto a distanza $t < r$ da $v$ nella direzione $\xi$ nel punto a distanza $t$ da $o$ nella direzione $I(\xi)$. Su ogni pezzo $I$ è la restrizione di un'isometria lineare, quindi lì la carta è un'isometria. Il resto della dimostrazione è lo stesso che in dimensione 2.
:::

La condizione sugli spigoli basta: nei vertici non c'è nulla da verificare. Ma per questo serve l'orientamento.

::: corollary cor:scc-genus (Tutti i generi)
Ogni superficie orientabile chiusa di genere $g \ge 2$ ha una metrica con $K = -1$.
:::

::: proof
Prendi il poligono regolare di $\mathbb{H}^2$ con $4g$ lati e angolo $\frac{\pi}{2g}$. Esiste per l'@ex:scc-regular, poiché $\frac{\pi}{2g} < \pi - \frac{\pi}{2g}$, e $\cosh R = \cot^2\frac{\pi}{4g}$. Incolla i suoi lati secondo la parola $a_1b_1a_1^{-1}b_1^{-1} \cdots a_gb_ga_g^{-1}b_g^{-1}$ di $M_g$. Hanno tutti la stessa lunghezza. Per la @prop:svk-surfaces tutti i vertici stanno in un'unica classe, e la somma degli angoli è $4g \cdot \frac{\pi}{2g} = 2\pi$. Ora usa il @thm:scc-gluing.
:::

::: example ex:scc-octagon (Lati opposti dell'ottagono)
L'ottagono (@fig:scc-octagon) abbia vertici $v_0, \dots, v_7$ e lati $s_j = v_jv_{j+1}$, con indici modulo $8$. La traslazione che manda $s_{j+4}$ in $s_j$ manda $v_{j+4}$ in $v_{j+1}$. Quindi $v_i$ è incollato a $v_{i-3}$ e poiché $3$ è primo con $8$, tutti i vertici stanno in una sola classe. L'angolo $\frac{\pi}{4}$ dà la somma $2\pi$. Lungo il bordo la parola è $ab^{-1}cd^{-1}a^{-1}bc^{-1}d$. La superficie è orientabile, con $\chi = 1 - 4 + 1 = -2$. Quindi la superficie ha genere $2$ (per il @thm:cw-classification) e la sua area è $4\pi$.
:::

::: figure fig:scc-octagon {fig=g8-scc-octagon width=1.0}
(a) L'ottagono regolare con angoli $\frac{\pi}{4}$ nel modello del disco. Le frecce mostrano le coppie di lati opposti. Tutti e otto gli angoli diventano un solo punto. (b) L'ottagono $P$ e le otto immagini $a_kP$, che lo incontrano lungo un lato. La linea tratteggiata è l'asse di $a_0$. La sua parte interna a $P$ diventa una geodetica chiusa di lunghezza $3.05714$.
:::

## Lo spazio di Seifert e Weber

Sia $P$ un dodecaedro regolare in $M_k^3$ con raggio inscritto $r$ e angolo diedro $\delta$. Le direzioni dal centro $o$ a due facce vicine formano un angolo $\omega$ con $\cos\omega = \frac{1}{\sqrt{5}}$. Il piano per $o$ con queste direzioni è ortogonale allo spigolo comune. In questo piano $o$, il centro di una faccia e il punto dello spigolo formano un triangolo con angoli $\frac{\omega}{2}$, $\frac{\pi}{2}$ e $\frac{\delta}{2}$. Il lato $r$ è opposto a $\frac{\delta}{2}$. Quindi l'@eq:scc-angle-law dà
$$ \cos\frac{\delta}{2} = \sin\frac{\omega}{2}\ \mathrm{cs}_k(r) , \qquad \sin\frac{\omega}{2} = 0.525731 . $$ {#eq:scc-dihedral}

::: example ex:scc-seifert-weber (Tre dodecaedri)
Per $k = 0$ ottieni $\delta = 116.565°$ per ogni $r$. Per $k = 1$ l'angolo cresce con $r$, e $\delta = 120°$ dà $\cos r = 0.951057$, quindi $r = 18°$, come nella @prop:scc-poincare. Per $k = -1$ si riduce, e $\delta = 72°$ dà $\cosh r = 1.53884$ e $r = 0.99638$. Nella proiezione di $\mathbb{H}^3$ da $o$ in cui le rette iperboliche sono segmenti rettilinei, un punto a distanza $t$ da $o$ ha distanza $\tanh t$ dal centro della palla unitaria. Lì $P$ è un dodecaedro euclideo con raggio inscritto $\tanh r = 0.7601$ e raggio circoscritto $0.7601/0.794654 = 0.956 < 1$. Quindi i suoi vertici sono punti di $\mathbb{H}^3$, e $P$ è compatto.

Incolla ogni faccia a quella opposta con la traslazione di $2r$ lungo l'asse e una rotazione di $\frac{3}{10}$ di giro completo. I $30$ spigoli formano sei classi di cinque (@exr:scc-seifert-weber), e $5 \cdot 72° = 360°$. Per il @thm:scc-gluing il risultato è una varietà orientabile compatta con $K = -1$. È lo **spazio di Seifert-Weber** [@weberseifert1933].
:::

::: check chk:scc-hyperbolic
1. Incolla i lati opposti di un esagono regolare di $\mathbb{R}^2$ per traslazioni. Quante classi di vertici ci sono? La condizione è soddisfatta?
2. Incolla i lati di un quadrato di $\mathbb{R}^2$ secondo la parola $aabb$. La condizione è soddisfatta, e quale superficie ottieni? Quale angolo deve avere un esagono regolare perché la parola sia $aabbcc$?
3. Quale genere ottieni da un poligono regolare con $12$ lati e una sola classe di vertici, se la parola è orientabile? Trova il suo angolo.
:::
