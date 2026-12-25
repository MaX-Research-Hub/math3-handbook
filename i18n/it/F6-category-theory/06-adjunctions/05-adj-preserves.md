---
title: Unicità, composizione e limiti
source: content/F6-category-theory/06-adjunctions/05-adj-preserves.md
source_hash: "a4352ddb"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra tre fatti generali. Un funtore ha al massimo un aggiunto sinistro a meno di isomorfismo. Le aggiunzioni si compongono. Un aggiunto destro conserva i limiti e un aggiunto sinistro conserva i colimiti. Il terzo fatto è il criterio principale per l'esistenza di un aggiunto.

## Gli aggiunti sono unici

::: theorem thm:adj-unique (Gli aggiunti sono unici)
Sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore con due aggiunti sinistri $F$ e $F'$, con unità $\eta$ ed $\eta'$. Allora esiste esattamente un isomorfismo naturale $\theta \colon F \Rightarrow F'$ tale che $G(\theta_X) \circ \eta_X = \eta'_X$ per ogni oggetto $X$. Allo stesso modo, due aggiunti destri di un funtore sono naturalmente isomorfi.
:::

::: proof
Per il @thm:adj-universal-arrows, $(F(X), \eta_X)$ e $(F'(X), \eta'_X)$ sono entrambe frecce universali da $X$ a $G$. Quindi esiste esattamente un $\theta_X \colon F(X) \to F'(X)$ tale che $G(\theta_X) \circ \eta_X = \eta'_X$, ed esattamente un $\theta'_X \colon F'(X) \to F(X)$ tale che $G(\theta'_X) \circ \eta'_X = \eta_X$. Allora $G(\theta'_X \circ \theta_X) \circ \eta_X = \eta_X$, e $1_{F(X)}$ ha la stessa proprietà, quindi per l'unicità $\theta'_X \circ \theta_X = 1_{F(X)}$. Allo stesso modo $\theta_X \circ \theta'_X = 1_{F'(X)}$, e $\theta_X$ è un isomorfismo.

Per la naturalità, sia $u \colon X \to X'$. Per la naturalità di $\eta$ ed $\eta'$,
$$ G(F'(u) \circ \theta_X) \circ \eta_X = G(F'(u)) \circ \eta'_X = \eta'_{X'} \circ u , $$
$$ G(\theta_{X'} \circ F(u)) \circ \eta_X = G(\theta_{X'}) \circ \eta_{X'} \circ u = \eta'_{X'} \circ u . $$
Sia $F'(u) \circ \theta_X$ sia $\theta_{X'} \circ F(u)$ sono morfismi $h \colon F(X) \to F'(X')$ tali che $G(h) \circ \eta_X = \eta'_{X'} \circ u$, quindi sono uguali. L'enunciato per gli aggiunti destri è quello duale, con frecce universali da $F$ agli oggetti $Y$.
:::

::: lean thm:adj-unique
:::

Quindi possiamo parlare dell'aggiunto sinistro di un funtore. Ogni descrizione di un aggiunto sinistro dà lo stesso oggetto, a meno di un unico isomorfismo che rispetta le unità. Per esempio, un gruppo abeliano libero su $S$ si può costruire come $\mathbb{Z}^{(S)}$, come gruppo libero modulo il suo sottogruppo dei commutatori, oppure come $\mathbb{Z}$-modulo libero su $S$. Il @thm:adj-unique dice che queste tre costruzioni coincidono, senza alcun calcolo, una volta che si sa che ciascuna è un aggiunto sinistro dello stesso funtore dimenticante.

## Le aggiunzioni si compongono

::: proposition prop:adj-compose (Composizione di aggiunzioni)
Siano $F \colon \mathcal{C} \to \mathcal{D}$ e $F' \colon \mathcal{D} \to \mathcal{E}$ funtori con le aggiunzioni $F \dashv G$ e $F' \dashv G'$. Allora $F' \circ F \dashv G \circ G'$, mediante la biiezione
$$ \mathcal{E}(F'(F(X)), Z) \xrightarrow{\ \varphi'\ } \mathcal{D}(F(X), G'(Z)) \xrightarrow{\ \varphi\ } \mathcal{C}(X, G(G'(Z))) . $$
:::

::: proof
Il composto di due biiezioni è una biiezione. Per $u \colon X_1 \to X$, $h \colon F'(F(X)) \to Z$ e $k \colon Z \to Z_1$, l'@eq:adj-natural per $\varphi'$, con $F(u)$ al posto di $u$, dà $\varphi'(k \circ h \circ F'(F(u))) = G'(k) \circ \varphi'(h) \circ F(u)$. Quindi l'@eq:adj-natural per $\varphi$, con $G'(k)$ al posto di $k$, dà
$$ \varphi(\varphi'(k \circ h \circ F'(F(u)))) = G(G'(k)) \circ \varphi(\varphi'(h)) \circ u , $$
che è l'@eq:adj-natural per il composto.
:::

::: lean prop:adj-compose
:::

Tre esempi mostrano come la @prop:adj-compose e il @thm:adj-unique lavorino insieme.

1. Il funtore gruppo libero $F \colon \mathsf{Set} \to \mathsf{Grp}$ è aggiunto sinistro del funtore dimenticante $U$, e l'abelianizzazione è aggiunto sinistro dell'inclusione $I \colon \mathsf{Ab} \to \mathsf{Grp}$ (@prop:adj-abelianization). Quindi $S \mapsto F(S)^{\mathrm{ab}}$ è aggiunto sinistro di $U \circ I$, il funtore dimenticante dei gruppi abeliani. Il gruppo abeliano libero $\mathbb{Z}^{(S)}$ è aggiunto sinistro dello stesso funtore (@ex:adj-free-three). Per il @thm:adj-unique, $F(S)^{\mathrm{ab}} \cong \mathbb{Z}^{(S)}$, mediante l'isomorfismo che manda la classe di ogni lettera $s$ in $e_s$.
2. L'anello di gruppo è aggiunto sinistro delle unità (@sec:adj-gallery), quindi $S \mapsto \mathbb{Z}[F(S)]$ è aggiunto sinistro di $R \mapsto R^{\times}$, a valori negli insiemi. Un omomorfismo di anelli $\mathbb{Z}[F(S)] \to R$ è un'applicazione da $S$ alle unità di $R$. Per $S = \{x\}$, $F(S) \cong \mathbb{Z}$, e l'anello $\mathbb{Z}[\mathbb{Z}]$ è l'anello dei polinomi di Laurent $\mathbb{Z}[x, x^{-1}]$, i cui omomorfismi in un anello commutativo $R$ sono le unità di $R$.
3. Per insiemi $Y$ e $Y'$, il funtore $(- \times Y) \times Y'$ è aggiunto sinistro di $((-)^{Y'})^Y$, per la @prop:adj-exponential usato due volte. È isomorfo a $- \times (Y \times Y')$, che è aggiunto sinistro di $(-)^{Y \times Y'}$. Per il @thm:adj-unique per gli aggiunti destri, $(Z^{Y'})^Y \cong Z^{Y \times Y'}$, naturalmente in $Z$.

## Gli aggiunti destri conservano i limiti

::: theorem thm:adj-preserves-limits (Gli aggiunti destri conservano i limiti)
Sia $F \dashv G$ un'aggiunzione, con $G \colon \mathcal{D} \to \mathcal{C}$. Allora $G$ conserva ogni limite che esiste in $\mathcal{D}$, e $F$ conserva ogni colimite che esiste in $\mathcal{C}$.
:::

::: proof
Sia $D \colon J \to \mathcal{D}$ un diagramma con un limite $(L, p)$. Allora $(G(L), G p)$ è un cono sopra $G \circ D$, poiché $G$ è un funtore. Sia $(T, t)$ un cono sopra $G \circ D$, con $t_i \colon T \to G(D(i))$. Per $u \colon i \to j$ in $J$, l'@eq:adj-natural-inverse dà
$$ D(u) \circ \varphi^{-1}(t_i) = \varphi^{-1}(G(D(u)) \circ t_i) = \varphi^{-1}(t_j) , $$
quindi le trasposte $\varphi^{-1}(t_i) \colon F(T) \to D(i)$ formano un cono sopra $D$. Per $v \colon T \to G(L)$, l'@eq:adj-natural-inverse dà $\varphi^{-1}(G(p_i) \circ v) = p_i \circ \varphi^{-1}(v)$. Poiché $\varphi^{-1}$ è iniettiva, $G(p_i) \circ v = t_i$ vale esattamente quando $p_i \circ \varphi^{-1}(v) = \varphi^{-1}(t_i)$. Per la @def:lim-limit esiste un unico $m \colon F(T) \to L$ tale che $p_i \circ m = \varphi^{-1}(t_i)$ per ogni $i$. Quindi $v = \varphi(m)$ è l'unico morfismo con $G(p_i) \circ v = t_i$ per ogni $i$, e $(G(L), G p)$ è un limite di $G \circ D$. L'enunciato per $F$ è quello duale.
:::

::: lean thm:adj-preserves-limits
:::

La @fig:adj-preserves scrive la dimostrazione come una catena di biiezioni, naturale in $X$. La prima e la terza vengono dall'aggiunzione, e la seconda dal limite, come nella @prop:lim-representation.

::: figure fig:adj-preserves {fig=f6-adj-preserves width=0.9}
La dimostrazione che un aggiunto destro conserva i limiti, come catena di biiezioni. Sia $F \dashv G$, e sia $D$ un diagramma nella destinazione di $F$ con un limite. I morfismi $X \to G(\lim D)$ corrispondono ai morfismi $F(X) \to \lim D$ per l'aggiunzione, e questi corrispondono ai coni da $F(X)$ sopra $D$ per il limite. Per l'aggiunzione in ogni gamba, questi corrispondono ai coni da $X$ sopra $G \circ D$. Quindi $G(\lim D)$, con le gambe $G(p_i)$, è un limite di $G \circ D$. Il programma prende l'aggiunzione $- \times Y \dashv (-)^Y$ sugli insiemi finiti con $Y = \{0, 1\}$, e la coppia parallela $f(b) = b \bmod 3$ e $g(b) = 2b \bmod 3$ da $B = \{0, \dots, 5\}$ a $C = \{0, 1, 2\}$. Per ogni insieme $X$ con al massimo $2$ elementi costruisce i quattro insiemi della catena e verifica che hanno la stessa grandezza. Per ogni $h \colon X \to E^Y$, con $E$ l'equalizzatore, verifica anche che la gamba $x \mapsto (y \mapsto h(x)(y))$ in $B^Y$ sia un cono da $X$ sopra $G \circ D$.
:::

Questo spiega uno schema del Capitolo 5. Il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ ha un aggiunto sinistro, quindi conserva i limiti, come la @prop:lim-grp-creates ha mostrato a mano. Lo stesso vale per i funtori dimenticanti di anelli, moduli e gruppi abeliani. Il funtore $(-)^Y$ della @fig:adj-preserves conserva l'equalizzatore $E = \{0, 3\}$ di $f$ e $g$: un'applicazione $Y \to B$ ha entrambi i composti uguali esattamente quando i suoi valori appartengono a $E$. Nella direzione opposta, l'abelianizzazione è un aggiunto sinistro, quindi l'abelianizzazione di un prodotto libero $G \ast H$ è il coprodotto $G^{\mathrm{ab}} \oplus H^{\mathrm{ab}}$ dei gruppi abeliani.

Il limite stesso è un aggiunto. Sia $\Delta \colon \mathcal{C} \to \mathcal{C}^J$ che manda un oggetto nel diagramma costante. Un cono con vertice $T$ sopra $D$ è una trasformazione naturale $\Delta(T) \Rightarrow D$, quindi la definizione di limite dice che $\mathcal{C}^J(\Delta(T), D) \cong \mathcal{C}(T, \lim D)$. Quando ogni diagramma di forma $J$ ha un limite, $\Delta \dashv \lim$, e allo stesso modo $\operatorname{colim} \dashv \Delta$. Per un $J$ discreto con due oggetti questa è l'aggiunzione $\Delta \dashv \times$ della @sec:adj-gallery.

## Funtori senza aggiunti

Il diagramma vuoto ha come limite l'oggetto terminale e come colimite l'oggetto iniziale. Quindi un aggiunto destro manda un oggetto terminale in un oggetto terminale, e un aggiunto sinistro manda un oggetto iniziale in un oggetto iniziale. Questo dà dimostrazioni rapide del fatto che alcuni funtori non hanno un aggiunto.

1. Il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ non ha un aggiunto destro. Il gruppo banale è iniziale in $\mathsf{Grp}$, ma $U$ lo manda in un insieme con un punto, che non è iniziale in $\mathsf{Set}$.
2. Il funtore gruppo libero $F \colon \mathsf{Set} \to \mathsf{Grp}$ non ha un aggiunto sinistro. L'insieme con un punto è terminale in $\mathsf{Set}$, ma $F$ lo manda in $\mathbb{Z}$, che non è terminale in $\mathsf{Grp}$.
3. Il funtore dimenticante dai campi agli insiemi non ha un aggiunto sinistro. Un aggiunto sinistro manderebbe l'insieme vuoto in un campo iniziale, e per la @prop:lim-fields non esiste un campo iniziale. Questo è il ragionamento della @sec:adj-free nel nuovo linguaggio.

I prodotti danno un criterio più fine. D'ora in poi, $D \colon \mathsf{Set} \to \mathsf{Top}$ è il funtore discreto della @prop:adj-discrete-indiscrete, non un diagramma. È un aggiunto sinistro, quindi conserva i colimiti. Conserva l'oggetto terminale e i prodotti finiti, poiché un prodotto finito di spazi discreti è discreto. Ma non conserva i prodotti infiniti. Il prodotto $\{0, 1\}^{\mathbb{N}}$ in $\mathsf{Top}$ degli spazi discreti $\{0, 1\}$ ha la topologia prodotto, in cui ogni insieme aperto base fissa solo un numero finito di coordinate, quindi nessun punto è aperto. Se $D$ conservasse questo prodotto, l'applicazione da $D(\{0, 1\}^{\mathbb{N}})$ a questo prodotto, che è l'identità sui punti, sarebbe un omeomorfismo. Quindi $D$ non è un aggiunto destro.

Il viceversa del @thm:adj-preserves-limits è quasi vero. Il teorema del funtore aggiunto di Freyd dice che un funtore da una categoria localmente piccola completa che conserva i limiti ha un aggiunto sinistro, se soddisfa una condizione di grandezza, la condizione dell'insieme delle soluzioni [@freyd1964]. Il Capitolo 7 lo dimostra.

::: check chk:adj-preserves
1. L'anello dei polinomi $\mathbb{Z}[S]$ è aggiunto sinistro del funtore dimenticante $\mathsf{CRing} \to \mathsf{Set}$, e $\mathbb{Z}[S] \otimes \mathbb{Z}[T]$ è un coprodotto in $\mathsf{CRing}$. Usa il @thm:adj-preserves-limits per dimostrare che $\mathbb{Z}[S] \otimes \mathbb{Z}[T] \cong \mathbb{Z}[S \sqcup T]$.
2. L'inclusione $I \colon \mathsf{Ab} \to \mathsf{Grp}$ ha un aggiunto destro? Verificalo sul coprodotto $\mathbb{Z} \oplus \mathbb{Z}$.
3. Il funtore dimenticante $U \colon \mathsf{Top} \to \mathsf{Set}$ ha entrambi gli aggiunti. Quali limiti e colimiti conserva?
:::
