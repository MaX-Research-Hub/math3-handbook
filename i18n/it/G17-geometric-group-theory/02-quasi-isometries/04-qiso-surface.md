---
title: Gruppi di superficie
source: content/G17-geometric-group-theory/02-quasi-isometries/04-qiso-surface.md
source_hash: "b6e065aa"
translator: agent
reviewed_by: ""
---

La superficie chiusa orientabile $M_g$ di genere $g$ è un $4g$-gono con i lati incollati a coppie (@prop:svk-surfaces). Per $g = 1$ copie di un quadrato ricoprono il piano, quattro in ogni vertice. Per $g \geq 2$ tutti i $4g$ vertici diventano un unico punto, quindi $4g$ copie devono incontrarsi in un vertice. Il piano euclideo non ha un ottagono regolare con angoli $\frac{\pi}{4}$. Il piano iperbolico sì.

## Distanze nel piano iperbolico

Sia $\mathbb{H}^2$ il semipiano superiore con la metrica $\frac{dx^2 + dy^2}{y^2}$ e con $d(z, w)$, l'estremo inferiore delle lunghezze delle curve lisce a tratti da $z$ a $w$. Sia $\mathbb{D}$ il disco aperto unità.

::: proposition prop:qiso-hyperbolic (Distanza, disco e legge dei coseni)
1. Due punti qualsiasi di $\mathbb{H}^2$ sono uniti da un segmento di una retta verticale o di una semicirconferenza con centro sull'asse reale. Questo segmento è la curva più breve tra loro. $\mathbb{H}^2$ è uno spazio geodetico proprio, e
$$ \cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} . $$ {#eq:qiso-half-plane}
2. L'applicazione $z \mapsto \frac{z - i}{z + i}$ da $\mathbb{H}^2$ a $\mathbb{D}$ conserva gli angoli e porta la distanza in
$$ \cosh d(z, w) = 1 + \frac{2|z - w|^2}{(1 - |z|^2)(1 - |w|^2)} . $$ {#eq:qiso-disc}
In particolare $d(0, w) = r$ esattamente quando $|w| = \tanh \frac{r}{2}$.
3. In un triangolo con lati $a, b, c$ e angolo $\gamma$ opposto a $c$,
$$ \cosh c = \cosh a \cosh b - \sinh a \sinh b \cos\gamma . $$ {#eq:qiso-cosine}
:::

::: proof
1. Una curva $x(t) + iy(t)$ da $ia$ a $ib$ ha lunghezza $\int \frac{\sqrt{x'^2 + y'^2}}{y} dt \geq \int \frac{|y'|}{y} dt \geq |\log \frac{b}{a}|$, con uguaglianza solo se percorre la retta verticale senza tornare indietro. Ora siano $z, w$ due punti qualsiasi. Se hanno parti reali uguali, traslali sull'asse immaginario. Altrimenti prendi la semicirconferenza per $z$ e $w$ con centro sull'asse reale, e trasla uno dei suoi estremi in $0$. L'isometria $z \mapsto \frac{z}{|z|^2}$ (@thm:ccs-hyperbolic-curvature) la manda su una retta verticale, che trasliamo sull'asse immaginario.

Il secondo membro dell'@eq:qiso-half-plane non cambia per traslazioni. Non cambia per $z \mapsto \frac{z}{|z|^2}$, poiché questa applicazione divide $|z - w|$ per $|z||w|$ e $\operatorname{Im} z$ per $|z|^2$. Per $ia$ e $ib$ vale $\frac{a^2 + b^2}{2ab} = \cosh \log \frac{b}{a}$. Questo dimostra la formula. Per la formula, $d$ induce la topologia usuale. Su una palla intorno a $z$, $|\log \frac{\operatorname{Im} w}{\operatorname{Im} z}|$ e quindi $|z - w|$ sono limitati, quindi una palla chiusa è un insieme chiuso e limitato a distanza positiva dall'asse reale, ed è compatto.

2. Sia $z' = \frac{z - i}{z + i}$. Allora $1 - |z'|^2 = \frac{4 \operatorname{Im} z}{|z + i|^2}$ e $z' - w' = \frac{2i(z - w)}{(z + i)(w + i)}$. Sostituisci nel secondo membro dell'@eq:qiso-disc e confronta con l'@eq:qiso-half-plane. L'applicazione ha derivata complessa diversa da $0$, quindi conserva gli angoli. Per $z = 0$ ottieni $\cosh d = \frac{1 + |w|^2}{1 - |w|^2}$, che è $\cosh r$ per $|w| = \tanh \frac{r}{2}$.

3. Le isometrie $z \mapsto \lambda z + t$ di $\mathbb{H}^2$ con $\lambda > 0$ mandano ogni punto in $i$. Quindi possiamo usare $\mathbb{D}$ e porre il vertice con angolo $\gamma$ in $0$. Le rotazioni intorno a $0$ sono isometrie, e l'asse immaginario di $\mathbb{H}^2$ va su un diametro, quindi le curve più brevi da $0$ sono i raggi. Gli altri due vertici sono $p$ e $s e^{i\gamma}$ con $p = \tanh \frac{a}{2}$ e $s = \tanh \frac{b}{2}$. Allora l'@eq:qiso-disc dà
$$ \cosh c = 1 + \frac{2(p^2 + s^2 - 2ps\cos\gamma)}{(1 - p^2)(1 - s^2)} = \frac{(1 + p^2)(1 + s^2) - 4ps\cos\gamma}{(1 - p^2)(1 - s^2)} . $$
Ora usa $\cosh a = \frac{1 + p^2}{1 - p^2}$ e $\sinh a = \frac{2p}{1 - p^2}$, e lo stesso per $b$ e $s$.
:::

::: example ex:qiso-modular (Un'azione non cocompatta)
Una matrice con righe $(a, b)$ e $(c, d)$ in $SL(2, \mathbb{Z})$ agisce su $\mathbb{H}^2$ con $\gamma z = \frac{az + b}{cz + d}$. Per l'@eq:qiso-half-plane, $2\cosh d(i, \gamma i) = a^2 + b^2 + c^2 + d^2$. Quindi vale la proprietà 2 della @def:qiso-geometric-action. Ma $\operatorname{Im} \gamma i = \frac{1}{c^2 + d^2} \leq 1$, quindi il punto $ie^r$ ha distanza almeno $r$ dall'orbita di $i$, per ogni $r$. La proprietà 3 non vale, e il @thm:qiso-svarc-milnor non dice niente. Infatti $SL(2, \mathbb{Z})$ ha un sottogruppo libero di indice finito (Capitolo 6), e non è quasi-isometrico a $\mathbb{H}^2$ (@exr:qiso-tree-plane).
:::

## L'ottagono e i suoi moti

Un triangolo rettangolo con cateti $a, b$, ipotenusa $c$ e angoli $\alpha, \beta$ opposti ad $a, b$ soddisfa $\cosh c = \cosh a \cosh b$. La legge dei coseni negli altri due vertici dà $\cos\alpha = \frac{\cosh a \sinh b}{\sinh c}$ e $\cos\beta = \frac{\cosh b \sinh a}{\sinh c}$. Da $1 - \cos^2\beta$ ottieni $\sin\beta = \frac{\sinh b}{\sinh c}$. Quindi
$$ \cosh a = \frac{\cos\alpha}{\sin\beta} , \qquad \cosh c = \cot\alpha \cot\beta . $$ {#eq:qiso-right-triangle}

Prendi un triangolo rettangolo con due cateti di lunghezza $r$. I suoi due angoli acuti sono uguali e, per l'@eq:qiso-right-triangle, valgono $\frac{\pi}{4g}$ se $\cosh r = \cot \frac{\pi}{4g}$. Un $r > 0$ così esiste per $g \geq 2$. Disponi $8g$ copie di questo triangolo intorno al punto $0$, ognuna l'immagine speculare della successiva. Formano un $4g$-gono regolare $P$ con angoli $2 \cdot \frac{\pi}{4g} = \frac{\pi}{2g}$ (@fig:qiso-octagon).

Numera i lati $0, 1, \dots, 4g - 1$ in senso positivo, e sia $v_k$ il vertice tra i lati $k - 1$ e $k$. Il lato $j(k)$ è il compagno del lato $k$, con $j(k) = k + 2$ se $k$ dà resto $0$ o $1$ modulo $4$, e $j(k) = k - 2$ altrimenti. Sia $t_k$ il moto di $\mathbb{H}^2$ che conserva l'orientazione e manda il lato $j(k)$ sul lato $k$ con gli estremi in ordine inverso. Manda $P$ nel poligono oltre il lato $k$. Allora $t_{j(k)} = t_k^{-1}$.

::: figure fig:qiso-octagon {fig=g17-qiso-octagon width=1.0}
L'ottagono $P$ per $g = 2$ nel disco. (a) Uno dei $16$ triangoli, con raggio inscritto $r = 1.5286$, raggio circoscritto $R = 2.4485$ e angoli $\frac{\pi}{8}$. (b) L'accoppiamento dei lati. Il moto $t_k$ manda il lato alla coda di una freccia sul lato $k$ alla sua punta. Lati dello stesso colore sono compagni.
:::

::: theorem thm:qiso-octagon (I gruppi di superficie agiscono sul piano iperbolico)
Sia $g \geq 2$, e sia $\Gamma$ il gruppo delle isometrie di $\mathbb{H}^2$ generate da $t_0, \dots, t_{4g-1}$.

1. I poligoni $\gamma P$ con $\gamma \in \Gamma$ ricoprono $\mathbb{H}^2$, e due di essi distinti non hanno punti interni in comune.
2. Le relazioni che definiscono $\Gamma$ sono $t_{j(k)} = t_k^{-1}$ e
$$ [t_0, t_1^{-1}] \, [t_4, t_5^{-1}] \cdots [t_{4g-4}, t_{4g-3}^{-1}] = 1 . $$ {#eq:qiso-surface-relation}
Quindi $\Gamma \cong \pi_1(M_g)$.
3. $\Gamma$ agisce liberamente e geometricamente su $\mathbb{H}^2$, quindi $\pi_1(M_g)$ è quasi-isometrico a $\mathbb{H}^2$.
:::

::: proof
*La relazione.* Gira intorno al vertice $v_0$. Il lato $k$ va da $v_k$ a $v_{k+1}$, e $t_k$ manda $v_{j(k)+1}$ in $v_k$. Quindi se sei nel poligono $\gamma P$ in $\gamma v_k$ e attraversi il suo lato $\gamma(\text{lato } k)$, entri in $\gamma t_k P$ e ti trovi nel suo vertice $\gamma t_k v_{j(k)+1}$. Il lato successivo lì è quello di numero $j(k) + 1$. Partendo da $k = 0$ ottieni i numeri $0, 3, 2, 1, 4, 7, 6, 5, 8, \dots$ e dopo $4g$ passi di nuovo $0$, quindi compaiono tutti i vertici. La somma dei $4g$ angoli è $2\pi$. Quindi $t_0 t_3 t_2 t_1 t_4 t_7 t_6 t_5 \cdots$ fissa $v_0$ e la direzione del lato $0$ in esso, ed è $1$. Con $t_3 = t_1^{-1}$, $t_2 = t_0^{-1}$ e così via ottieni @eq:qiso-surface-relation.

*Uno spazio di poligoni.* Sia $\hat\Gamma$ il gruppo astratto con questi generatori e queste relazioni, e sia $\rho \colon \hat\Gamma \to \Gamma$ la proiezione. Incolla le copie $\{h\} \times P$, $h \in \hat\Gamma$, lungo i loro lati: il punto $(h, t_k x)$ è incollato a $(h t_k, x)$ per ogni $k$ e ogni $x$ nel lato $j(k)$. Sia $X$ il quoziente, con $\hat\Gamma$ che agisce a sinistra. L'applicazione $\delta \colon X \to \mathbb{H}^2$, $\delta[h, x] = \rho(h)x$, è ben definita e continua. Mostriamo che $\delta$ è un omeomorfismo. Un punto $[h, x]$ ha un rappresentante se $x$ è un punto interno di $P$, due se $x$ sta su un lato, e $4g$ se $x$ è un vertice. Quest'ultimo numero vale perché il cammino intorno al vertice si chiude in $\hat\Gamma$. Due rappresentanti diversi non hanno mai la stessa seconda coordinata. Per $s$ piccolo sia $U_s[h, x]$ l'insieme di tutti i $[h', x'']$ tali che $d(x', x'') < s$ per un rappresentante $(h', x')$ di $[h, x]$. È formato da un disco, due semidischi o $4g$ settori di angolo totale $2\pi$, incollati lungo raggi come le loro immagini stanno in $\mathbb{H}^2$. Quindi $U_s$ è aperto, e $\delta$ lo manda omeomorficamente sul disco aperto di raggio $s$ intorno a $\delta[h, x]$.

Per l'azione di $\hat\Gamma$, quanto piccolo deve essere $s$ dipende solo da $x \in P$. Per ogni $x$ prendi un raggio $s_x$ che funzioni. Un numero finito di dischi con centri $x_i$ e raggi $\frac12 s_{x_i}$ ricopre il compatto $P$. Sia $\epsilon$ il più piccolo di questi raggi. Allora ogni $\xi \in X$ ha un intorno aperto $V_\xi$ che $\delta$ manda omeomorficamente sul disco di raggio $\epsilon$ intorno a $\delta(\xi)$.

$X$ è uno spazio di Hausdorff. Sia $\xi \neq \eta$. Se $\delta(\xi) \neq \delta(\eta)$, prendi le controimmagini di dischi disgiunti. Se $\delta(\xi) = \delta(\eta)$ e l'insieme aperto $U_s(\xi) \cap U_s(\eta)$ non è vuoto, allora contiene un punto $[h, z]$ con $z$ interno a $P$. Quindi $\xi = [h, x]$ e $\eta = [h, y]$ con $\rho(h)x = \rho(h)y$. Quindi $x = y$ e $\xi = \eta$, una contraddizione.

$\delta$ è un'applicazione di rivestimento. Per ogni $\delta(\xi)$ l'immagine contiene il disco di raggio $\epsilon$ intorno ad esso, quindi $\delta$ è suriettiva. Sia $p \in \mathbb{H}^2$, e sia $E$ il disco di raggio $\frac{\epsilon}{2}$ intorno a $p$. Per $\delta(\xi) = p$ sia $V'_\xi$ la parte di $V_\xi$ sopra $E$. Se $\delta(\eta) \in E$, allora il segmento da $\delta(\eta)$ a $p$ ha un sollevamento in $V_\eta$ che parte da $\eta$ e arriva a un punto $\xi$ sopra $p$. In uno spazio di Hausdorff un omeomorfismo locale ha al più un sollevamento di un segmento con un dato punto iniziale: l'insieme dove due sollevamenti coincidono è chiuso e aperto. Quindi $\eta \in V'_\xi$, per questo $\xi$ e per nessun altro. La controimmagine di $E$ è unione disgiunta degli insiemi $V'_\xi$.

$X$ è connesso per archi, poiché i $t_k$ generano $\hat\Gamma$, e $\mathbb{H}^2$ è semplicemente connesso. Quindi $\delta$ è iniettiva, per il sollevamento delle omotopie (@thm:covr-homotopy-lifting).

*Conclusione.* Sia $\rho(h)$ un'isometria che fissa un punto $\delta[h', x]$. Allora $[hh', x] = [h', x]$, quindi $hh' = h'$ e $h = 1$. Quindi $\rho$ è un isomorfismo e $\Gamma$ agisce liberamente. Le parti 1 e 2 seguono, con la presentazione di $\pi_1(M_g)$ nella @prop:svk-surfaces per $a_i = t_{4i-4}$ e $b_i = t_{4i-3}^{-1}$. Per la parte 3, il compatto $P$ incontra ogni orbita. Sia $B$ una palla. Il compatto $\delta^{-1}(B)$ è coperto da un numero finito degli insiemi aperti $U_s$, e ognuno di essi incontra al più $4g$ poligoni. Quindi $B$ incontra solo un numero finito di poligoni, diciamo $\gamma P$ con $\gamma \in F$. Se $p$ e $\gamma p$ stanno in $B$ e $p \in \gamma' P$, allora $\gamma'$ e $\gamma\gamma'$ stanno in $F$, quindi c'è solo un numero finito di $\gamma$ così. Ora usa il @thm:qiso-svarc-milnor.
:::

Il quoziente $\mathbb{H}^2 / \Gamma$ è $P$ con i lati incollati, quindi è la superficie $M_g$ con una metrica di curvatura $-1$. La @fig:qiso-tiling mostra la tassellazione e il gruppo.

::: figure fig:qiso-tiling {fig=g17-qiso-tiling width=1.0}
(a) L'ottagono $P$ e tutti i $\gamma P$ per $\gamma$ di lunghezza al più $3$ negli otto generatori. (b) I centri degli ottagoni per lunghezza al più $2$ con un lato tra due ottagoni che hanno un lato in comune. È una parte del grafo di Cayley di $\pi_1(M_2)$.
:::

::: example ex:qiso-octagon-numbers (Numeri per il genere 2)
Qui $\cosh r = \cot \frac{\pi}{8} = 1 + \sqrt2$, quindi $r = 1.5286$, e $\cosh R = \cot^2 \frac{\pi}{8} = 3 + 2\sqrt2$, quindi $R = 2.4485$. Il lato di $P$ è $2r = 3.0571$, e questa è anche la distanza tra i centri di due vicini. L'area è $16$ triangoli per $\pi - \frac{\pi}{2} - \frac{\pi}{8} - \frac{\pi}{8} = \frac{\pi}{4}$ (@prop:ccs-hyperbolic-area), in totale $4\pi = 12.5664$. Per il genere $g$ è $4\pi(g - 1)$.
:::

## L'orbita con un programma

Un programma può memorizzare un'isometria di $\mathbb{D}$ come $z \mapsto \frac{Az + B}{\bar{B}z + \bar{A}}$ con $|A|^2 - |B|^2 = 1$, e moltiplicare matrici.

::: algorithm alg:qiso-octagon (Accoppiamenti dei lati e orbita)
1. in ingresso il genere $g$ e una lunghezza di parola $n$
2. poni $\cosh r = \cot \frac{\pi}{4g}$. Per ogni $k$ sia $t_k$ la rotazione di $\pi - \frac{2\pi j(k)}{4g}$, poi il trasporto di $2r$ lungo l'asse reale, poi la rotazione di $\frac{2\pi k}{4g}$
3. parti dall'elenco con l'identità
4. $n$ volte: moltiplica ogni nuovo elemento dell'elenco per ogni $t_k$ a destra, e aggiungi i prodotti che mandano $0$ in un nuovo punto
5. restituisci l'elenco con le lunghezze di parola
:::

Il passo 4 confronta i punti entro una piccola tolleranza. I numeri di elementi di lunghezza $0, 1, 2, 3, 4$ sono $1, 8, 56, 392, 2736$.

::: algorithm alg:qiso-constants (Il miglior fattore per un dato errore)
1. in ingresso un numero finito di coppie $(a, b)$ di distanze, $a = d(x, x')$ e $b = d(f(x), f(x'))$, e un numero $C \geq 0$
2. poni $L = 1$
3. per ogni coppia con $a > 0$ sostituisci $L$ con il massimo tra $L$, $\frac{b - C}{a}$ e $\frac{a}{b + C}$; se $b + C = 0$ per una coppia così, nessun $L$ funziona: restituisci $\infty$
4. restituisci $L$
:::

Per le lunghezze da $1$ a $4$ le distanze $d(0, \gamma 0)$ sono comprese tra $3.0571$ e $12.2286$. La disuguaglianza $d(0, \gamma 0) \leq 2r|\gamma|$ è un'uguaglianza per alcuni elementi di ogni lunghezza. L'@exr:qiso-orbit-constants calcola le costanti migliori.

::: check chk:qiso-surface
1. Poni $\gamma = \frac{\pi}{2}$ nell'@eq:qiso-cosine. Confronta $c$ con $a + b$ per $a = b$ grandi.
2. Per $g = 3$, in che ordine attraversiamo i lati intorno a un vertice?
3. Perché il lato del $4g$-gono regolare con angoli $\frac{\pi}{2g}$ è uguale al doppio del suo raggio inscritto per ogni $g$?
:::
