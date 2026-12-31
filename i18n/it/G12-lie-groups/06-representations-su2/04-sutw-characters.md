---
title: Caratteri di SU(2)
source: content/G12-lie-groups/06-representations-su2/04-sutw-characters.md
source_hash: "fe94655e"
translator: agent
reviewed_by: ""
---

Per l'@eq:sutw-torus-action il carattere $\chi_m$ di $V_m$ sulla matrice diagonale $d(t) = \operatorname{diag}(e^{it}, e^{-it})$ è una somma geometrica:
$$ \chi_m(d(t)) = \sum_{j=0}^m e^{i(m - 2j)t} = \frac{\sin((m + 1)t)}{\sin t} , $$ {#eq:sutw-character}
dove la frazione richiede $\sin t \ne 0$. Per $t = 0$ il valore è $m + 1$, e per $t = \pi$ è $(-1)^m(m + 1)$. La matrice $d(t)$ è la rotazione di angolo $\theta = 2t$ (@fig:sutw-characters). Quindi il carattere di $V_{2l}$ in una rotazione di angolo $\theta$ è
$$ \chi_{2l} = \frac{\sin\big( (2l + 1)\theta/2 \big)}{\sin(\theta/2)} = 1 + 2\cos\theta + 2\cos 2\theta + \dots + 2\cos l\theta . $$ {#eq:sutw-character-so3}

::: figure fig:sutw-characters {fig=g12-sutw-characters width=0.95}
I caratteri $\chi_0, \dots, \chi_5$ su $d(t)$ per $0 \le t \le \pi$. Per $t = 0$ il valore è la dimensione $m + 1$, e $\chi_m$ ha $m$ zeri.
:::

::: example ex:sutw-dimension-seven (La rotazione di $90^\circ$)
Sullo spazio $V_6$ di dimensione $7$, la rotazione di angolo $\theta = 90^\circ$ corrisponde a $t = 45^\circ$. Il suo carattere è $1 + 2 \cdot 0 + 2 \cdot (-1) + 2 \cdot 0 = -1$.
:::

## L'integrale di una funzione di classe

::: theorem thm:sutw-integration (Integrazione delle funzioni di classe) {lean="none: the proof needs the Haar measure of SU(2) in coordinates, which this library has not stated yet"}
Ogni elemento di $SU(2)$ è coniugato a $d(t)$ per un unico $t \in [0, \pi]$. Sia $F$ una funzione di classe continua su $SU(2)$ e sia $f(t) = F(d(t))$. Allora
$$ \int_{SU(2)} F(g) \, dg = \frac2\pi \int_0^\pi f(t)\sin^2 t \, dt . $$ {#eq:sutw-integration}
:::

::: proof
Come quaternione unitario, un elemento di $SU(2)$ è $q = \cos t + \sin t\,\mathbf{n}$ con $t \in [0, \pi]$ e $\mathbf{n}$ un versore. Il coniugio per $SU(2)$ dà tutte le rotazioni di $\mathbf{n}$, quindi $q$ è coniugato a $\cos t + \sin t\,i$, che è $d(t)$. La traccia di $d(t)$ è $2\cos t$. Quindi valori diversi di $t \in [0, \pi]$ danno elementi non coniugati.

La misura di Haar è $\sigma/(2\pi^2)$ con la misura di superficie $\sigma$ di $S^3$ (@ex:lhaa-three-groups). I punti con parametro $t$ formano una sfera di raggio $\sin t$ e area $4\pi\sin^2 t$. Quindi rispetto a $dg$ il parametro $t$ ha densità $4\pi\sin^2 t/(2\pi^2) = \frac2\pi\sin^2 t$ su $[0, \pi]$ (@ex:lhaa-angle). Poiché $F(g) = f(t)$ dipende solo da $t$, questo dà l'@eq:sutw-integration.
:::

Per una funzione di classe su $SO(3)$ i parametri $t = \theta/2$ e $t = \pi - \theta/2$ danno lo stesso angolo $\theta$. Quindi l'@eq:sutw-integration diventa la densità $(1 - \cos\theta)/\pi$ dell'@eq:lhaa-angle.

## Ortonormalità e completezza

::: theorem thm:sutw-complete (I caratteri di $SU(2)$) {lean="none: the statement uses the characters of the representations V_m, which this library has not defined yet"}
1. $\displaystyle\int_{SU(2)} \chi_m\chi_n \, dg = 1$ se $m = n$, e vale $0$ se $m \ne n$.
2. Sia $F$ una funzione di classe continua su $SU(2)$ con $\displaystyle\int_{SU(2)} F\chi_m \, dg = 0$ per ogni $m \ge 0$. Allora $F = 0$.
:::

::: proof
Per l'@eq:sutw-character e l'@eq:sutw-integration
$$ \int_{SU(2)} F\chi_m \, dg = \frac2\pi \int_0^\pi f(t)\sin t \, \sin((m + 1)t) \, dt . $$ {#eq:sutw-sine-coefficient}
Per $F = \chi_n$ ottieni $\frac2\pi\int_0^\pi \sin((n + 1)t)\sin((m + 1)t) \, dt$, che vale $1$ se $m = n$ e $0$ altrimenti. Questo dimostra la parte 1.

Per la parte 2 definisci $f(t) = F(d(t))$ per ogni $t$ reale. È continua e ha periodo $2\pi$. Le matrici $d(t)$ e $d(-t)$ sono coniugate con $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, quindi $f$ è pari. Allora $h(t) = f(t)\sin t$ è dispari, e il suo integrale su un periodo moltiplicato per $\cos kt$ vale $0$ per ogni $k \ge 0$. L'integrale moltiplicato per $\sin kt$ è il doppio dell'integrale su $[0, \pi]$. Per l'@eq:sutw-sine-coefficient questo vale $0$ per ogni $k \ge 1$. Quindi $\int_{-\pi}^\pi h\,q \, dt = 0$ per ogni polinomio trigonometrico $q$. Per il @cor:sw-trigonometric esistono polinomi $q$ di questo tipo che convergono uniformemente a $\bar h$. Quindi $\int_{-\pi}^\pi |h|^2 dt = 0$ e $h = 0$. Quindi $f(t) = 0$ se $\sin t \ne 0$, e per continuità dappertutto. Ogni elemento è coniugato a un qualche $d(t)$, quindi $F = 0$.
:::

::: corollary cor:sutw-multiplicity (Il carattere determina la rappresentazione) {lean="none: the statement uses the characters of the representations V_m, which this library has not defined yet"}
Sia $V \cong \bigoplus_m a_mV_m$ una rappresentazione di dimensione finita di $SU(2)$. Allora
$$ a_m = \int_{SU(2)} \chi_V\chi_m \, dg , \qquad \int_{SU(2)} |\chi_V|^2 dg = \sum_m a_m^2 . $$ {#eq:sutw-multiplicity}
Quindi due rappresentazioni con lo stesso carattere sono isomorfe, e $V$ è irriducibile esattamente quando il secondo integrale vale $1$.
:::

::: proof
$\chi_V = \sum_m a_m\chi_m$, e i $\chi_m$ sono reali e ortonormali.
:::

Non serve nessun integrale per calcolare $a_m$. Scrivi $\chi_V(d(t)) = \sum_k n_ke^{ikt}$, dove $n_k$ è il numero di vettori indipendenti di peso $k$. In $V_m$ ognuno dei pesi $m, m - 2, \dots, -m$ compare una volta, quindi $n_m = a_m + a_{m+2} + \dots$ per $m \ge 0$, e
$$ a_m = n_m - n_{m+2} . $$ {#eq:sutw-count}
Questo è l'@eq:sltw-multiplicity nel linguaggio dei gruppi.

::: example ex:sutw-forms (Forme quadratiche e cubiche)
Lo spazio delle forme quadratiche su $\mathbb{R}^3$ a coefficienti complessi è $\operatorname{Sym}^2 V_2$, perché $V_2$ è lo spazio delle funzioni lineari. I prodotti di due vettori di peso con pesi $2, 0, -2$ hanno pesi $4, 2, 0, 0, -2, -4$. Quindi lo spazio è $V_4 \oplus V_0$, con $6 = 5 + 1$ come nella @prop:sutw-five. Per le forme cubiche i pesi $6, 4, 2, 0$ compaiono $1, 1, 2, 2$ volte. Quindi lo spazio è $V_6 \oplus V_2$, e $10 = 7 + 3$.
:::

::: check chk:sutw-characters
1. Calcola $\chi_4$ nelle rotazioni di angolo $90^\circ$, $120^\circ$ e $180^\circ$.
2. Una rappresentazione di $SU(2)$ ha carattere $4\cos^2 t$ su $d(t)$. Quale?
3. La funzione $F(g) = \operatorname{tr}(g^3)$ è il carattere di una rappresentazione di $SU(2)$?
:::
