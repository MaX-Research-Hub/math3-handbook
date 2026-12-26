---
title: Le onde
source: content/N9-partial-differential-equations/11-fourier-fundamental/03-pfs-wave.md
source_hash: "378855d4"
translator: agent
reviewed_by: ""
---

## Tre nuclei con una sola trasformata

Per l'operatore delle onde $\Box = \partial_t^2 - \Delta$ (velocità $1$) prendi la trasformata in $x$. La soluzione di $u_{tt} = \Delta u$ con $u = 0$ e $u_t = h$ in $t = 0$ ha $\hat u(\xi, t) = S_t(\xi) \hat h(\xi)$ con il fattore dell'@eq:fpde-wave-factors,
$$ S_t(\xi) = \frac{\sin(2\pi t|\xi|)}{2\pi|\xi|} \quad (\xi \ne 0) , \qquad S_t(0) = t . $$ {#eq:pfs-wave-factor}
Una spinta nel punto $0$ è $h = \delta$ con $\hat h = 1$. Quindi il suo effetto al tempo $t$ è la trasformata inversa di $S_t$. La funzione $S_t$ non è integrabile, nemmeno per $n = 1$, quindi non possiamo applicare la formula di inversione e dobbiamo indovinare l'inversa. Le formule del Capitolo 6 ci dicono che cosa provare. Per $t > 0$ sia $W_t$ la seguente misura positiva su $\mathbb{R}^n$:

- per $n = 1$, la misura con densità $\frac12$ su $(-t, t)$ e $0$ altrove;
- per $n = 2$, la misura con densità $\frac{1}{2\pi\sqrt{t^2 - |x|^2}}$ su $|x| < t$ e $0$ altrove;
- per $n = 3$, la misura $\frac{1}{4\pi t} \, dS$ sulla sfera $|x| = t$, dove $dS$ è la sua misura superficiale.

I nuclei sono diversi (@fig:pfs-wave-kernels), anche se la formula per $S_t$ è la stessa in ogni dimensione. Definisci $W$ su $\mathbb{R}^n \times \mathbb{R}$ con
$$ \langle W, \varphi \rangle = \int_0^\infty \int_{\mathbb{R}^n} \varphi(x, t) \, dW_t(x) \, dt , \qquad \varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R}) . $$ {#eq:pfs-wave-solution}

::: figure fig:pfs-wave-kernels {fig=n9-pfs-wave-kernels width=0.95}
I nuclei $W_1$ nelle dimensioni $1$, $2$ e $3$, rispetto alla distanza dall'origine. Per $n = 1$ la densità è $\frac12$. Per $n = 2$ è $\frac{1}{2\pi} = 0.159$ nell'origine e infinita al bordo. Per $n = 3$ non c'è densità: la massa $1$ è sulla sfera unitaria, e la freccia la rappresenta. Tutte e tre hanno massa totale $1$.
:::

::: theorem thm:pfs-wave (I nuclei delle onde nelle dimensioni uno, due e tre) {lean="none: Mathlib has no wave kernels as distributions and no surface measures on spheres with their Fourier transform"}
Sia $n \in \{ 1, 2, 3 \}$.

1. Per $t > 0$ la misura $W_t$ ha massa totale $t$, e $\int e^{-2\pi i x \cdot \xi} \, dW_t(x) = S_t(\xi)$ per ogni $\xi \in \mathbb{R}^n$.
2. Il funzionale $W$ è una distribuzione, e $\Box W = \delta$ su $\mathbb{R}^n \times \mathbb{R}$.
3. Il supporto di $W$ è il cono pieno $\{ |x| \le t \}$ per $n = 1$ e $n = 2$. Per $n = 3$ è solo la superficie $\{ |x| = t \}$, con $t \ge 0$.
:::

::: proof
Il piano: calcoliamo la trasformata per $n = 1$ e $n = 3$, e scendiamo da $\mathbb{R}^3$ a $\mathbb{R}^2$. La parte 2 è un'integrazione per parti in $t$ per ogni $\xi$.

*Passo 1: $n = 1$.* Vale $\frac12 \int_{-t}^t e^{-2\pi i x\xi} \, dx = \frac{\sin 2\pi t\xi}{2\pi\xi}$ per $\xi \ne 0$. Questa funzione è pari in $\xi$. Per $\xi = 0$ il valore è $t$.

*Passo 2: $n = 3$.* La misura non cambia per rotazioni, quindi puoi prendere $\xi = |\xi| e_3$. Per Archimede, la parte della sfera $|x| = t$ compresa tra due quote $x_3$ ha area $2\pi t$ moltiplicato per la differenza delle quote. Perciò
$$ \frac{1}{4\pi t} \int_{|x| = t} e^{-2\pi i x_3|\xi|} \, dS(x) = \frac{1}{4\pi t} \int_{-t}^t e^{-2\pi i s|\xi|} \, 2\pi t \, ds = \frac12 \int_{-t}^t e^{-2\pi i s|\xi|} \, ds = S_t(\xi) . $$
La massa è il valore in $\xi = 0$, cioè $\frac{4\pi t^2}{4\pi t} = t$.

*Passo 3: $n = 2$.* Sia $\chi$ continua e limitata su $\mathbb{R}^2$. La sfera $|x| = t$ in $\mathbb{R}^3$ è fatta dei due grafici $x_3 = \pm\sqrt{t^2 - x_1^2 - x_2^2}$ e di una circonferenza di area $0$. L'elemento d'area di ciascun grafico è $\frac{t}{\sqrt{t^2 - x_1^2 - x_2^2}} \, dx_1 \, dx_2$. Quindi
$$ \frac{1}{4\pi t} \int_{|x| = t} \chi(x_1, x_2) \, dS(x) = \frac{2}{4\pi t} \int_{|y| < t} \chi(y) \, \frac{t}{\sqrt{t^2 - |y|^2}} \, dy = \int_{\mathbb{R}^2} \chi \, dW_t . $$
Questa è l'@eq:pwv-disc-mean con altre lettere. Per $\chi(y) = e^{-2\pi i y \cdot \xi}$ il primo membro è la trasformata del nucleo in $\mathbb{R}^3$ nel punto $(\xi, 0)$. Per il Passo 2 vale $S_t(\xi)$, poiché $|(\xi, 0)| = |\xi|$. Questo dimostra la parte 1.

*Passo 4: $W$ è una distribuzione.* La misura $W_t$ è $t$ moltiplicato per l'immagine di $W_1$ con $x \mapsto tx$, quindi $\int \varphi(x, t) \, dW_t(x) = t \int \varphi(tx, t) \, dW_1(x)$ è continua in $t$. Se $\varphi = 0$ per $t \ge T$, allora $|\langle W, \varphi \rangle| \le \frac{T^2}{2} \sup|\varphi|$.

*Passo 5: la trasformata in $x$.* Sia $\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ e $\hat\varphi(\xi, t) = \int \varphi(x, t) e^{-2\pi i x \cdot \xi} \, dx$. Poiché $\varphi$ è liscia e vale $0$ fuori da un insieme compatto, $\hat\varphi$ e le sue derivate in $t$ sono al più $C_N (1 + |\xi|)^{-N}$ per ogni $N$, uniformemente in $t$. Per inversione (@thm:ftr-inversion) $\varphi(x, t) = \int \hat\varphi(\xi, t) e^{2\pi i x \cdot \xi} \, d\xi$. Integra rispetto a $W_t$ e usa il teorema di Fubini, la parte 1 e $S_t(-\xi) = S_t(\xi)$: ottieni $\int \varphi(x, t) \, dW_t(x) = \int S_t(\xi) \, \hat\varphi(\xi, t) \, d\xi$.

*Passo 6: l'equazione.* L'operatore $\Box$ è il trasposto di se stesso, e $\Box\varphi$ ha trasformata $\hat\varphi_{tt} + 4\pi^2|\xi|^2 \hat\varphi$. Per il Passo 5 e il teorema di Fubini, che si applica poiché $|S_t| \le t$,
$$ \langle \Box W, \varphi \rangle = \langle W, \Box\varphi \rangle = \int_{\mathbb{R}^n} \int_0^\infty S_t \, \big( \hat\varphi_{tt} + 4\pi^2|\xi|^2 \hat\varphi \big) \, dt \, d\xi . $$
Fissa $\xi$. Integra per parti due volte in $t$. I termini per $t$ grande sono $0$. Poiché $\partial_t^2 S_t = -4\pi^2|\xi|^2 S_t$, gli integrali si cancellano, e l'integrale interno è $-S_0 \hat\varphi_t(\xi, 0) + (\partial_t S_t)|_{t=0} \, \hat\varphi(\xi, 0)$. Qui $S_0 = 0$ e $\partial_t S_t = \cos(2\pi t|\xi|)$ vale $1$ in $t = 0$. Quindi $\langle \Box W, \varphi \rangle = \int \hat\varphi(\xi, 0) \, d\xi = \varphi(0, 0)$.

*Passo 7: il supporto.* Per $n = 1$ e $n = 2$ la densità è positiva sul cono aperto $|x| < t$ e $0$ fuori dalla sua chiusura. Per $n = 3$, una funzione test che vale $0$ sulla superficie dà $\langle W, \varphi \rangle = 0$, mentre una funzione test $\varphi \ge 0$ con $\varphi(x, t) > 0$ in un punto della superficie con $t > 0$ dà un valore positivo. Il supporto è chiuso, quindi contiene l'origine.
:::

Come mostra la @fig:pfs-forward, il segnale ha velocità al più $1$. Il principio di Huygens vale in $\mathbb{R}^3$ ma non in $\mathbb{R}^2$, come nella @prop:pwv-huygens.

::: figure fig:pfs-forward {fig=n9-pfs-forward width=0.95}
Il supporto di $W$ nello spazio e nel tempo. Per $n = 1$ (a) e $n = 2$ (b) è il cono pieno $|x| \le t$. Per $n = 3$ (c) è solo la superficie $|x| = t$, disegnata qui con due delle tre variabili spaziali. Un ascoltatore in $x$ sente la spinta dal tempo $|x|$ in poi in (a) e (b), e solo al tempo $|x|$ in (c).
:::

::: example ex:pfs-kirchhoff (Di nuovo la formula di Kirchhoff)
Sia $n = 3$ e $g, h \in \mathcal{S}(\mathbb{R}^3)$. Per il @thm:fpde-wave la soluzione di $u_{tt} = \Delta u$ con $u = g$ e $u_t = h$ in $t = 0$ ha $\hat u = \partial_t S_t \, \hat g + S_t \, \hat h$. La funzione $S_t \hat h$ è la trasformata della funzione liscia $\int h(x - y) \, dW_t(y) = t \, M_h(x, t)$, dove $M_h(x, t)$ è la media di $h$ sulla sfera di raggio $t$ centrata in $x$. Quindi $u = \partial_t(t M_g) + t M_h$, che è l'@eq:pwv-kirchhoff. Per una sorgente $f \in C_c^\infty(\mathbb{R}^3 \times \mathbb{R})$ la soluzione $W * f$ è
$$ (W * f)(x, t) = \int_0^\infty \frac{1}{4\pi s} \int_{|y| = s} f(x - y, t - s) \, dS(y) \, ds = \int_{\mathbb{R}^3} \frac{f(x - y, t - |y|)}{4\pi|y|} \, dy , $$
un *potenziale ritardato*. Se $f = 0$ per $t < 0$, è l'@eq:pwv-retarded. Il Capitolo 6 chiede meno: solo poche derivate dei dati.
:::

## Nessun'altra soluzione senza passato

::: proposition prop:pfs-forward (Unicità della soluzione in avanti) {lean="none: needs the uniqueness for the wave equation for distributions, which Mathlib does not have"}
Sia $n \in \{ 1, 2, 3 \}$.

1. Se $D \in \mathcal{D}'(\mathbb{R}^n \times \mathbb{R})$ soddisfa $\Box D = 0$, e $D = 0$ sull'aperto $\{ t < 0 \}$, allora $D = 0$.
2. $W$ è l'unica soluzione fondamentale in avanti di $\Box$ su $\mathbb{R}^n \times \mathbb{R}$.
:::

::: proof
Sia $\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ uguale a $0$ fuori da $|x| \le R$ e $|t| \le R$. Sia $\psi(y, s) = \langle W, \varphi(y + \cdot, s + \cdot) \rangle$. Per il @lem:pfs-testing $\psi$ è liscia e $\Box\psi = \varphi$, e ogni punto del suo supporto ha la forma $(y, s) = (a - x, b - t)$ con $|a| \le R$, $|b| \le R$ e $|x| \le t$. Se inoltre $s \ge -1$, allora $t = b - s \le R + 1$. Quindi $|x| \le R + 1$ e $|y| \le 2R + 1$, e $-1 \le s \le R$. Perciò la parte di $\operatorname{supp} \psi$ con $s \ge -1$ è compatta.

Sia $\chi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ uguale a $1$ su un intorno di questo compatto. La funzione $(1 - \chi)\psi$ vale $0$ per $s > -1$. Quindi $\varphi - \Box(\chi\psi) = \Box\big( (1 - \chi)\psi \big)$ è una funzione test con supporto in $s \le -1$, dove $D$ vale $0$. Quindi
$$ \langle D, \varphi \rangle = \langle D, \Box(\chi\psi) \rangle = \langle \Box D, \chi\psi \rangle = 0 . $$
Per la parte 2, la differenza di due soluzioni fondamentali in avanti è una $D$ come nella parte 1.
:::

La dimostrazione usa la velocità finita: solo una parte limitata del passato agisce su un punto. Per l'operatore del calore il supporto di $E$ è il semispazio $t \ge 0$, la compattezza non vale, e nemmeno la conclusione. Anche la soluzione *all'indietro*, cioè $W$ riflessa in $t$, è una soluzione fondamentale di $\Box$.

::: check chk:pfs-wave
1. In quali dimensioni $W_t$ è data da una funzione limitata?
2. Sia $n = 3$ e $f(x, t) = \varphi(x)$ per ogni $t \in \mathbb{R}$, con $\varphi \in C_c^\infty(\mathbb{R}^3)$. Calcola il potenziale ritardato di $f$ come nell'@ex:pfs-kirchhoff. Quale potenziale trovi?
3. Sia $D$ la funzione uguale a $1$ per $x > t$ e a $0$ per $x \le t$ su $\mathbb{R} \times \mathbb{R}$. Dimostra che $\Box D = 0$. Perché questo non è in contraddizione con la @prop:pfs-forward?
:::
