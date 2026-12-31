---
title: Il teorema di Liouville-Arnold
source: content/C8-classical-mechanics/10-liouville-arnold/05-larn-theorem.md
source_hash: "d1e56ff7"
translator: agent
reviewed_by: ""
---

Ora mettiamo insieme i pezzi. Il risultato è il **teorema di Liouville-Arnold** [@arnold1989, §49].

## Il teorema

::: theorem thm:larn-liouville-arnold (Teorema di Liouville-Arnold)
Sia $(N, \omega)$ una varietà simplettica di dimensione $2n$, siano $F_1, \dots, F_n$ integrali in involuzione di $H$ e sia $\mathcal{T}$ una componente regolare compatta di un insieme di livello $M_f$.

1. $\mathcal{T}$ è una sottovarietà regolare, è invariante per il flusso di $H$ ed è diffeomorfa al toro $T^n$.
2. Esistono angoli $\varphi = (\varphi_1, \dots, \varphi_n)$ modulo $2\pi$ su $\mathcal{T}$ e un vettore $\nu \in \mathbb{R}^n$ tali che ogni moto su $\mathcal{T}$ sia
$$ \varphi(t) = \varphi(0) + t\nu . $$ {#eq:larn-linear-motion}
3. Gli angoli vengono da una base del reticolo $\Gamma$ dell'@eq:larn-stabilizer e da un punto $x_0$. Un'altra base e un altro punto danno gli angoli $\varphi' = A\varphi + c$ con $A \in \mathrm{GL}_n(\mathbb{Z})$ e una costante $c$, e il vettore $\nu' = A\nu$.
:::

::: proof
Per il @lem:larn-regular-component e la @prop:larn-commuting, $\mathcal{T}$ è una sottovarietà regolare con $n$ campi completi che commutano e sono indipendenti in ogni punto. È connessa e compatta, quindi il @thm:larn-tori con $Y = \mathcal{T}$ dà $d = n$ e il diffeomorfismo $\Psi \colon T^n \to \mathcal{T}$. Un moto che parte da $\mathcal{T}$ è una curva connessa in $M_f$, quindi resta nella componente $\mathcal{T}$.

Su $\mathcal{T}$ si ha $X_H = \sum_ia_iX_{F_i}$ con costanti $a_i$. Per la @prop:larn-action il moto per $x$ è $g^{ta}(x)$ con $a = (a_1, \dots, a_n)$. Scrivi $a = \sum_j\frac{\nu_j}{2\pi}v_j$ nella base di $\Gamma$. Allora $g^{ta}$ aggiunge $t\nu_j$ a $\varphi_j$, per l'@eq:larn-psi.

Se $v_j = \sum_iA_{ij}v'_i$, allora $\sum_j\varphi_jv_j = \sum_i(\sum_jA_{ij}\varphi_j)v'_i$. Quindi $\varphi' = A\varphi$ per lo stesso punto $x_0$, e un altro punto aggiunge una costante. La derivata rispetto a $t$ dà $\nu' = A\nu$.
:::

Un toro come in questo teorema si chiama **toro invariante** di $H$. Le ipotesi sono tutte necessarie. Senza la compattezza ottieni $T^d \times \mathbb{R}^{n - d}$ se i campi sono completi, e nessuna conclusione se non lo sono. Senza regolarità la componente può essere un punto, come in un minimo di $H$, oppure una separatrice.

I numeri $\nu_j$ sono le frequenze del toro. Dipendono dalla scelta degli angoli. Per $\nu = (1, 0)$ e $\varphi' = (\varphi_1 + \varphi_2, \varphi_2)$ non cambiano, ma per $\varphi' = (\varphi_1, \varphi_1 + \varphi_2)$ diventano $(1, 1)$. Quello che non dipende dalla scelta è l'insieme di tutti i numeri $\langle z, \nu\rangle = \sum_jz_j\nu_j$ con $z \in \mathbb{Z}^n$.

## Moto quasiperiodico

::: definition def:larn-quasi-periodic (Moto quasiperiodico)
Un moto $x(t)$ è un **moto quasiperiodico** con frequenze $\nu_1, \dots, \nu_m$ se
$$ x(t) = u(\nu_1t, \dots, \nu_mt) , \qquad t \in \mathbb{R} , $$ {#eq:larn-quasi-periodic}
con un'applicazione continua $u$ sul toro $T^m$. Un vettore $\nu \in \mathbb{R}^n$ è non risonante se $\langle z, \nu\rangle \ne 0$ per ogni $z \in \mathbb{Z}^n$ con $z \ne 0$. Altrimenti è risonante.
:::

Quindi tutti i moti su un toro invariante sono quasiperiodici. In questo libro i moti periodici sono un caso particolare, con $m = 1$.

::: example ex:larn-two-oscillators (Due oscillatori con due rapporti)
Sia $n = 2$ nell'@ex:larn-oscillators, con $f_1, f_2 > 0$. Per l'@ex:larn-action-oscillators, $\Gamma$ ha base $v_1 = (2\pi/\nu_1, 0)$, $v_2 = (0, 2\pi/\nu_2)$. Poiché $H = F_1 + F_2$, si ha $a = (1, 1)$ e le frequenze sono $\nu_1$ e $\nu_2$. Con $q^i$ di ampiezza $r_i$,
$$ q^1 = r_1\sin(\nu_1t + c_1) , \qquad q^2 = r_2\sin(\nu_2t + c_2) . $$
Per $\nu = (1, 2)$ ogni moto ha periodo $2\pi$, e $\langle(2, -1), \nu\rangle = 0$. Per $\nu = (1, \sqrt2)$ il vettore è non risonante, poiché $\sqrt2$ è irrazionale. Il moto non si ripete mai. La sua orbita è densa nel toro per la @prop:vff-kronecker, quindi la curva nel piano di $q^1$ e $q^2$ è densa nel rettangolo $\lvert q^i\rvert \le r_i$. Questa è la @fig:larn-opening.
:::

Per $n = 2$ e $\nu_1 \ne 0$ le orbite sono quelle di $\partial_1 + \alpha\,\partial_2$ con $\alpha = \nu_2/\nu_1$. Per la @prop:vff-kronecker sono chiuse per $\alpha$ razionale e dense per $\alpha$ irrazionale (@fig:larn-kronecker).

::: figure fig:larn-kronecker {fig=c8-larn-kronecker width=0.95}
Un'orbita sul toro $T^2$, disegnata nel quadrato $[0, 2\pi]^2$ degli angoli. (a) $\nu = (3, 2)$: l'orbita si chiude dopo tre giri in $\varphi_1$ e due in $\varphi_2$. (b) $\nu = (1, \sqrt2)$: i primi $18$ giri in $\varphi_1$. L'orbita non si chiude mai e i suoi punti si avvicinano a ogni punto.
:::

## Medie nel tempo

Quanto tempo un moto trascorre in una parte del toro? Per un $\nu$ non risonante la risposta è: tanto quanto richiede il volume di questa parte.

::: proposition prop:larn-weyl (Media nel tempo e media nello spazio)
Sia $\nu \in \mathbb{R}^n$ non risonante e sia $u \colon T^n \to \mathbb{C}$ continua. Allora
$$ \lim_{T \to \infty}\frac1T\int_0^Tu(\varphi + t\nu)\,dt = \frac1{(2\pi)^n}\int_{[0, 2\pi]^n}u\,d\varphi_1 \cdots d\varphi_n , $$ {#eq:larn-weyl}
uniformemente in $\varphi \in T^n$. In particolare ogni orbita $\{\varphi + t\nu \mid t \ge 0\}$ è densa in $T^n$.
:::

::: proof
Indica con $A_T(u)$ la media nel tempo a sinistra e con $\bar u$ il secondo membro. Prima sia $u = e^{i\langle z, \varphi\rangle}$ con $z \in \mathbb{Z}^n$. Per $z = 0$ tutti e due valgono $1$. Per $z \ne 0$ si ha $\bar u = 0$, e con $\langle z, \nu\rangle \ne 0$
$$ \lvert A_T(u)\rvert = \left\lvert\frac{e^{iT\langle z, \nu\rangle} - 1}{iT\langle z, \nu\rangle}\right\rvert \le \frac2{T\lvert\langle z, \nu\rangle\rvert} \to 0 . $$ {#eq:larn-weyl-rate}
Tutti e due i membri sono lineari in $u$, quindi l'affermazione vale per ogni somma finita di queste funzioni. Queste somme formano un'algebra complessa di funzioni continue sul toro compatto. L'algebra contiene $1$, separa i punti ed è chiusa per coniugazione. Per il @thm:sw-complex è densa in $C(T^n, \mathbb{C})$. Dati $u$ e $\varepsilon > 0$, scegli una somma $w$ con $\lvert u - w\rvert \le \varepsilon$ dappertutto. Allora $\lvert A_T(u) - A_T(w)\rvert \le \varepsilon$ e $\lvert\bar u - \bar w\rvert \le \varepsilon$. Quindi $\lvert A_T(u) - \bar u\rvert \le 3\varepsilon$ per ogni $T$ sufficientemente grande, e per ogni $\varphi$.

Se un'orbita non incontra un insieme aperto $V \ne \varnothing$, prendi una funzione continua $u \ge 0$ che vale $0$ fuori da $V$ ed è positiva in qualche suo punto. La sua media nel tempo è $0$ per ogni $T$, ma $\bar u > 0$: una contraddizione.
:::

Per successioni al posto dei flussi, queste medie sono l'oggetto del teorema di Weyl sulla distribuzione uniforme [@weyl1916]. Se $\langle z, \nu\rangle = 0$ con $z \ne 0$, allora la funzione $\langle z, \varphi\rangle$ modulo $2\pi$ è costante su ogni orbita. Quindi nessuna orbita è densa e l'enunciato non vale per $u = e^{i\langle z, \varphi\rangle}$. La dimostrazione non dice con quale rapidità converge la media per ogni $u$. La stima dell'@eq:larn-weyl-rate è debole quando qualche $\lvert\langle z, \nu\rangle\rvert$ è piccolo. Questi piccoli divisori tornano nella @sec:kam-small-divisors, dove la @def:kam-diophantine li limita dal basso.

::: check chk:larn-theorem
1. Un toro di dimensione 3 ha $\nu = (1, \sqrt2, 1 + \sqrt2)$. Il vettore $\nu$ è risonante? Un'orbita è chiusa o densa?
2. Trova $A \in \mathrm{GL}_2(\mathbb{Z})$ che porta $\nu = (2, 3)$ in $(1, 0)$.
3. Per $\nu = (1, \sqrt2)$, trova la media nel tempo di $\cos^2\varphi_1 \sin^2\varphi_2$ lungo un'orbita qualsiasi.
:::
