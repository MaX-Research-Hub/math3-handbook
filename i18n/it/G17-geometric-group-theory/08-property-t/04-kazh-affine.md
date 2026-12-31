---
title: Azioni su spazi di Hilbert
source: content/G17-geometric-group-theory/08-property-t/04-kazh-affine.md
source_hash: "c0c6d8f7"
translator: agent
reviewed_by: ""
---

Una rappresentazione unitaria fissa sempre il vettore $0$. Un'azione con isometrie non lineari può non fissare nessun punto: $\mathbb{Z}$ agisce su $\mathbb{R}$ con $x \mapsto x + k$. In questa sezione dimostriamo che la proprietà (T) è un enunciato sui punti fissi.

## Azioni affini

In questa sezione $\mathcal{H}$ è uno spazio di Hilbert *reale*. Anche uno spazio complesso è reale, con il prodotto scalare $\operatorname{Re}\langle x, y \rangle$ e la stessa norma, e i suoi operatori unitari sono allora ortogonali. Le applicazioni $x \mapsto Ux + b$ con un operatore ortogonale $U$ e un vettore $b$ formano un gruppo di isometrie di $\mathcal{H}$.

::: definition def:kazh-affine-action (Azione isometrica affine)
Un'**azione isometrica affine** di $G$ su $\mathcal{H}$ è un omomorfismo $\alpha$ da $G$ al gruppo delle applicazioni $x \mapsto Ux + b$. Scrivi
$$ \alpha(g)x = \pi(g)x + b(g) . $$
Allora $\pi$ è un omomorfismo negli operatori ortogonali, la *parte lineare* di $\alpha$. La funzione $b \colon G \to \mathcal{H}$ è il suo *cociclo*.
:::

Da $\alpha(gh)x = \alpha(g)\alpha(h)x$ si vede che le applicazioni $\alpha(g)$ formano un'azione esattamente quando $\pi$ è un omomorfismo e
$$ b(gh) = b(g) + \pi(g)b(h) \qquad \text{per ogni } g, h \in G . $$ {#eq:kazh-cocycle}
In particolare $b(1) = 0$. Poiché $\pi(g)$ conserva le lunghezze, $\|b(gh)\| \leq \|b(g)\| + \|b(h)\|$. Quindi se $b$ ha lunghezza al più $r$ su un insieme finito e simmetrico $S$ di generatori, allora
$$ \| b(g) \| \leq r\,|g|_S . $$ {#eq:kazh-cocycle-growth}
Il vettore $b(g)$ è $\alpha(g)0$, il punto in cui $g$ porta l'origine. Se $x$ è un punto fisso di $\alpha$, allora $b(g) = x - \pi(g)x$, quindi $\|b(g)\| \leq 2\|x\|$.

::: definition def:kazh-fh (Proprietà (FH))
Un gruppo $G$ ha la **proprietà (FH)** se ogni azione isometrica affine di $G$ su uno spazio di Hilbert reale ha un punto fisso.
:::

L'azione di $\mathbb{Z}$ su $\mathbb{R}$ mostra che $\mathbb{Z}$ non ha la proprietà (FH).

## Il centro di un insieme limitato

::: lemma lem:kazh-centre (Centro di un insieme limitato)
Sia $A \neq \emptyset$ un sottoinsieme limitato di $\mathcal{H}$ e sia $r(z) = \sup_{x \in A} \|x - z\|$. Esiste esattamente un punto $z$ in cui $r$ raggiunge il suo valore minimo. Ogni isometria $\varphi$ di $\mathcal{H}$ su se stesso con $\varphi(A) = A$ fissa $z$.
:::

::: proof
Sia $\varrho$ l'estremo inferiore di $r$. Per $y, z \in \mathcal{H}$ con punto medio $m = \frac12(y + z)$ e per $x \in A$, la legge del parallelogramma (@def:hilb-parallelogram-law) per $x - y$ e $x - z$ dà
$$ \|x - m\|^2 = \tfrac12\|x - y\|^2 + \tfrac12\|x - z\|^2 - \tfrac14\|y - z\|^2 . $$
Prendi l'estremo superiore rispetto a $x$ e usa $\varrho \leq r(m)$. Questo dà
$$ \|y - z\|^2 \leq 2r(y)^2 + 2r(z)^2 - 4\varrho^2 . $$ {#eq:kazh-two-centres}
Se $r(y) = r(z) = \varrho$, allora $y = z$. Quindi esiste al più un punto così. Ora sia $r(z_n) \to \varrho$. Per l'@eq:kazh-two-centres i $z_n$ formano una successione di Cauchy. Sia $z$ il suo limite. Allora $r(z) \leq r(z_n) + \|z_n - z\|$ per ogni $n$, quindi $r(z) = \varrho$. Infine $r(\varphi(z)) = r(z)$ se $\varphi(A) = A$, e quindi $\varphi(z) = z$.
:::

Il Capitolo 9 dimostra questo per tutti gli spazi completi di curvatura al più $0$ (@prop:catz-centre). La @fig:kazh-centre mostra il punto $z$ per un'orbita nel piano.

::: figure fig:kazh-centre {fig=g17-kazh-centre width=0.95}
A sinistra: un'orbita di sei punti di un gruppo di isometrie del piano, e il suo centro, che il gruppo fissa. A destra: se due dischi dello stesso raggio con centri $y$ e $z$ contengono un insieme, allora lo contiene anche un disco più piccolo attorno al punto medio $m$.
:::

::: corollary cor:kazh-bounded (Orbite limitate)
Sia $G$ un gruppo.

1. Un'azione isometrica affine di $G$ ha un punto fisso esattamente quando il suo cociclo $b$ è limitato.
2. Sia $\pi$ una rappresentazione unitaria di $G$, sia $v \neq 0$ e $c < 1$. Se $\|\pi(g)v - v\| \leq c\|v\|$ per ogni $g \in G$, allora $\pi$ ha un vettore fisso $\neq 0$.
:::

::: proof
1. Un punto fisso rende $b$ limitato. Se $b$ è limitato, allora l'orbita $\{ b(g) : g \in G \}$ di $0$ è un insieme limitato che $G$ conserva. Quindi $G$ fissa il suo centro.

2. L'orbita $A = \{ \pi(g)v \}$ è limitata, e $G$ fissa il suo centro $z$. Tutti i punti di $A$ hanno lunghezza $\|v\|$, quindi $r(0) = \|v\|$. Ma $r(v) \leq c\|v\| < \|v\|$. Quindi $0$ non è il centro, e $z \neq 0$.
:::

## L'esponenziale di uno spazio di Hilbert

Per usare la proprietà (T) con un'azione affine abbiamo bisogno di una rappresentazione unitaria. La otteniamo da un'applicazione di $\mathcal{H}$ in uno spazio molto più grande sul quale queste isometrie diventano lineari.

::: lemma lem:kazh-exponential (Esponenziale di uno spazio di Hilbert)
Sia $\mathcal{H}$ uno spazio di Hilbert reale. Esistono uno spazio di Hilbert complesso $\mathcal{E}$ e un'applicazione $u \colon \mathcal{H} \to \mathcal{E}$ tali che le combinazioni lineari finite dei vettori $u(x)$ sono dense in $\mathcal{E}$ e
$$ \langle u(x), u(y) \rangle = e^{-\|x - y\|^2/2} \qquad \text{per ogni } x, y \in \mathcal{H} . $$ {#eq:kazh-gauss}
Per ogni applicazione $\varphi(x) = Ux + b$ con $U$ ortogonale esiste esattamente un operatore unitario $U_\varphi$ di $\mathcal{E}$ tale che $U_\varphi u(x) = u(\varphi(x))$ per ogni $x$. Per due applicazioni di questo tipo $U_{\varphi\psi} = U_\varphi U_\psi$.
:::

::: proof
*L'applicazione $u$.* Per la @prop:hilb-zorn e il @thm:hilb-parseval possiamo prendere $\mathcal{H} = \ell^2(I)$, lo spazio delle famiglie reali $x = (x_i)_{i \in I}$ con $\sum x_i^2 < \infty$. Per $k \geq 0$ sia $x^{\otimes k} \in \ell^2(I^k)$ la famiglia con l'elemento $x_{i_1}x_{i_2} \cdots x_{i_k}$ nella posizione $(i_1, \dots, i_k)$. Per $k = 0$ è il numero $1$. Moltiplica la $k$-esima potenza della somma assolutamente convergente $\langle x, y \rangle = \sum_i x_iy_i$ e otteniamo
$$ \langle x^{\otimes k}, y^{\otimes k} \rangle = \langle x, y \rangle^k . $$
Quindi $\operatorname{EXP}(x) = \big( x^{\otimes k}/\sqrt{k!} \big)_{k \geq 0}$ è un vettore dello spazio di Hilbert complesso $\bigoplus_{k \geq 0} \ell^2(I^k)$, e $\langle \operatorname{EXP}(x), \operatorname{EXP}(y) \rangle = \sum_k \langle x, y \rangle^k/k! = e^{\langle x, y \rangle}$. Sia $u(x) = e^{-\|x\|^2/2}\operatorname{EXP}(x)$. Allora $\langle u(x), u(y) \rangle$ è $e$ elevato a $\langle x, y \rangle - \frac12\|x\|^2 - \frac12\|y\|^2 = -\frac12\|x - y\|^2$. Sia $\mathcal{E}$ la chiusura dello spazio generato da tutti i $u(x)$.

*Gli operatori.* Siano $c_1, \dots, c_n$ numeri complessi e $x_1, \dots, x_n \in \mathcal{H}$. Poiché $\varphi$ conserva le distanze,
$$ \Big\| \sum_j c_j\,u(\varphi(x_j)) \Big\|^2 = \sum_{j,k} c_j\bar c_k\,e^{-\|x_j - x_k\|^2/2} = \Big\| \sum_j c_j\,u(x_j) \Big\|^2 . $$
Quindi una combinazione lineare uguale a $0$ va in $0$, e l'applicazione $\sum c_ju(x_j) \mapsto \sum c_ju(\varphi(x_j))$ è un'isometria lineare ben definita su un sottospazio denso di $\mathcal{E}$. L'applicazione che viene da $\varphi^{-1}$ è la sua inversa, quindi si estende a un operatore unitario $U_\varphi$. I valori sui vettori $u(x)$ determinano un operatore limitato. Esiste quindi un solo $U_\varphi$, e vale $U_\varphi U_\psi = U_{\varphi\psi}$.
:::

## Il teorema di Delorme e Guichardet

::: theorem thm:kazh-delorme-guichardet (Delorme, Guichardet)
Un gruppo finitamente generato ha la proprietà (T) esattamente quando ha la proprietà (FH).
:::

::: proof
*La proprietà (T) dà un punto fisso.* Sia $(S, \varepsilon)$ una coppia di Kazhdan e sia $\alpha(g)x = \pi(g)x + b(g)$ un'azione isometrica affine. Per ogni $t > 0$ le applicazioni $\alpha_t(g)x = \pi(g)x + t\,b(g)$ formano ancora un'azione, poiché $tb$ soddisfa l'@eq:kazh-cocycle. Per il @lem:kazh-exponential gli operatori $\pi_t(g) = U_{\alpha_t(g)}$ formano una rappresentazione unitaria di $G$ su $\mathcal{E}$. La rappresentazione porta il vettore unitario $u(0)$ in $u(tb(g))$, quindi
$$ \| \pi_t(g)u(0) - u(0) \|^2 = 2 - 2e^{-t^2\|b(g)\|^2/2} . $$
Per $t \to 0$ questa quantità tende a $0$ per ogni $g \in S$, e gli elementi di $S$ sono in numero finito. Fissa un $t > 0$ tale che ogni $s \in S$ sposti $u(0)$ di al più $\frac12\varepsilon$. Per il @lem:kazh-near con $\delta = \frac12$ ogni $g \in G$ sposta $u(0)$ di al più $1$. Questo significa che $e^{-t^2\|b(g)\|^2/2} \geq \frac12$, quindi
$$ \| b(g) \|^2 \leq \frac{2 \ln 2}{t^2} \qquad \text{per ogni } g \in G . $$
Quindi $b$ è limitato, e $\alpha$ ha un punto fisso per il @cor:kazh-bounded.

*Un gruppo senza la proprietà (T).* Sia $S$ un insieme finito simmetrico che genera $G$ e supponi che $G$ non abbia una coppia di Kazhdan. Sia $n \geq 1$. Poiché $(S, \frac{1}{n2^n})$ non è una coppia di Kazhdan, esistono una rappresentazione $\pi_n$ su uno spazio $\mathcal{H}_n$ senza vettore fisso $\neq 0$ e un vettore unitario $v_n$ che ogni $s \in S$ sposta di meno di $\frac{1}{n2^n}$. Sia
$$ b_n(g) = n\,(\pi_n(g)v_n - v_n) . $$
Allora $b_n(gh) = n(\pi_n(g)\pi_n(h)v_n - \pi_n(g)v_n) + n(\pi_n(g)v_n - v_n) = \pi_n(g)b_n(h) + b_n(g)$, quindi $b_n$ soddisfa l'@eq:kazh-cocycle. Su $S$ la sua norma è minore di $2^{-n}$, e per l'@eq:kazh-cocycle-growth $\|b_n(g)\| \leq 2^{-n}|g|_S$ per ogni $g$. Quindi $\sum_n \|b_n(g)\|^2 < \infty$, e $b(g) = (b_n(g))_n$ è un vettore della somma ortogonale $\mathcal{H}$ degli spazi $\mathcal{H}_n$. Con la somma $\pi$ delle $\pi_n$ otteniamo un'azione isometrica affine di $G$ su $\mathcal{H}$, come spazio reale.

Supponi che abbia un punto fisso $x = (x_n)_n$. Allora $b_n(g) = x_n - \pi_n(g)x_n$ e $\| \pi_n(g)v_n - v_n \| = \frac1n\|b_n(g)\| \leq \frac{2\|x\|}{n}$ per ogni $n$ e $g$. Quindi per $n > 2\|x\|$ ogni $g \in G$ sposta il vettore unitario $v_n$ di al più un numero $c < 1$. Per il @cor:kazh-bounded la rappresentazione $\pi_n$ ha un vettore fisso $\neq 0$, una contraddizione. Quindi $G$ non ha la proprietà (FH).
:::

La prima metà della dimostrazione usa solo una coppia di Kazhdan. La seconda metà richiede un insieme finito di generatori: esistono gruppi non numerabili con la proprietà (FH), e per il @thm:kazh-generated questi non hanno la proprietà (T) [@bekka2008, Sezione 2.12].

## Alberi

Un gruppo ha la proprietà FA se ogni sua azione senza inversioni su un albero fissa un vertice (@def:bsth-fa). Il risultato seguente è di Watatani [@bekka2008, Sezione 2.3].

::: corollary cor:kazh-fa (La proprietà (T) implica la proprietà FA)
Un gruppo con la proprietà (FH) ha la proprietà FA. In particolare, un gruppo con la proprietà (T) ha la proprietà FA.
:::

::: proof
Sia $G$ un gruppo che agisce senza inversioni su un albero e sia $E$ l'insieme dei lati orientati dell'albero. Scrivi $\bar e$ per il lato $e$ nell'altra direzione. Sia $\mathcal{H}$ lo spazio di Hilbert reale delle funzioni $f \colon E \to \mathbb{R}$ con $f(\bar e) = -f(e)$ e $\|f\|^2 = \frac12\sum_e f(e)^2 < \infty$. Il gruppo agisce su $\mathcal{H}$ con $(\pi(g)f)(e) = f(g^{-1}e)$.

Per due vertici $x$ e $y$ sia $c(x, y) \in \mathcal{H}$ la funzione che vale $1$ sui lati orientati del cammino da $x$ a $y$, vale $-1$ sui loro opposti e vale $0$ altrove. Allora
$$ \| c(x, y) \|^2 = d(x, y) , \qquad \pi(g)c(x, y) = c(gx, gy) , \qquad c(x, y) + c(y, z) = c(x, z) . $$
Per l'ultima equazione seguiamo i cammini da $x$ a $y$ e da $y$ a $z$. I lati che usiamo due volte si cancellano, poiché li usiamo nelle due direzioni.

Fissa un vertice $x$ e sia $b(g) = c(x, gx)$. Allora $b(gh) = c(x, gx) + c(gx, ghx) = b(g) + \pi(g)b(h)$, quindi $b$ è un cociclo. Per la proprietà (FH) è limitato, quindi anche $d(x, gx) = \|b(g)\|^2$ è limitato. Quindi i cammini tra i punti dell'orbita di $x$ formano un sottoalbero $X$ di diametro finito che $G$ conserva.

Se il diametro di $X$ è almeno $2$, allora togliamo tutti i vertici di valenza $1$ con i loro lati. Il resto è un sottoalbero che $G$ conserva, e il suo diametro è diminuito di $2$. Dopo un numero finito di passi resta un vertice o un lato. Non ci sono inversioni, quindi $G$ fissa un vertice. L'ultima frase segue dal @thm:kazh-delorme-guichardet, poiché alla sua prima metà basta una coppia di Kazhdan.
:::

::: example ex:kazh-sl2 (Il gruppo SL(2, Z))
$SL(2, \mathbb{Z})$ è un prodotto amalgamato di $\mathbb{Z}/4$ e $\mathbb{Z}/6$ su $\mathbb{Z}/2$ (@thm:bsth-sl2). Per il @thm:bsth-fa non ha la proprietà FA, quindi non ha la proprietà (T). La sua abelianizzazione è finita, quindi il @cor:kazh-abelian non dimostra questo fatto.
:::

Il viceversa del corollario è falso. Per la Sezione 6.8 il gruppo infinito $\langle a, b \mid a^3, b^3, (ab)^3 \rangle$ ha la proprietà FA. Ma ha un sottogruppo $\mathbb{Z}^2$ di indice finito, quindi è amenabile (@cor:amen-solvable) e non ha la proprietà (T).

::: pitfall (Attenzione)
Un'orbita limitata garantisce un punto fisso in uno spazio di Hilbert o in un albero, ma non in ogni spazio metrico. Le rotazioni di una circonferenza per multipli di un angolo hanno orbite limitate e nessun punto fisso.
:::

::: check chk:kazh-affine
1. Sia $\alpha$ un'azione di $\mathbb{Z}$ su $\mathcal{H}$ con $b(1) = w$ e parte lineare $\pi = 1$. Trova $b(k)$. Quando esiste un punto fisso?
2. Siano $a, b \in \mathcal{H}$ con distanza $2$. Trova il centro dell'insieme $\{ a, b \}$ e il numero $r(a)$, e verifica l'@eq:kazh-two-centres per questi due punti.
3. Quale distanza hanno $u(x)$ e $u(y)$ per $\|x - y\|^2 = 2 \ln 2$? Che cosa succede a $\langle u(x), u(y) \rangle$ per $\|x - y\| \to \infty$?
:::
