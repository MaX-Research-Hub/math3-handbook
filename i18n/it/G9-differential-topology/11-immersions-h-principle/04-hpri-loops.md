---
title: Lacci con una media assegnata
source: content/G9-differential-topology/11-immersions-h-principle/04-hpri-loops.md
source_hash: "b449b956"
translator: agent
reviewed_by: ""
---

Supponi che una derivata debba restare in un insieme $\Omega$ e che in media debba sembrare un vettore $g$ fuori da $\Omega$. Allora ci serve un laccio in $\Omega$ con media $g$. Quando esiste un laccio così e può dipendere in modo liscio dai parametri?

## La media di un laccio

Un *laccio* in $\mathbb{R}^n$ è una funzione continua $\gamma \colon \mathbb{R} \to \mathbb{R}^n$ con $\gamma(s + 1) = \gamma(s)$. Parte da $\gamma(0)$ e la sua *media* è $\overline{\gamma} = \int_0^1 \gamma(s) \, ds$. Per un insieme $S \subseteq \mathbb{R}^n$ scriviamo $\operatorname{conv} S$ per il suo inviluppo convesso.

La media di un laccio in un aperto $\Omega$ sta in $\operatorname{conv} \Omega$. Altrimenti un iperpiano la separa dall'insieme convesso aperto $\operatorname{conv} \Omega$. Esiste quindi una funzione lineare $\ell$ con $\ell(\overline{\gamma}) \geq \ell(w)$ per ogni $w \in \operatorname{conv} \Omega$, e la disuguaglianza è stretta perché l'insieme è aperto. Allora l'integrale di $\ell(\overline{\gamma}) - \ell(\gamma(s)) > 0$ su $[0, 1]$ è positivo, ma vale $0$. Un laccio resta inoltre in una sola componente di $\Omega$. Il risultato di questa sezione è che non esiste altra condizione.

::: example ex:hpri-line-complement (Attorno a una retta)
Sia $\Omega \subset \mathbb{R}^3$ il complementare del terzo asse. Il laccio
$$ \gamma(s) = (\cos 2\pi s, \ \sin 2\pi s, \ 5 \cos 2\pi s) $$
sta in $\Omega$, perché le prime due coordinate sono sulla circonferenza unitaria. Parte da $(1, 0, 5)$ e la sua media è $\mathbf{0}$, un punto dell'asse. L'inviluppo convesso di $\Omega$ è $\mathbb{R}^3$. Per il lemma qui sotto ogni punto di $\mathbb{R}^3$ è la media di un laccio in $\Omega$ che parte da $(1, 0, 5)$.

Il complementare di un piano in $\mathbb{R}^3$ è diverso. Ha due componenti, e ognuna è convessa. Quindi nessun laccio al suo interno ha la media sul piano. La @fig:hpri-loop mostra un insieme del piano con dei buchi.
:::

::: figure fig:hpri-loop {fig=g9-hpri-loop width=0.95}
Un insieme $\Omega$ del piano con due buchi e un punto $g$ in uno dei buchi. (a) Un cammino da $b$ per tre punti di $\Omega$ il cui triangolo contiene $g$ nel suo interno. Il laccio percorre il cammino e poi torna indietro. (b) Cambiamo la velocità del laccio: le parti spesse sono lente. Ora la media del laccio è $g$.
:::

La figura mostra il programma. Prima troviamo un laccio che avvolge $g$. Poi ne cambiamo la velocità: se il laccio passa più tempo vicino a un punto, la media si sposta verso quel punto. Un laccio $\gamma$ *avvolge* $g$ se $g$ sta nell'interno di $\operatorname{conv} \gamma(\mathbb{R})$. Se un laccio contiene come parte un laccio che avvolge $g$, allora anche lui avvolge $g$. Ecco perché si possono incollare lacci relativi a parametri diversi.

::: example ex:hpri-slow (Cambiare la velocità)
Il laccio $\gamma(s) = e^{2\pi i s}$ avvolge ogni $g$ nel disco aperto unitario. Sia $0 \leq a < 1$ e $\varphi(s) = 1 + a \cos 2\pi s$. Questa è una densità positiva su $[0, 1]$ con integrale $1$, e
$$ \int_0^1 \gamma \varphi \, ds = \int_0^1 (\cos 2\pi s + i \sin 2\pi s)(1 + a \cos 2\pi s) \, ds = \frac{a}{2} . $$
Sia $F(s) = \int_0^s \varphi$. Il laccio $\gamma \circ F^{-1}$ percorre gli stessi punti, e la sostituzione $s = F(\sigma)$ mostra che la sua media è $a/2$. Con altre densità si raggiungono tutti gli altri punti del disco.
:::

## Il lemma

Per $\Omega \subseteq X \times \mathbb{R}^n$ e $x \in X$ sia $\Omega_x = \{w : (x, w) \in \Omega\}$ la *fetta* in $x$.

::: lemma lem:hpri-loop (Lacci con una media assegnata) {lean="none: Mathlib has convex hulls and integrals over an interval, but no lemma on families of loops; the Lean project on the sphere eversion has one outside of Mathlib"}
Sia $X$ una varietà senza bordo e sia $\Omega \subseteq X \times \mathbb{R}^n$ aperto. Siano $b, g \colon X \to \mathbb{R}^n$ funzioni lisce. Per ogni $x \in X$ sia $b(x) \in \Omega_x$, e sia $g(x) \in \operatorname{conv} \Omega_x^b$, dove $\Omega_x^b$ è la componente di $\Omega_x$ che contiene $b(x)$. Sia $C \subseteq X$ chiuso con $g = b$ in un intorno di $C$.

Allora esiste una funzione liscia $\gamma \colon X \times \mathbb{R} \to \mathbb{R}^n$, che scriviamo $\gamma_x(s)$, tale che per ogni $x$

1. $\gamma_x$ è un laccio in $\Omega_x^b$ con $\gamma_x(0) = b(x)$ e $\overline{\gamma_x} = g(x)$;
2. $\gamma_x$ è costante, e vale $b(x)$, per ogni $x$ in un intorno di $C$.
:::

::: proof
*Piano.* Costruiamo un laccio che avvolge $g(x)$ vicino a ogni punto (Passo 1). Un incollaggio dà un'unica famiglia su $X$ (Passo 2). Una variazione di velocità corregge la media (Passo 3). Vicino a $C$ i lacci sono piccoli, e alla fine li contraiamo (Passo 4).

*Preparazione vicino a $C$.* Sia $V$ un intorno aperto di $C$ con $g = b$ su $V$. Scegli un intorno chiuso $C' \subseteq V$ di $C$.

*Passo 1, vicino a un punto.* Sia $x_0 \in X$. Costruiamo un intorno aperto $U$ di $x_0$ e una funzione liscia $\Gamma \colon U \times [0, 1] \times \mathbb{R} \to \mathbb{R}^n$ tale che $\Gamma_x^\tau = \Gamma(x, \tau, \cdot)$ sia un laccio in $\Omega_x^b$, uguale a $b(x)$ vicino a $\mathbb{Z}$. Il laccio $\Gamma_x^0$ è costante, e $\Gamma_x^1$ avvolge $g(x)$.

Poiché $\Omega_{x_0}^b$ è aperto, il suo inviluppo convesso è aperta. Quindi contiene un piccolo cubo con centro $g(x_0)$. Ogni vertice del cubo è una combinazione convessa di un numero finito di punti di $\Omega_{x_0}^b$. Siano $q_1, \dots, q_r$ tutti questi punti. Allora $g(x_0)$ sta nell'interno di $\operatorname{conv}\{q_1, \dots, q_r\}$. L'insieme $\Omega_{x_0}^b$ è aperto e connesso, quindi una poligonale al suo interno porta da $b(x_0)$ a $q_1, \dots, q_r$. Se si rallenta in modo liscio a ogni vertice, con il passo $h$ dell'@eq:pou-step, la poligonale diventa un cammino liscio $\kappa \colon [0, 1] \to \Omega_{x_0}^b$. Sia $\beta \colon \mathbb{R} \to [0, 1]$ liscia, di periodo $1$, uguale a $0$ vicino a $\mathbb{Z}$, con $\beta(1/2) = 1$. Poni
$$ \Gamma_x^\tau(s) = \kappa(\tau \beta(s)) + b(x) - b(x_0) . $$ {#eq:hpri-there-and-back}
Per $x = x_0$ e $\tau = 1$ questo laccio percorre $\kappa$ e poi torna indietro. L'insieme dei valori $\kappa(\tau\beta(s))$ è compatto, e $\Omega$ è aperto. Quindi per $x$ in un piccolo intorno $U$ tutti i valori di $\Gamma_x^\tau$ stanno in $\Omega_x$. Stanno in $\Omega_x^b$, perché diminuendo $\tau$ fino a $0$ si collegano a $b(x)$. Il laccio $\Gamma_x^1$ passa per i punti $q_i + b(x) - b(x_0)$, e $g(x)$ sta nell'interno del loro inviluppo convesso per $x$ vicino a $x_0$.

Scegli $U$ come segue. Se $x_0 \notin V$, sia $U \cap C' = \varnothing$. Se $x_0 \in V$, sia $U \subseteq V$. In questo caso $g(x_0) = b(x_0)$, e prendiamo $\kappa$ dentro una piccola palla intorno a $b(x_0)$. Per un $U$ piccolo tutti i lacci $\Gamma_x^\tau$ stanno così in una palla con centro $b(x)$ contenuta in $\Omega_x$. Chiamiamo questi lacci *piccoli*.

*Passo 2, un'unica famiglia su $X$.* Gli intorni $U$ del Passo 1 ricoprono $X$. Sia $(\psi_i)$ una [[smooth-partition-of-unity|partizione dell'unità]] liscio subordinata a questo ricoprimento. I supporti sono localmente finiti, quindi solo una quantità numerabile di $\psi_i$ non è $0$, e li numeriamo con $i = 1, 2, \dots$. Gli insiemi $W_i = \{x : \psi_i(x) = \max_j \psi_j(x)\}$ sono chiusi, ricoprono $X$, e $\psi_i > 0$ su $W_i$. Per la @prop:pou-cutoff esistono funzioni lisce $\chi_i \colon X \to [0, 1]$ con $\chi_i = 1$ su $W_i$ e supporto nell'insieme aperto $\{\psi_i > 0\} \subseteq U_i$. Anche i supporti sono localmente finiti. Siano $\Gamma_{i,x}^\tau$ i lacci sopra $U_i$. Poni $\gamma_x(0) = b(x)$ e
$$ \gamma_x(s) = \Gamma_{i,x}^{\chi_i(x)}(2^i s - 1) \qquad \text{per } 2^{-i} \leq s \leq 2^{1 - i} \text{ e } x \in U_i , $$ {#eq:hpri-concatenation}
e $\gamma_x(s) = b(x)$ per questi $s$ se $x \notin U_i$. Così il laccio $\gamma_x$ prima attende e poi percorre infiniti lacci, dei quali solo un numero finito non è costante. Si prolunga con periodo $1$. Tutti i pezzi valgono $b(x)$ vicino ai loro estremi. In un intorno di un punto di $X$ solo un numero finito di $\chi_i$ non è $0$, quindi lì $\gamma_x(s) = b(x)$ per $0 \leq s \leq \varepsilon$. Quindi $\gamma$ è liscia. Se $x \in W_i$, allora $\chi_i(x) = 1$, e $\gamma_x$ contiene il laccio $\Gamma_{i,x}^1$. Quindi $\gamma_x$ avvolge $g(x)$.

*Passo 3, la media giusta.* Cerchiamo una funzione liscia $\varphi \colon X \times \mathbb{R} \to (0, \infty)$ con periodo $1$ in $s$ tale che
$$ \int_0^1 \varphi_x(s) \, ds = 1 \quad \text{e} \quad \int_0^1 \gamma_x(s) \varphi_x(s) \, ds = g(x) \qquad \text{per ogni } x . $$ {#eq:hpri-density}
Supponi che esista. Sia $F_x(s) = \int_0^s \varphi_x$. Allora $(x, s) \mapsto (x, F_x(s))$ è un diffeomorfismo di $X \times \mathbb{R}$, con $F_x(s + 1) = F_x(s) + 1$ e $F_x(0) = 0$. Sostituisci $\gamma_x$ con $\gamma_x \circ F_x^{-1}$. Questo è un laccio con gli stessi punti e lo stesso punto iniziale, e la sua media è $\int_0^1 \gamma_x \varphi_x = g(x)$.

*La densità vicino a un punto $x_0$.* Come nel Passo 1 esistono un numero finito di istanti $s_1, \dots, s_r$ tali che $g(x_0)$ sta nell'interno dell'inviluppo convesso dei punti $\gamma_{x_0}(s_i)$. Per ogni $i$ prendi una densità liscia $\varphi_i > 0$, di periodo $1$ e con $\int_0^1 \varphi_i = 1$, che ha quasi tutta la sua massa vicino a $s_i$. Sia $z_i(x) = \int_0^1 \gamma_x \varphi_i$. Se le masse sono abbastanza concentrate, $g(x_0)$ resta nell'interno di $\operatorname{conv}\{z_1(x_0), \dots, z_r(x_0)\}$. Ci servono funzioni lisce $\lambda_i > 0$ vicino a $x_0$ con $\sum \lambda_i = 1$ e $\sum \lambda_i z_i = g$. Allora $\varphi_x = \sum \lambda_i(x) \varphi_i$ ha le proprietà dell'@eq:hpri-density.

In $x_0$ questi numeri esistono. Sia $e$ la media dei $z_i(x_0)$. Per $\varepsilon > 0$ piccolo il punto $g(x_0) + \varepsilon (g(x_0) - e)$ sta ancora nell'inviluppo convesso. Quindi $g(x_0)$ è $\frac{1}{1 + \varepsilon}$ volte questo punto più $\frac{\varepsilon}{1 + \varepsilon} e$, e tutti i pesi $\lambda_i^0$ di questa combinazione sono positivi. Ora sia $L(x)$ la matrice con le $r$ colonne $(z_i(x), 1) \in \mathbb{R}^{n+1}$. I punti $z_i(x_0)$ non stanno su un iperpiano, quindi $L(x_0)$ ha rango $n + 1$, e $L(x)L(x)^{\mathsf{T}}$ è invertibile per $x$ vicino a $x_0$. Il vettore
$$ \lambda(x) = \lambda^0 + L(x)^{\mathsf{T}} \bigl( L(x) L(x)^{\mathsf{T}} \bigr)^{-1} \Bigl( \bigl( g(x), 1 \bigr) - L(x) \lambda^0 \Bigr) $$ {#eq:hpri-weights}
è liscio in $x$, risolve $L(x)\lambda(x) = (g(x), 1)$, e $\lambda(x_0) = \lambda^0$. Quindi le sue componenti sono positive vicino a $x_0$.

*La densità su $X$.* Le condizioni dell'@eq:hpri-density e $\varphi_x > 0$ sono convesse: se due densità le soddisfano in $x$, ogni loro combinazione convessa le soddisfa. Quindi incolliamo le densità locali con una partizione dell'unità liscia su $X$.

*Passo 4, vicino a $C$.* Gli intorni $U_i$ che incontrano $C'$ stanno in $V$. Quindi per $x \in C'$ tutti i pezzi di $\gamma_x$ sono lacci piccoli, e ogni punto di $\gamma_x$ sta in una palla con centro $b(x)$ contenuta in $\Omega_x$. Sia $\theta \colon X \to [0, 1]$ liscia, uguale a $1$ vicino a $C$ e con supporto nell'interno di $C'$. Sostituisci $\gamma_x$ con $b(x) + (1 - \theta(x)) (\gamma_x - b(x))$. Per $x \notin C'$ non cambia niente. Per $x \in C'$ il nuovo laccio resta nelle palle, quindi in $\Omega_x^b$. La sua media è $b(x) + (1 - \theta(x))(g(x) - b(x)) = b(x) = g(x)$. Vicino a $C$ è costante.
:::

Osserva il ruolo delle condizioni convesse. Nel Passo 2 non avremmo potuto prendere combinazioni convesse di lacci, perché $\Omega_x$ non è convesso. Quindi abbiamo messo i lacci uno dopo l'altro. Nel Passo 3 i lacci sono fissi e varia solo la velocità, e lì le medie sono ammesse.

::: check chk:hpri-loops
1. Esiste un laccio in $\Omega = \mathbb{C} \setminus \{0\}$ che parte da $1$ e ha media $10$? Danne uno.
2. Sia $\Omega = \{w \in \mathbb{R}^2 : |w| > 1\}$. Quali punti sono medie di lacci in $\Omega$?
3. Nel Passo 2, perché il laccio dell'@eq:hpri-concatenation usa i numeri $\chi_i(x)$ e non solo i lacci $\Gamma_{i,x}^1$?
:::
