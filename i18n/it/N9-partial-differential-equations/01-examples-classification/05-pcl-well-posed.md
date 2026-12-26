---
title: Dati e problemi ben posti
source: content/N9-partial-differential-equations/01-examples-classification/05-pcl-well-posed.md
source_hash: "da0066c6"
translator: agent
reviewed_by: ""
---

## Tre tipi di dati

Sia $U$ un aperto limitato in $\mathbb{R}^n$ con bordo di classe $C^1$ e con il versore normale esterno $\nu$. I dati di Dirichlet danno i valori di $u$ su $\partial U$. I dati di Neumann danno la derivata normale $\partial_\nu u$ su $\partial U$. Il [[dirichlet-problem|problema di Dirichlet]] per l'equazione di Laplace chiede una funzione armonica con dati di Dirichlet assegnati.

I dati di Cauchy danno $u$ e tutte le derivate normali di ordine inferiore a $m$ su una superficie $S$, per un'equazione di ordine $m$. Per $m = 2$ danno $u$ e $\partial_\nu u$. Il **problema di Cauchy** chiede una soluzione vicino a $S$ con dati di Cauchy assegnati. Per un'equazione ordinaria la superficie è un punto, e il problema di Cauchy è il [[initial-value-problem|problema di Cauchy ordinario]]. Quando $S$ è l'insieme $t = 0$ e l'equazione ha ordine $m$ in $t$, i dati sono $u$, $u_t$, ..., $\partial_t^{m-1} u$ al tempo $0$. Per l'equazione del calore l'ordine in $t$ è $1$, e si parla di problema di Cauchy anche se è dato solo $u(x, 0) = g(x)$. La @fig:pcl-data mostra i dati che corrispondono a ciascun tipo, come dimostrano i Capitoli da 3 a 6.

::: figure fig:pcl-data {fig=n9-pcl-data width=0.95}
Dove sono assegnati i dati per ciascun tipo. (a) Equazione di Laplace: una condizione su tutto il bordo. (b) Equazione del calore su un intervallo: $u$ per $t = 0$ e una condizione a ciascun estremo. (c) Equazione delle onde su un intervallo: $u$ e $u_t$ per $t = 0$ e una condizione a ciascun estremo.
:::

::: definition def:pcl-well-posed (Problema ben posto)
Un problema consiste in un'equazione, un insieme $X$ di dati e un insieme $Y$ di funzioni in cui si cerca una soluzione. Su $X$ e $Y$ è data una distanza. Il problema è un **problema ben posto** se:

1. per ogni $g \in X$ esiste una soluzione $u \in Y$;
2. per ogni $g \in X$ esiste al più una soluzione in $Y$;
3. la soluzione dipende continuamente dai dati: se $g_n \to g$ in $X$, allora le soluzioni soddisfano $u_n \to u$ in $Y$.
:::

::: lean def:pcl-well-posed
:::

Hadamard chiese le prime due proprietà nel 1902 [@hadamard1902], e nelle sue lezioni discute la terza [@hadamard1923]. I dati misurati contengono errori, e un programma arrotonda i numeri. Senza la terza proprietà la soluzione calcolata potrebbe non avere niente a che fare con quella vera. Quando dici che un problema è ben posto, devi dire quali sono $X$ e $Y$.

::: example ex:pcl-neumann (Un problema senza unicità)
Considera $\Delta u = 0$ in $U$ con $\partial_\nu u = h$ su $\partial U$. Se $u$ è una soluzione, allora anche $u + C$ lo è per ogni costante $C$, e la seconda proprietà non vale. Anche la prima non vale. Per il teorema della divergenza $\int_{\partial U} h \, dS = \int_U \Delta u \, dx = 0$ per una soluzione di classe $C^2$ fino al bordo. Quindi non esiste nessuna soluzione di questo tipo quando $\int_{\partial U} h \, dS \ne 0$.
:::

::: example ex:pcl-heat-circle (L'equazione del calore sulla circonferenza)
Sia $X$ l'insieme delle funzioni continue reali sulla circonferenza la cui serie di Fourier converge assolutamente, con la distanza $\max |f - g|$. Sia $Y$ l'insieme delle funzioni continue limitate su $\mathbb{T} \times [0, \infty)$ che soddisfano $u_t = u_{\theta\theta}$ per $t > 0$, con la distanza $\sup |u - v|$. Per il @thm:fwrk-heat esiste una e una sola soluzione per ogni $f \in X$. In modulo è al più $\max |f|$, per la parte 3 di questo teorema. La stessa parte, applicata a $f - g$, dà $\sup |u - v| \le \max |f - g|$. Quindi il problema è ben posto.
:::

## L'esempio di Hadamard

Prendi l'equazione di Laplace nel piano con dati di Cauchy sulla retta $y = 0$:
$$ u_{xx} + u_{yy} = 0 , \qquad u(x, 0) = 0 , \qquad u_y(x, 0) = g(x) . $$ {#eq:pcl-hadamard-problem}
La retta non è caratteristica, quindi per la @prop:pcl-cauchy-data i dati sono compatibili con l'equazione.

::: proposition prop:pcl-hadamard (L'esempio di Hadamard)
Per $n \ge 1$ sia $g_n(x) = e^{-\sqrt n} \sin nx$ e
$$ u_n(x, y) = \frac{e^{-\sqrt n}}{n} \sin nx \, \sinh ny . $$

1. La funzione $u_n$ risolve l'@eq:pcl-hadamard-problem con $g = g_n$ su tutto il piano.
2. Per ogni $k \ge 0$, $\sup_x |g_n^{(k)}(x)| \to 0$ per $n \to \infty$.
3. Per ogni $y \ne 0$, $\sup_x |u_n(x, y)| \to \infty$ per $n \to \infty$.

Sia $X$ contenente $0$ e tutte le $g_n$, con una distanza che usa le norme del sup di $g$ e di un numero finito di sue derivate. Sia $Y$ contenente $0$ e tutte le $u_n$, e supponi che la convergenza in $Y$ implichi la convergenza uniforme su una retta $y = y_0$ con $0 < |y_0| < \delta$. Allora il problema di Cauchy @eq:pcl-hadamard-problem sulla striscia $|y| < \delta$ non è ben posto.
:::

::: proof
Parte 1. $(u_n)_{xx} = -n^2 u_n$ e $(u_n)_{yy} = n^2 u_n$. Inoltre $\sinh 0 = 0$, e $(u_n)_y = e^{-\sqrt n} \sin nx \cosh ny$ vale $g_n$ per $y = 0$.

Parte 2. La derivata $g_n^{(k)}$ è $\pm n^k e^{-\sqrt n}$ per $\sin nx$ o $\cos nx$. Quindi il suo valore massimo in modulo è $n^k e^{-\sqrt n}$, che tende a $0$, poiché con $s = \sqrt n$ diventa $s^{2k} e^{-s}$.

Parte 3. Il massimo rispetto a $x$ è
$$ \sup_x |u_n(x, y)| = \frac{e^{-\sqrt n}}{n} \sinh n|y| = \frac{e^{n|y| - \sqrt n}}{2n} \big( 1 - e^{-2n|y|} \big) . $$ {#eq:pcl-hadamard-size}
Per $y \ne 0$ fissato, l'esponente $n|y| - \sqrt n$ è almeno $n|y|/2$ per $n$ grande, e $e^{n|y|/2}/n \to \infty$.

Per l'ultima affermazione, supponi che il problema sia ben posto. Per l'unicità $u_n$ è la soluzione per $g_n$, e $0$ è la soluzione per $g = 0$. Per la parte 2, $g_n \to 0$ in $X$. Quindi $u_n \to 0$ uniformemente sulla retta $y = y_0$, in contraddizione con la parte 3.
:::

::: lean prop:pcl-hadamard
:::

::: example ex:pcl-hadamard-numbers (I dati di Hadamard con $n = 100$)
Per $n = 100$ i dati hanno grandezza $e^{-10} = 4.54 \cdot 10^{-5}$. Per $y = 1$ la soluzione ha grandezza
$$ \frac{e^{-10}}{100} \sinh 100 = \frac{e^{90}}{200} \big( 1 - e^{-200} \big) = 6.10 \cdot 10^{36} . $$
Per $y = 0.1$, dove $e^{-10} \sinh 10$ è vicino a $\frac12$, la grandezza è ancora solo $0.0050$. La @fig:pcl-hadamard mostra la crescita con $n$.
:::

::: figure fig:pcl-hadamard {fig=n9-pcl-hadamard width=0.75}
La grandezza $e^{-\sqrt n}$ dei dati e la grandezza dell'@eq:pcl-hadamard-size della soluzione per $y = 1$, su scala logaritmica. Per $n = 100$ valgono $4.5 \cdot 10^{-5}$ e $6.1 \cdot 10^{36}$.
:::

Manca anche l'esistenza. Se $g$ non è analitica reale, l'@eq:pcl-hadamard-problem non ha soluzione di classe $C^2$ su una striscia $0 \le y < \delta$ (@exr:pcl-hadamard-lectures).

## L'equazione del calore all'indietro nel tempo

Sia nota la temperatura di una barra al tempo $T$. Qual era al tempo $0$? Con $s = T - t$ l'equazione del calore $u_t = u_{xx}$ diventa $u_s = -u_{xx}$. La sua soluzione con dato $\sin nx$ per $s = 0$ è $e^{n^2 s} \sin nx$. Quindi un errore di frequenza $n$ cresce del fattore $e^{n^2 s}$, ancora più che nell'esempio di Hadamard. L'@exr:pcl-backward-heat lo precisa.

La ricerca della sorgente di un inquinamento è un problema di questo tipo. In questi casi servono altre informazioni, come una maggiorazione della soluzione [@isakov2017].

::: check chk:pcl-well-posed
1. Quale delle tre proprietà non vale per $u_x = 0$ nel piano con i dati $u(x, 0) = g(x)$?
2. Nella @prop:pcl-hadamard sostituisci $e^{-\sqrt n}$ con $\frac1n$. Le parti 2 e 3 restano vere?
3. Un programma risolve l'@eq:pcl-hadamard-problem con errori di arrotondamento di grandezza $10^{-16}$. Per quale $n$, circa, l'errore raggiunge la grandezza $1$ per $y = 1$?
:::
