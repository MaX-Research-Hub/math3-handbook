---
title: L'indice di una geodetica
source: content/G8-riemannian-geometry/07-second-variation/04-svar-index.md
source_hash: "dac0a5c1"
translator: agent
reviewed_by: ""
---

Dopo il primo punto coniugato una geodetica si può accorciare. In quanti modi indipendenti?

::: definition def:svar-index (Indice)
L'**indice di una geodetica** $\gamma \colon [0, b] \to M$ è la massima dimensione $i(\gamma)$ di un sottospazio di $\mathcal{V}$ su cui $I$ è definita negativa.
:::

Con tutti i campi lisci a tratti che sono $0$ agli estremi l'indice è lo stesso. Per l'@eq:svar-tangential $I(V, V) < 0$ implica $I(V^\perp, V^\perp) < 0$. Quindi $V \mapsto V^\perp$ è iniettiva su un sottospazio dove $I$ è definita negativa, e $I$ è definita negativa sull'immagine.

::: theorem thm:svar-morse-index (Teorema dell'indice di Morse)
Sia $\gamma \colon [0, b] \to M$ una geodetica di velocità unitaria. Per $0 < t \le b$ sia $m(t)$ la molteplicità di $\gamma(t)$ come punto coniugato di $\gamma(0)$ lungo $\gamma$, e $m(t) = 0$ se non è coniugato. Allora l'indice è finito, e
$$ i(\gamma) = \sum_{0 < t < b} m(t) . $$ {#eq:svar-morse}
:::

Per il @thm:jac-conjugate-critical la somma ha un numero finito di termini diversi da $0$. L'estremo $t = b$ non conta.

## Campi di Jacobi a tratti

Il primo passo sostituisce $\mathcal{V}$ con uno spazio di dimensione finita.

*Pezzi corti.* Esiste un $\eta > 0$ tale che per $0 < |\tau - \sigma| < \eta$ i punti $\gamma(\sigma)$ e $\gamma(\tau)$ non sono coniugati lungo il pezzo di $\gamma$ tra i due. Per vederlo, ricopri l'insieme compatto $\gamma([0, b])$ con un numero finito di insiemi $W$ del @lem:rgeo-uniformly-normal. Per $\eta$ sufficientemente piccolo ogni pezzo di questo tipo ha tutti e due gli estremi in un unico $W$ ed è più corto del suo raggio. Quindi $\exp_{\gamma(\sigma)}$ è un diffeomorfismo vicino al vettore di $\gamma(\tau)$, e si applica il @thm:jac-conjugate-critical. Chiamiamo una partizione *fine* se le sue parti sono più corte di $\eta$.

Sia $0 = \tau_0 < \tau_1 < \dots < \tau_k = b$ una partizione sufficientemente fine, e sia $\mathcal{T}$ lo spazio dei campi $X \in \mathcal{V}$ che sono campi di Jacobi su ogni tratto $[\tau_{i-1}, \tau_i]$. Sia $\mathcal{T}'$ lo spazio dei campi $Y \in \mathcal{V}$ con $Y(\tau_i) = 0$ per ogni $i$. Per l'@exr:jac-boundary-values i valori $X(\tau_1), \dots, X(\tau_{k-1})$ determinano un campo $X \in \mathcal{T}$, e tutti i valori in $\gamma'(\tau_i)^\perp$ si realizzano. Quindi $\mathcal{T}$ ha dimensione finita $(k - 1)(n - 1)$.

::: lemma lem:svar-broken (Riduzione ai campi di Jacobi a tratti)
$\mathcal{V} = \mathcal{T} \oplus \mathcal{T}'$, $I(X, Y) = 0$ per $X \in \mathcal{T}$ e $Y \in \mathcal{T}'$, e $I$ è definita positiva su $\mathcal{T}'$. Quindi $I$ ha lo stesso indice su $\mathcal{T}$ che su $\mathcal{V}$, e lo stesso nucleo.
:::

::: proof
Per $V \in \mathcal{V}$ sia $X \in \mathcal{T}$ il campo con valori $V(\tau_i)$. Allora $V = X + (V - X)$ con $V - X \in \mathcal{T}'$. Un campo che sta in tutti e due gli spazi è un campo di Jacobi su ogni tratto con valori $0$ agli estremi, quindi è $0$. Nell'@eq:svar-parts per $I(X, Y)$ tutti i termini si annullano. Per $Y \in \mathcal{T}'$ l'ultima affermazione del @lem:svar-index-lemma vale su ogni tratto, quindi $I(Y, Y) > 0$ se $Y \ne 0$.

Sia $I$ definita negativa su un sottospazio $N \subseteq \mathcal{V}$. Per $V = X + Y \in N$, $V \ne 0$, vale $I(X, X) = I(V, V) - I(Y, Y) < 0$. Quindi la proiezione di $N$ su $\mathcal{T}$ è iniettiva, e $I$ è definita negativa sulla sua immagine. Quindi l'indice su $\mathcal{T}$ non è minore dell'indice su $\mathcal{V}$. Non è maggiore, poiché $\mathcal{T} \subseteq \mathcal{V}$. Se $X \in \mathcal{T}$ sta nel nucleo di $I$ su $\mathcal{T}$, allora $I(X, V) = 0$ per ogni $V \in \mathcal{V}$. Viceversa, i campi nel nucleo su $\mathcal{V}$ sono campi di Jacobi (@lem:svar-null), quindi stanno in $\mathcal{T}$.
:::

Quindi l'indice è finito. La sua definizione non usa alcuna partizione, quindi ogni partizione sufficientemente fine dà lo stesso numero.

## L'indice come funzione dell'estremo

::: proof (Dimostrazione del @thm:svar-morse-index)
*Piano: sia $i(t)$ l'indice di $\gamma$ su $[0, t]$. È $0$ per $t$ piccolo. Mostriamo che non cambia a sinistra di un istante $t_*$, e cresce di $m(t_*)$ subito dopo $t_*$.*

Per $t < \eta$ il lemma dell'indice dà $i(t) = 0$. Se $t < t'$, un campo su $[0, t]$ che è $0$ agli estremi si può prolungare a $0$ su $[0, t']$, con lo stesso valore di $I$. Quindi $i(t) \le i(t')$.

*Una famiglia di forme quadratiche.* Fissa $t_* \in (0, b]$. Scegli $0 = \tau_0 < \dots < \tau_j < t_*$ con $j \ge 1$ tali che $\tau_0, \dots, \tau_j, t$ sia una partizione sufficientemente fine di $[0, t]$ per ogni $t \in (0, b]$ vicino a $t_*$. Sia $F = \gamma'(\tau_1)^\perp \oplus \dots \oplus \gamma'(\tau_j)^\perp$. Per $x = (x_1, \dots, x_j) \in F$ e $t$ vicino a $t_*$ sia $X_t$ il campo di Jacobi a tratti su $[0, t]$ con $X_t(\tau_i) = x_i$ e $X_t(t) = 0$, e sia $Q_t(x) = I(X_t, X_t)$. Per il @lem:svar-broken e il @lem:svar-null la forma quadratica $Q_t$ su $F$ ha indice $i(t)$, e il suo nucleo ha dimensione $m(t)$. Per l'@eq:svar-parts
$$ Q_t(x) = -\sum_{i=1}^{j} \langle \Delta X_t'(\tau_i), x_i \rangle . $$ {#eq:svar-form-family}
Solo l'ultimo tratto di $X_t$ dipende da $t$. Siano $C$ e $S$ le soluzioni matriciali di $Y'' + rY = 0$ con $C(\tau_j) = 1$, $C'(\tau_j) = 0$, $S(\tau_j) = 0$, $S'(\tau_j) = 1$. La matrice $S(t)$ è invertibile, e l'ultimo tratto inizia con la derivata $-S(t)^{-1} C(t) x_j$. Quindi $Q_t$ dipende continuamente da $t$.

Per la legge d'inerzia di Sylvester (@thm:form-sylvester) $F = N \oplus N_0 \oplus P$, dove $Q_{t_*}$ è definita negativa su $N$ e definita positiva su $P$, $N_0$ è il suo nucleo, e i tre spazi sono ortogonali rispetto a $Q_{t_*}$. Qui $\dim N = i(t_*)$ e $\dim N_0 = m(t_*)$.

*A sinistra.* La sfera unitaria di $N$ è compatta, quindi $Q_t$ è definita negativa su $N$ per $t$ vicino a $t_*$. Quindi $i(t) \ge i(t_*)$. Per $t < t_*$ vale anche $i(t) \le i(t_*)$. Quindi $i(t) = i(t_*)$ per $t < t_*$ vicino a $t_*$.

*A destra, maggiorazione.* Per $t$ vicino a $t_*$ la forma $Q_t$ è definita positiva su $P$. Un sottospazio su cui è definita negativa incontra $P$ solo in $0$. Quindi $i(t) \le \dim F - \dim P = i(t_*) + m(t_*)$.

*A destra, minorazione.* Sia $t > t_*$ vicino a $t_*$, e sia $x \in N \oplus N_0$, $x \ne 0$. Mostriamo che $Q_t(x) < 0$. Prolunghiamo $X_{t_*}$ a $0$ in un campo $Y$ su $[0, t]$. Allora $I(Y, Y) = Q_{t_*}(x) \le 0$, e $Y = X_t$ su $[0, \tau_j]$. Su $[\tau_j, t]$ tutti e due i campi hanno gli stessi valori agli estremi, e $X_t$ è un campo di Jacobi. Quindi $Q_t(x) \le I(Y, Y) = Q_{t_*}(x) \le 0$ per il lemma dell'indice. Supponi che tutte e due le disuguaglianze siano uguaglianze. Allora $x \in N_0$, e $Y = X_t$ è un campo di Jacobi su $[\tau_j, t]$. È $0$ su $[t_*, t]$, quindi è $0$ su $[\tau_j, t]$. Allora $X_{t_*}$, che è un campo di Jacobi su $[0, t_*]$ perché $x \in N_0$, è $0$ su $[\tau_j, t_*]$ e quindi ovunque. Questo contraddice $x \ne 0$. Quindi $Q_t$ è definita negativa su $N \oplus N_0$, e $i(t) \ge i(t_*) + m(t_*)$.

Quindi $i(t) = i(t_*) + m(t_*)$ per $t > t_*$ vicino a $t_*$. Quindi $i$ è una funzione a gradini, continua a sinistra, che salta di $m(t_*)$ subito dopo ogni istante coniugato $t_*$. La somma dei salti prima di $b$ è l'@eq:svar-morse.
:::

## La sfera

::: example ex:svar-sphere-index (L'indice su una sfera)
Su $S^n$, $n \ge 2$, i punti coniugati lungo una geodetica di velocità unitaria sono agli istanti $j\pi$, ognuno con molteplicità $n - 1$ (@ex:jac-sphere). Quindi una geodetica di lunghezza $L$ ha indice $(n - 1) \cdot \#\{j \ge 1 : j\pi < L\}$. Possiamo verificarlo senza il teorema. Per un campo unitario parallelo $E \perp \gamma'$ e $j \ge 1$ il campo $V_j = \sin\frac{j\pi t}{L} E$ ha
$$ I(V_j, V_j) = \lambda_j \int_0^L |V_j|^2 \, dt , \qquad \lambda_j = \frac{j^2 \pi^2}{L^2} - 1 . $$ {#eq:svar-eigenvalues}
I campi $V_j$, per ogni $j$ e per $n - 1$ campi $E$ ortonormali, sono ortogonali rispetto a $I$. Per le serie di Fourier ogni $V \in \mathcal{V}$ è una somma $\sum a_j V_j$, e $V'$ è la somma dei $a_j V_j'$ in media. Quindi $I(V, V) = \sum a_j^2 I(V_j, V_j)$, e l'indice è il numero dei $\lambda_j$ negativi, ognuno contato $n - 1$ volte (@fig:svar-index). Su $S^3$ vale $0$, $2$, $4$ e $6$ per $L = 3$, $4$, $7$ e $10$.
:::

::: figure fig:svar-index {fig=g8-svar-index width=1.0}
(a) I numeri $\lambda_1, \lambda_2, \lambda_3$ dell'@eq:svar-eigenvalues come funzioni della lunghezza $L$. Il numero $\lambda_j$ è $0$ per $L = j\pi$. (b) L'indice di una geodetica di lunghezza $L$ su $S^3$. Salta di $2$ a ogni multiplo di $\pi$, e per $L = j\pi$ ha ancora il valore inferiore.
:::

Quindi l'indice è positivo esattamente quando esiste un punto coniugato all'interno. Se non ce ne sono, ma $\gamma(b)$ è coniugato a $\gamma(0)$, allora $I(V, V) = 0$ per qualche $V \ne 0$ in $\mathcal{V}$, e la variazione seconda non decide.

::: check chk:svar-index
1. Qual è l'indice di una geodetica di lunghezza $10$ in $\mathbb{R}^n$, e in $S^2 \times \mathbb{R}$ lungo una circonferenza massima del primo fattore?
2. Una geodetica di lunghezza esattamente $2\pi$ su $S^4$: quali sono il suo indice e la dimensione del nucleo di $I$?
3. Dove nella dimostrazione del teorema dell'indice si usa che la molteplicità all'estremo $b$ non conta?
:::
