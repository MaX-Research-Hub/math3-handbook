---
title: Pendoli, catene e una molecola
source: content/C8-classical-mechanics/04-small-oscillations/04-sosc-examples.md
source_hash: "99ad1050"
translator: agent
reviewed_by: ""
---

In ognuno di quattro sistemi scriviamo $T_0$ e $U_0$, risolviamo $U_0s = \lambda T_0s$ e ricaviamo il moto.

## Il pendolo doppio

::: example ex:sosc-double-pendulum (I due modi del pendolo doppio)
Nelle unità dell'@ex:lagm-double-pendulum le energie sono
$$ T = \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) , \qquad U = -2\cos\theta_1 - \cos\theta_2 . $$
In $\theta_1 = \theta_2 = 0$ poni $\cos(\theta_1 - \theta_2) = 1$ in $T$ e calcola le derivate seconde di $U$:
$$ T_0 = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix} . $$ {#eq:sosc-double-matrices}
L'equazione @eq:sosc-secular è $(2 - 2\lambda)(1 - \lambda) - \lambda^2 = \lambda^2 - 4\lambda + 2 = 0$. Quindi $\lambda = 2 \mp \sqrt2$, da cui $\nu_1 = \sqrt{2 - \sqrt2} = 0.765367$ e $\nu_2 = \sqrt{2 + \sqrt2} = 1.847759$.

Per $s = (u, w)$ la seconda riga di $U_0s = \lambda T_0s$ dà $w = \lambda(u + w)$. Si ha $w/u = \lambda/(1 - \lambda)$, cioè $\sqrt2$ per $\lambda = 2 - \sqrt2$ e $-\sqrt2$ per $\lambda = 2 + \sqrt2$. Queste sono le forme della @fig:sosc-opening.

Il rapporto delle pulsazioni è $\nu_2/\nu_1 = 1 + \sqrt2$, un numero irrazionale. Quindi un moto lineare che contiene tutti e due i modi non si ripete mai.
:::

## Due pendoli e una molla debole

I sistemi le cui parti agiscono l'una sull'altra sono **oscillatori accoppiati**. L'accoppiamento si manifesta negli elementi fuori dalla diagonale di $T_0$ o $U_0$.

::: example ex:sosc-beats (Due pendoli uniti da una molla debole)
Due pendoli uguali di lunghezza $\ell$ e massa $m$ sono appesi fianco a fianco in un piano. Una molla di costante elastica $k$ unisce le masse, ed è alla sua lunghezza naturale quando tutti e due pendono verso il basso. Per angoli piccoli $q_1, q_2$ si allunga di $\ell(q_2 - q_1)$ al primo ordine, quindi $U_2 = \frac12mg\ell(q_1^2 + q_2^2) + \frac12k\ell^2(q_2 - q_1)^2$. Dividi per $m\ell^2$ e poni $\eta = k/m$. Allora $T_0 = I$ e
$$ U_0 = \begin{pmatrix} g/\ell + \eta & -\eta \\ -\eta & g/\ell + \eta \end{pmatrix} , \qquad \nu_1 = \sqrt{g/\ell} , \qquad \nu_2 = \sqrt{g/\ell + 2\eta} , $$
con le forme $(1, 1)$ e $(1, -1)$.

Ora sposta solo il primo pendolo fino all'angolo $A$ e lascialo andare. Allora $q = \frac{A}{2}(1, 1)\cos\nu_1t + \frac{A}{2}(1, -1)\cos\nu_2t$. Le somme di coseni diventano prodotti:
$$ q_1 = A\cos\frac{(\nu_2 - \nu_1)t}{2}\cos\frac{(\nu_1 + \nu_2)t}{2} , \qquad q_2 = A\sin\frac{(\nu_2 - \nu_1)t}{2}\sin\frac{(\nu_1 + \nu_2)t}{2} . $$ {#eq:sosc-beats}
Per una molla debole $\nu_2 - \nu_1$ è piccolo. Quindi ogni pendolo oscilla con la pulsazione $\frac12(\nu_1 + \nu_2)$ e la sua ampiezza varia lentamente.
:::

Queste lente variazioni dell'ampiezza sono **battimenti**. Al tempo $\pi/(\nu_2 - \nu_1)$ il primo pendolo è quasi fermo e il secondo ha preso il suo moto. Dopo il tempo $2\pi/(\nu_2 - \nu_1)$, il periodo del battimento, il moto ritorna nel primo pendolo. Per $g/\ell = 1$ e $\eta = 0.1$ si ha $\nu_2 = \sqrt{1.2} = 1.095445$. Un'oscillazione richiede circa $6.00$ unità di tempo e un battimento richiede $65.83$. La @fig:sosc-beats mostra come si sposta l'energia.

::: figure fig:sosc-beats {fig=c8-sosc-beats width=0.95}
Due pendoli con una molla debole, $g/\ell = 1$ e $\eta = 0.1$. Solo il primo è spostato all'inizio, con $A = 1$. (a) L'angolo $q_1$ e il suo inviluppo lento. (b) Le energie $\frac12(q_i'^2 + q_i^2)$ dei due pendoli, senza l'energia della molla. Il periodo del battimento è $65.83$.
:::

L'energia si sposta tra i pendoli, ma non tra i modi. Ogni modo conserva la propria energia, come mostrato nella Sezione 4.3.

## Una catena di masse

Metti $n$ masse uguali $m$ su una retta tra due pareti. Molle di costante elastica $k$ uniscono le masse vicine, e collegano anche la prima e l'ultima massa alle pareti. Sia $q_j$ lo spostamento della massa $j$, e poni $q_0 = q_{n+1} = 0$. Allora
$$ U = \tfrac12k\sum_{j=0}^{n}(q_{j+1} - q_j)^2 , \qquad mq_j'' = k(q_{j-1} - 2q_j + q_{j+1}) . $$ {#eq:sosc-chain}

::: proposition prop:sosc-chain (La catena con estremità fisse)
Le pulsazioni proprie della catena sono
$$ \nu_j = 2\sqrt{\frac{k}{m}}\,\sin\frac{j\pi}{2(n + 1)} , \qquad j = 1, \dots, n , $$ {#eq:sosc-chain-frequencies}
e la forma del modo $j$ ha le componenti $\sin\frac{ij\pi}{n + 1}$, $i = 1, \dots, n$.
:::

::: lean prop:sosc-chain
:::

Lo dimostri nell'@exr:sosc-chain. Le forme sono onde sinusoidali lette nei punti delle masse. Tutte le pulsazioni sono inferiori a $2\sqrt{k/m}$. Per $j$ fisso e $n$ grande sono vicine a $\sqrt{k/m}\,j\pi/(n + 1)$, come per una corda.

::: example ex:sosc-chain-five (Cinque masse)
Per $n = 5$ e $k/m = 1$ gli angoli sono multipli di $\pi/12$, e $\nu_j = 2\sin(j\pi/12)$:

| $j$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| $\nu_j$ | $0.517638$ | $1$ | $1.414214$ | $1.732051$ | $1.931852$ |

Nel modo $2$ le componenti sono proporzionali a $1, 1, 0, -1, -1$, quindi la massa centrale è ferma. La @fig:sosc-chain mostra le pulsazioni per $5$ e per $20$ masse.
:::

::: figure fig:sosc-chain {fig=c8-sosc-chain width=0.85}
Le pulsazioni proprie della catena con estremità fisse per $k/m = 1$, calcolate con l'@alg:sosc-normal-modes (punti), in funzione di $j/(n + 1)$. Per $n = 5$ e $n = 20$ i punti stanno sulla curva $2\sin(\pi x/2)$ (linea).
:::

## Una molecola su una retta

::: example ex:sosc-co2 (Anidride carbonica)
Nella molecola di anidride carbonica i tre atomi stanno su una retta, con l'atomo di carbonio in mezzo. Consideriamo solo moti lungo la retta. Sia $m$ la massa degli atomi di ossigeno e $rm$ la massa dell'atomo di carbonio, con $r = \frac{12}{16}$ dai numeri di massa. Due molle uguali di costante elastica $k$ rappresentano i legami. Negli spostamenti $q_1, q_2, q_3$ e con $k/m = 1$,
$$ T_0 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & r & 0 \\ 0 & 0 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{pmatrix} . $$ {#eq:sosc-co2}
L'equazione $\det(U_0 - \lambda T_0) = 0$ è $\lambda(1 - \lambda)(r\lambda - r - 2) = 0$. Quindi $\lambda_1 = 0$, $\lambda_2 = 1$ e $\lambda_3 = 1 + \frac2r = \frac{11}{3}$. Le forme sono $(1, 1, 1)$, $(1, 0, -1)$ e $(1, -\frac2r, 1) = (1, -\frac83, 1)$. Il rapporto delle due pulsazioni è $\nu_3/\nu_2 = \sqrt{1 + 2 \cdot 16/12} = 1.914854$. La @fig:sosc-co2 mostra i modi.
:::

::: figure fig:sosc-co2 {fig=c8-sosc-co2 width=0.8}
I tre modi del modello dell'anidride carbonica su una retta, con il quadrato $\lambda$ della pulsazione per $k/m = 1$. I dischi grandi sono gli atomi di ossigeno e il disco piccolo è l'atomo di carbonio. Le frecce indicano le forme, tutte con la stessa normalizzazione $s \cdot T_0s = 1$. Il primo è il modo nullo.
:::

Il modo nullo nella @fig:sosc-co2 è il moto di tutta la molecola lungo la retta. Niente la riporta indietro, poiché $U$ dipende solo dalle differenze dei $q_i$. Negli altri due modi il centro di massa è fermo: $s \cdot T_0(1, 1, 1) = 0$ per l'@eq:sosc-orthogonal, e per $s = (u_1, u_2, u_3)$ questo significa $u_1 + ru_2 + u_3 = 0$. Il Capitolo 5 collega questi moti alle costanti del moto.

::: check chk:sosc-examples
1. Nel modo lento del pendolo doppio la asta inferiore si inclina più della superiore. Quanto dura un periodo in secondi se $\ell = 1$ m e $g = 9.81$ m/s$^2$?
2. Nell'@ex:sosc-beats parti con tutti e due i pendoli fermi allo stesso angolo $A$. Vedi battimenti?
3. Perché la catena con estremità fisse non ha un modo nullo?
:::
