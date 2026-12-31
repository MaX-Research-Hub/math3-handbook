---
title: Orbite e approssimazione con frazioni
source: content/G12-lie-groups/12-lattices/08-mahl-dani.md
source_hash: "08e965a4"
translator: agent
reviewed_by: ""
---

Con quanta precisione si può approssimare un numero reale $\alpha$ con frazioni $p/q$? Una buona misura è $q\,|q\alpha - p| = q^2\,|\alpha - p/q|$. Sia $\lVert x \rVert$ la distanza dal numero reale $x$ all'intero più vicino, e sia
$$ c(\alpha) = \inf_{q \ge 1} q\,\lVert q\alpha \rVert . $$ {#eq:mahl-bad}
Il numero $\alpha$ si dice *mal approssimabile* se $c(\alpha) > 0$. Un numero razionale ha $c(\alpha) = 0$, poiché $\lVert q\alpha \rVert = 0$ per il suo denominatore $q$. Questa sezione trasforma la domanda in una questione relativa a un'orbita in $X_2$. Sia
$$ \Lambda_\alpha = \begin{pmatrix} 1 & \alpha \\ 0 & 1 \end{pmatrix}\mathbb{Z}^2 = \{ (q\alpha - p, \, q) : p, q \in \mathbb{Z} \} , \qquad g_t = \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} . $$ {#eq:mahl-alpha-lattice}
Al crescere di $t$, la matrice $g_t$ rende più lunga la prima coordinata, cioè l'errore della frazione. Rende più corta la seconda coordinata, cioè il denominatore. Una buona frazione $p/q$ è un vettore che è corto in un certo istante.

::: proposition prop:mahl-dirichlet (Teorema di Dirichlet)
Per ogni numero irrazionale $\alpha$ esistono infiniti $q \ge 1$ tali che $q\,\lVert q\alpha \rVert \le 1/\sqrt3$.
:::

::: proof
Sia $t > 1$. Per il @cor:mahl-hermite, il reticolo $g_t\Lambda_\alpha$ ha un vettore non nullo $(e^tx, e^{-t}q)$ con $x = q\alpha - p$ e $e^{2t}x^2 + e^{-2t}q^2 \le 2/\sqrt3$. Se $q = 0$, allora $|x| \ge 1$, il che è falso perché $e^2 > 2/\sqrt3$. Quindi possiamo assumere $q \ge 1$. Per la disuguaglianza tra media aritmetica e media geometrica, $2q|x| \le 2/\sqrt3$. Inoltre, $0 < |x| < 2e^{-t}$. Se $t$ è grande, questo $|x|$ è minore dei finiti numeri $\lVert q'\alpha \rVert$ di qualsiasi insieme finito di $q'$. Così troviamo numeri $q$ nuovi ancora e ancora.
:::

::: lean prop:mahl-dirichlet
:::

::: theorem thm:mahl-dani (Orbite limitate) {lean="none: not in Mathlib"}
Sia $\alpha$ un numero reale.

1. $\inf_{t \ge 0} \ell(g_t\Lambda_\alpha) = \sqrt{2c(\alpha)}$.
2. L'orbita $\{ g_t\Lambda_\alpha : t \ge 0 \}$ ha chiusura compatta in $X_2$ se e solo se $\alpha$ è mal approssimabile.
3. Se $\alpha$ è razionale, allora $\ell(g_t\Lambda_\alpha) \to 0$ per $t \to \infty$. Se $\alpha$ è irrazionale, allora $\ell(g_t\Lambda_\alpha) \ge 1$ per infiniti valori di $t$ arbitrariamente grandi.
:::

::: proof
1\. Sia $v = (x, q) \in \Lambda_\alpha$ un vettore non nullo, con $q \ge 0$. Per $q = 0$ si ha $|g_tv| \ge e^t \ge 1$. Per $q \ge 1$ si ha $|x| \ge \lVert q\alpha \rVert$ e
$$ |g_tv|^2 = e^{2t}x^2 + e^{-2t}q^2 \ge 2q|x| \ge 2c(\alpha) . $$ {#eq:mahl-am-gm}
Inoltre $2c(\alpha) \le 2\lVert \alpha \rVert \le 1$. Quindi $\ell(g_t\Lambda_\alpha)^2 \ge 2c(\alpha)$ per $t \ge 0$.

Viceversa, sia $q \ge 1$ e scegli $p$ tale che $|x| = \lVert q\alpha \rVert$. Se $x = 0$, allora $|g_tv| = e^{-t}q \to 0$ e $c(\alpha) = 0$. Se $x \ne 0$, allora $|x| \le \frac12 < q$, quindi esiste $t > 0$ con $e^{2t} = q/|x|$. Per questo $t$, la prima disuguaglianza dell'@eq:mahl-am-gm è un'uguaglianza, e $|g_tv|^2 = 2q\,\lVert q\alpha \rVert$. L'estremo inferiore rispetto a $q$ dà la parte 1.

2\. Per il @thm:mahl-mahler, la chiusura è compatta se e solo se l'estremo inferiore nella parte 1 è positivo.

3\. La prima frase è il caso $x = 0$ della parte 1. Sia $\alpha$ irrazionale. Nessun vettore non nullo di $\Lambda_\alpha$ ha $x = 0$, quindi $|g_tv| \to \infty$ per ognuno di essi. Quindi il vettore più corto deve cambiare ancora e ancora. In un istante di cambiamento due vettori indipendenti $v, w$ sono tutti e due i più corti, quindi $\ell(g_t\Lambda_\alpha)^2 = |g_tv||g_tw| \ge |\det(v, w)| \ge 1$.
:::

La parte 2 è dovuta a Dani [@dani1985], che tratta matrici al posto del numero $\alpha$. A parole, l'approssimazione di $\alpha$ è un'escursione dell'orbita nella cuspide, e una frazione con $q\,\lVert q\alpha \rVert$ piccolo corrisponde a un'escursione.

::: example ex:mahl-golden (Il numero aureo)
Sia $\varphi = \frac{1 + \sqrt5}{2}$ e sia $p$ l'intero più vicino a $q\varphi$, con $x = q\varphi - p$. L'intero $p^2 - pq - q^2 = (p - q\varphi)(p + q/\varphi)$ non è $0$. Poiché $\varphi + 1/\varphi = \sqrt5$, il secondo fattore è $q\sqrt5 - x$. Quindi
$$ q|x| \ge \frac{q}{q\sqrt5 + |x|} \ge \frac{1}{\sqrt5 + 1/(2q)} . $$ {#eq:mahl-golden}
Per $q \ge 2$ questo è almeno $0.402$. Per $q = 1$ si ha $\lVert \varphi \rVert = 2 - \varphi = \varphi^{-2} \approx 0.382$, che è più piccolo. Quindi $c(\varphi) = \varphi^{-2}$ e il vettore più breve su tutta l'orbita ha lunghezza $\sqrt2/\varphi \approx 0.8740$. L'orbita lo contiene in $t = \log\varphi \approx 0.481$, con la frazione $2/1$.
:::

::: example ex:mahl-pi (Il numero $\pi$ e un numero razionale)
Per $\alpha = \pi$ la frazione $\frac{22}{7}$ dà $2 \cdot 7 \cdot |7\pi - 22| \approx 0.1239$, quindi l'orbita ha un vettore di lunghezza $0.3520$ al tempo $t = 3.34$. La frazione $\frac{355}{113}$ dà un vettore di lunghezza $0.0825$ al tempo $t = 7.57$. Queste sono due escursioni nella cuspide (@fig:mahl-dani). Per l'@eq:mahl-short un reticolo casuale ha un vettore così corto solo con probabilità $0.0065$.

Per $\alpha = \frac27$, il vettore con $q = 7$ e $x = 0$ ha lunghezza $7e^{-t}$. L'orbita entra nella cuspide e non torna più indietro.
:::

::: figure fig:mahl-dani {fig=g12-mahl-dani width=0.95}
(La lunghezza del vettore più breve di $g_t\Lambda_\alpha$ per tre numeri $\alpha$. Per il numero aureo resta sopra $0.874$ (tratteggiata). Per $\pi$ le frazioni $22/7$ e $355/113$ danno i due minimi bassi. Per $2/7$ la lunghezza tende a $0$.)
:::

La figura non permette di stabilire se $\pi$ sia mal approssimabile, perché mostra solo una parte finita dell'orbita. Un numero irrazionale quadratico come $\sqrt2$ è mal approssimabile, e la ragione è un'orbita compatta (@exr:mahl-quadratic).

::: check chk:mahl-dani
1. Calcola $\ell(\Lambda_{1/2})$ e trova il limite di $e^t\,\ell(g_t\Lambda_{1/2})$ per $t \to \infty$.
2. Dimostra che $\alpha$ è mal approssimabile se e solo se lo è $\alpha + 1$, e che in tal caso $c(\alpha + 1) = c(\alpha)$.
3. Perché l'orbita per $t \to -\infty$ non dà informazioni su $\alpha$?
:::
