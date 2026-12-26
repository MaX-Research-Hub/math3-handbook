---
title: "Collegamento: la separazione nell'ottimizzazione"
source: content/N7-functional-analysis/04-hahn-banach/08-hahn-optimization.md
source_hash: "dedda4b2"
translator: agent
reviewed_by: ""
---

Il volume C4 *Ottimizzazione* dimostra i teoremi di separazione in $\mathbb{R}^n$ e costruisce su di essi la dualità dei programmi convessi. Questa sezione confronta le sue dimostrazioni con quelle di questo capitolo e mostra che cosa cambia in dimensione infinita. I capitoli successivi non ne dipendono.

## Separazione in $\mathbb{R}^n$ e negli spazi normati {#sec:hahn-link-c4 link=C4}

C4, Capitolo 1, separa un punto $y$ da un insieme chiuso e convesso non vuoto $C$ in $\mathbb{R}^n$ con il punto più vicino $x = P_C(y)$ (@thm:cvxs-separation). La normale dell'[[separating-hyperplane|iperpiano separante]] è $y - x$. È il @cor:hahn-closed-convex in $\mathbb{R}^n$, e l'@alg:hahn-separate usa la stessa idea. In uno spazio di Hilbert il punto più vicino del Capitolo 2 dà la stessa dimostrazione. In uno spazio normato generale il punto più vicino può non esserci, come mostra l'@ex:bsp-no-nearest in $c_0$, e il funzionale di Minkowski ne prende il posto.

C4 separa anche due insiemi convessi non vuoti e disgiunti in $\mathbb{R}^n$, non strettamente, senza chiedere che siano aperti o chiusi (@prop:cvxs-disjoint-separation). In dimensione infinita questo non vale. Il sottospazio denso $c_{00}$ di $\ell^2$ e un punto fuori dal sottospazio sono disgiunti e convessi, ma nessun iperpiano chiuso li separa (@ex:hahn-dense-subspace). In $\mathbb{R}^n$ un insieme convesso non vuoto ha punti interni rispetto al suo inviluppo affine, e C4 li usa. In dimensione infinita serve un punto interno all'insieme stesso, come nel @thm:hahn-separation-open.

Il teorema dell'[[supporting-hyperplane|iperpiano di supporto]] di C4 (@thm:cvxs-supporting) ha la stessa forma in uno spazio normato, per un insieme convesso $C$ con un punto interno. Se $x_0$ è un punto di bordo di $C$, applica il @thm:hahn-separation-open all'interno di $C$ e all'insieme $\{ x_0 \}$. L'interno di un insieme convesso è convesso, e l'iperpiano chiuso $f = f(x_0)$ supporta $C$ in $x_0$. I funzionali normanti del @thm:hahn-norming sono gli iperpiani di supporto di una palla.

C4 dimostra il lemma di Farkas (@thm:cvxs-farkas) separando $b$ dal cono $\{ A x : x \ge 0 \}$. Questo cono è chiuso (@prop:cvxs-cone-closed), e la dimostrazione ne dipende. Così il lemma di Farkas è il @cor:hahn-closed-convex, applicato al cono convesso chiuso $\{ A x : x \ge 0 \}$ in $\mathbb{R}^m$ e al punto $b$. In dimensione infinita l'immagine di un cono chiuso tramite un operatore limitato può non essere chiusa, e il lemma può non valere. Su $\ell^2$, sia $T x = (x_k/k)_k$ e $b = (1/k)_k$. L'equazione $T x = b$ con $x \ge 0$ richiede $x = \mathbf{1}$, che non sta in $\ell^2$. L'altro sistema chiede $y$ con $T^* y = (y_k/k)_k \ge 0$ e $\langle b, y \rangle < 0$. Ma $T^* y \ge 0$ impone $y \ge 0$, e allora $\langle b, y \rangle = \sum_k y_k/k \ge 0$. Quindi nessuno dei due sistemi ha soluzione.

Il teorema di dualità della programmazione lineare (@thm:lpsx-duality) si fonda sul lemma di Farkas. Il teorema di dualità forte per i programmi convessi (@thm:ldual-strong-duality) suppone la [[slater-condition|condizione di Slater]]: esiste un punto ammissibile tale che $g_i < 0$ per ogni $i$. Nella dimostrazione, questo punto dà a uno dei due insiemi convessi un punto interno, e così la separazione non è banale. I programmi in dimensione infinita, come i problemi di controllo ottimo in $L^2$, usano lo stesso ragionamento con il @thm:hahn-separation-open al posto della separazione di C4. La [[fenchel-duality|dualità di Fenchel]] (@thm:ldual-fenchel) si estende nello stesso modo, quando una delle due funzioni è continua in un punto dove l'altra è finita. C17, *Analisi convessa*, si basa su questo capitolo: parte dalla separazione in dimensione infinita e sviluppa i coniugati convessi, i subdifferenziali e la dualità di Fenchel.

::: check chk:hahn-link-c4
1. Sia $A$ una matrice $m \times n$ e $b \notin \{ A x : x \ge 0 \}$. Usa il @cor:hahn-closed-convex per trovare un $y \in \mathbb{R}^m$ con $A^T y \ge 0$ e $\langle b, y \rangle < 0$.
2. Per l'operatore $T x = (x_k/k)_k$ su $\ell^2$, dimostra che l'immagine di $T$ è densa in $\ell^2$ ma non chiusa.
3. La separazione di due insiemi convessi disgiunti in $\mathbb{R}^n$ richiede che uno dei due abbia un punto interno?
:::
