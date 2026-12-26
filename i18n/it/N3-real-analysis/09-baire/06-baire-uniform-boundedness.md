---
title: Limitatezza uniforme
source: content/N3-real-analysis/09-baire/06-baire-uniform-boundedness.md
source_hash: "b99052c2"
translator: agent
reviewed_by: ""
---

Una famiglia di funzioni continue può essere limitata in ogni punto e tuttavia non essere limitata su nessun intorno di un dato punto. Il teorema di Baire dice fin dove questo può accadere: su uno spazio completo, una famiglia limitata in ogni punto è limitata uniformemente su una palla. Per le applicazioni lineari una sola palla basta a limitare l'intera famiglia. Questo è il teorema di Banach e Steinhaus, e mostra che alcune funzioni continue hanno serie di Fourier divergenti.

## Limitata in ogni punto, limitata su una palla

::: proposition prop:baire-osgood (Teorema di Osgood)
Sia $X$ uno spazio metrico completo non vuoto e sia $\mathcal{F}$ una famiglia di funzioni continue $X \to \mathbb{R}$ tale che $\sup_{f \in \mathcal{F}} |f(x)| < \infty$ per ogni $x \in X$. Allora esistono una palla aperta non vuota $B$ e un numero $n$ tali che $|f(y)| \le n$ per ogni $f \in \mathcal{F}$ e ogni $y \in B$. L'unione di queste palle è densa in $X$.
:::

::: proof
Per $n \ge 1$ sia $A_n = \{ x \in X : |f(x)| \le n \text{ per ogni } f \in \mathcal{F} \}$. È l'intersezione degli insiemi chiusi $\{ x : |f(x)| \le n \}$, quindi è chiuso. Per ipotesi ogni $x$ appartiene ad $A_n$ per qualche $n$, dunque $X = \bigcup_n A_n$. Per il punto 3 del @cor:baire-category l'insieme $\bigcup_n \operatorname{int} A_n$ è denso. Attorno a ognuno dei suoi punti c'è una palla contenuta in qualche $A_n$, e su quella palla tutte le $|f|$ sono al più $n$.
:::

La proposizione è dovuta a Osgood, che la dimostrò nel 1897 per successioni di funzioni continue su un intervallo [@osgood1897]. Come nel teorema di Baire, la completezza è necessaria. La famiglia dell'@ex:baire-c00 qui sotto vive su uno spazio incompleto, ed è limitata in ogni punto ma non su alcuna palla.

## Il teorema di Banach e Steinhaus

Per le applicazioni lineari la maggiorazione su una palla si estende a tutto lo spazio per linearità. Usiamo le applicazioni lineari limitate e la norma operatore del Capitolo 7 (@def:nsp-bounded-operator, @def:nsp-operator-norm).

::: theorem thm:baire-uniform-boundedness (Principio di limitatezza uniforme)
Sia $V$ uno spazio di Banach, sia $W$ uno spazio normato e sia $(T_i)_{i \in I}$ una famiglia di applicazioni lineari limitate $V \to W$.

1. Se $\sup_{i} \lVert T_i x \rVert < \infty$ per ogni $x \in V$, allora $\sup_{i} \lVert T_i \rVert < \infty$.
2. Se $\sup_{i} \lVert T_i \rVert = \infty$, allora l'insieme dei punti $x \in V$ con $\sup_{i} \lVert T_i x \rVert = \infty$ è residuale in $V$ e in particolare denso.
:::

::: proof
Per $n \ge 1$ sia $A_n = \{ x \in V : \lVert T_i x \rVert \le n \text{ per ogni } i \in I \}$. Ciascuna funzione $x \mapsto \lVert T_i x \rVert$ è continua, poiché $\big| \lVert T_i x \rVert - \lVert T_i y \rVert \big| \le \lVert T_i \rVert \, \lVert x - y \rVert$. Quindi $A_n$ è chiuso. Dimostriamo questo: se qualche $A_n$ contiene una palla $B(x_0, r)$ con $r > 0$, allora $\lVert T_i \rVert \le 2n/r$ per ogni $i$.

Sia $\lVert u \rVert \le 1$ e $0 < s < r$. Allora $x_0$ e $x_0 + su$ appartengono a $B(x_0, r)$, quindi per la linearità di $T_i$,
$$ s \lVert T_i u \rVert = \lVert T_i(x_0 + su) - T_i x_0 \rVert \le n + n = 2n . $$
Dunque $\lVert T_i u \rVert \le 2n/s$, e per $s \to r$ si ottiene $\lVert T_i u \rVert \le 2n/r$. Questo dà la stima di $\lVert T_i \rVert$.

1. Sotto l'ipotesi $V = \bigcup_n A_n$, e per il @cor:baire-category qualche $A_n$ ha interno non vuoto. Quindi qualche $A_n$ contiene una palla e $\sup_i \lVert T_i \rVert \le 2n/r$.
2. Se le norme sono non limitate, nessun $A_n$ contiene una palla. Quindi ogni chiuso $A_n$ ha interno vuoto ed è raro. I punti con $\sup_i \lVert T_i x \rVert < \infty$ formano l'insieme magro $\bigcup_n A_n$. Il suo complementare è residuale e denso per il @cor:baire-category.
:::

::: lean thm:baire-uniform-boundedness
:::

Banach e Steinhaus chiamarono il punto 2 il principio della condensazione delle singolarità [@banachsteinhaus1927].

::: corollary cor:baire-pointwise-limit (Limiti puntuali di applicazioni lineari limitate)
Sia $V$ uno spazio di Banach, $W$ uno spazio normato e $T_k \colon V \to W$ applicazioni lineari limitate tali che $T x = \lim_k T_k x$ esista per ogni $x \in V$. Allora $T$ è un'applicazione lineare limitata e $\lVert T \rVert \le \sup_k \lVert T_k \rVert < \infty$.
:::

::: proof
L'applicazione $T$ è lineare, poiché i limiti rispettano somme e moltiplicazioni. Una successione convergente è limitata, quindi $\sup_k \lVert T_k x \rVert < \infty$ per ogni $x$, e $C = \sup_k \lVert T_k \rVert$ è finito per il @thm:baire-uniform-boundedness. Allora $\lVert T x \rVert = \lim_k \lVert T_k x \rVert \le C \lVert x \rVert$.
:::

::: lean cor:baire-pointwise-limit
:::

La completezza di $V$ è necessaria.

::: example ex:baire-c00 (Una famiglia limitata in ogni punto su uno spazio incompleto)
Sia $c_{00}$ lo spazio delle successioni reali con solo un numero finito di termini non nulli, munito della norma del sup. Non è completo. Sia $T_n x = n x_n$, un'applicazione lineare $c_{00} \to \mathbb{R}$ con $|T_n x| \le n \lVert x \rVert_\infty$. Per la successione $e_n$ con l'$n$-esimo termine uguale a $1$ e gli altri uguali a $0$, si ha $|T_n e_n| = n$, quindi $\lVert T_n \rVert = n$. Per un fissato $x \in c_{00}$, si ha $x_n = 0$ per ogni $n$ abbastanza grande, quindi $\sup_n |T_n x| < \infty$. La famiglia è limitata in ogni punto, ma le sue norme sono non limitate. È inoltre non limitata su ogni palla $B(x_0, r)$: per $n$ grande, $x_0 + \tfrac{r}{2} e_n$ appartiene alla palla e $T_n$ vi assume il valore $\tfrac{nr}{2}$.
:::

## Una funzione continua con serie di Fourier divergente

Una funzione continua $f$ su $[-\pi, \pi]$ ha coefficienti di Fourier
$$ a_k = \frac{1}{\pi} \int_{-\pi}^{\pi} f(t) \cos kt \, dt , \qquad b_k = \frac{1}{\pi} \int_{-\pi}^{\pi} f(t) \sin kt \, dt , $$
e la sua serie di Fourier è $\tfrac{a_0}{2} + \sum_{k \ge 1} (a_k \cos kx + b_k \sin kx)$. La somma parziale in $x = 0$ è
$$ S_n f(0) = \frac{a_0}{2} + \sum_{k=1}^n a_k = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(t) D_n(t) \, dt , \qquad D_n(t) = 1 + 2 \sum_{k=1}^n \cos kt . $$ {#eq:baire-dirichlet-kernel}
La funzione $D_n$ è il nucleo di Dirichlet. L'identità $2 \cos kt \sin \tfrac{t}{2} = \sin (k + \tfrac12) t - \sin (k - \tfrac12) t$ rende la somma telescopica e dà $D_n(t) = \sin((n + \tfrac12) t)/\sin \tfrac{t}{2}$ per $0 < |t| \le \pi$.

Sia $V$ lo spazio delle funzioni continue $f$ su $[-\pi, \pi]$ con $f(-\pi) = f(\pi)$, munito della norma del sup. È un sottospazio chiuso di $C[-\pi, \pi]$, quindi è uno spazio di Banach. Per ogni $n$ l'applicazione $\varphi_n(f) = S_n f(0)$ è lineare su $V$.

::: proposition prop:baire-lebesgue-constants (Le somme parziali in un punto)
L'applicazione lineare $\varphi_n \colon V \to \mathbb{R}$ è limitata e
$$ \lVert \varphi_n \rVert = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_n(t)| \, dt \ge \frac{4}{\pi^2} \log(n + 1) . $$ {#eq:baire-lebesgue-constants}
:::

::: proof
Sia $L_n = \tfrac{1}{2\pi} \int_{-\pi}^{\pi} |D_n|$. Per l'@eq:baire-dirichlet-kernel, $|\varphi_n(f)| \le L_n \lVert f \rVert_\infty$, quindi $\lVert \varphi_n \rVert \le L_n$. Per la disuguaglianza inversa, $D_n$ cambia segno in un numero finito di punti, i suoi $2n$ zeri in $[-\pi, \pi]$. Sia $g$ il segno di $D_n$, modificato in una funzione continua sugli intervalli di lunghezza $2\eta$ intorno a tali zeri, dove passa linearmente da $-1$ a $1$ o viceversa. Allora $g \in V$, poiché $D_n$ è pari, e $\lVert g \rVert_\infty \le 1$. Poiché $|D_n| \le 2n + 1$, $|\varphi_n(g) - L_n| \le \tfrac{1}{2\pi} \cdot 2n \cdot 2\eta \cdot 2(2n + 1)$, che tende a $0$ per $\eta \to 0$. Quindi $\lVert \varphi_n \rVert \ge L_n$.

Per la stima dal basso usiamo $\sin \tfrac{t}{2} \le \tfrac{t}{2}$ per $t \in [0, \pi]$, la parità di $D_n$ e la sostituzione $u = (n + \tfrac12) t$:
$$ \int_{-\pi}^{\pi} |D_n| = 2 \int_0^\pi \frac{|\sin (n + \frac12) t|}{\sin \frac{t}{2}} \, dt \ge 4 \int_0^\pi \frac{|\sin (n + \frac12) t|}{t} \, dt = 4 \int_0^{(n + \frac12)\pi} \frac{|\sin u|}{u} \, du . $$
Su $[(k - 1)\pi, k\pi]$ la funzione integranda è almeno $|\sin u|/(k\pi)$, il cui integrale è $2/(k\pi)$. Sommiamo per $k = 1, \dots, n$:
$$ \int_{-\pi}^{\pi} |D_n| \ge \frac{8}{\pi} \sum_{k=1}^n \frac1k \ge \frac{8}{\pi} \log(n + 1) , $$
confrontando la somma con $\int_1^{n+1} dx/x$. Dividiamo per $2\pi$.
:::

I numeri $L_n$ sono le costanti di Lebesgue. Crescono come $\log n$, quindi $\sup_n \lVert \varphi_n \rVert = \infty$, e si applica il punto 2 del @thm:baire-uniform-boundedness.

::: corollary cor:baire-fourier-divergence (Una serie di Fourier divergente)
Le funzioni continue $f$ con $f(-\pi) = f(\pi)$ la cui serie di Fourier ha somme parziali non limitate in $0$ formano un insieme residuale di $V$. In particolare esiste una funzione continua la cui serie di Fourier diverge in $0$.
:::

La dimostrazione non fornisce una formula per una funzione di questo tipo, ma mostra che sono tipiche.

::: check chk:baire-uniform-boundedness
1. Sia $T_n \colon \mathbb{R} \to \mathbb{R}$ definita da $T_n x = n x$. La famiglia è limitata in ogni punto?
2. Nella dimostrazione del @thm:baire-uniform-boundedness, perché $x_0 + su$ appartiene alla palla $B(x_0, r)$?
3. Calcola $D_1(t)$ e $L_1 = \tfrac{1}{2\pi} \int_{-\pi}^{\pi} |1 + 2 \cos t| \, dt$.
:::
