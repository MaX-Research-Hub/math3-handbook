---
title: Connessioni
source: content/G8-riemannian-geometry/02-levi-civita-connection/02-lcc-connections.md
source_hash: "3aa2ec89"
translator: agent
reviewed_by: ""
---

Le due regole della Sezione 2.1 hanno senso per le sezioni di qualsiasi fibrato vettoriale.

Sia $\pi \colon E \to M$ un fibrato vettoriale di rango $r$ (@def:vbd-vector-bundle), e sia $\Gamma(E)$ lo spazio delle sue sezioni lisce. Ammettiamo anche i fibrati vettoriali complessi, le cui fibre sono spazi vettoriali complessi di dimensione $r$ e le cui banalizzazioni locali sono lineari complessi sulle fibre.

::: definition def:lcc-connection (Connessione)
Una **connessione su un fibrato vettoriale** $E \to M$ è un'applicazione $\nabla \colon \mathfrak{X}(M) \times \Gamma(E) \to \Gamma(E)$, scritta $(X, s) \mapsto \nabla_X s$, additiva sia in $X$ che in $s$ e che soddisfa per ogni funzione liscia $f$
$$ \nabla_{fX} s = f \, \nabla_X s , \qquad \nabla_X(fs) = (Xf) \, s + f \, \nabla_X s . $$ {#eq:lcc-connection}
La sezione $\nabla_X s$ è la derivata covariante di $s$ lungo $X$. Per un fibrato complesso, $\nabla_X$ è lineare su $\mathbb{C}$, e nella seconda regola $f$ può assumere valori complessi.
:::

::: example ex:lcc-trivial (Il fibrato banale)
Una sezione di $M \times \mathbb{R}^r$ è un vettore $s = (s^1, \dots, s^r)$ di funzioni. L'applicazione $\nabla_X s = Xs = (Xs^1, \dots, Xs^r)$ è una connessione, quella banale. Sia $A$ una matrice $r \times r$ di $1$-forme su $M$. Allora $\nabla_X s = Xs + A(X) s$ è pure una connessione, poiché il termine aggiuntivo è lineare rispetto alle funzioni sia in $X$ che in $s$.
:::

::: example ex:lcc-projection (Proiezione)
Sia $M$ una sottovarietà di $\mathbb{R}^N$. Un campo vettoriale $Y$ su $M$ è un'applicazione $M \to \mathbb{R}^N$ con $Y_p \in T_pM$. Poni $\nabla_X Y = (XY)^\top$, la proiezione ortogonale della derivata ordinaria allo spazio tangente. Poiché $fY$ è tangente, $(X(fY))^\top = (Xf) Y + f (XY)^\top$. Quindi $\nabla$ è una connessione su $TM$. Lo stesso vale per ogni sottofibrato di $M \times \mathbb{R}^N$, come il fibrato normale. La chiamiamo connessione per proiezione.
:::

## Una connessione è locale

::: lemma lem:lcc-local (Località)
Sia $\nabla$ una connessione su $E$, e sia $p \in M$. Il valore $(\nabla_X s)_p$ dipende solo dal vettore $X_p$ e dai valori di $s$ in un intorno di $p$, per piccolo che sia.
:::

::: proof
Per additività dobbiamo mostrare che $(\nabla_X s)_p = 0$ se $s = 0$ in un intorno di $p$, e anche se $X_p = 0$.

Sia $s = 0$ su un aperto $U \ni p$. Prendi una funzione liscia $f$ con $f(p) = 1$ e supporto in $U$. Allora $fs = 0$, quindi $0 = \nabla_X(fs)_p = (Xf)(p) \, s_p + f(p) (\nabla_X s)_p = (\nabla_X s)_p$.

Sia $X_p = 0$. Prendi una carta $(U, (x^i))$ in $p$ con $X = X^i \partial_i$ su $U$, e una funzione $\chi$ con $\chi(p) = 1$ e supporto in $U$. I campi $\chi \partial_i$ e le funzioni $\chi X^i$ sono definiti su tutta $M$ se li estendiamo per $0$. Ora $\chi^2 X = (\chi X^i)(\chi \partial_i)$, quindi $(\nabla_X s)_p = (\nabla_{\chi^2 X} s)_p = X^i(p) \, (\nabla_{\chi \partial_i} s)_p = 0$.
:::

Quindi $\nabla_v s \in E_p$ ha senso per un singolo vettore $v \in T_pM$ e per una sezione $s$ definita solo in un intorno di $p$. In particolare, una connessione su $E$ si restringe a ogni insieme aperto.

## Tutte le connessioni su un fibrato

La seconda metà della dimostrazione dà un fatto generale. Sia $A \colon \mathfrak{X}(M) \times \Gamma(E) \to \Gamma(E)$ lineare rispetto alle funzioni in tutti e due gli argomenti. Allora $A(X, s)_p$ dipende solo da $X_p$ e $s_p$. Quindi $A$ è una $1$-forma su $M$ a valori nel fibrato $\operatorname{End} E$, la cui fibra in $p$ è lo spazio delle applicazioni lineari $E_p \to E_p$. In breve, un'applicazione lineare rispetto alle funzioni è un tensore.

::: proposition prop:lcc-affine (Lo spazio delle connessioni)
1. Ogni fibrato vettoriale ha una connessione.
2. Se $\nabla$ e $\nabla'$ sono connessioni su $E$, allora $A = \nabla' - \nabla$ è una $1$-forma a valori in $\operatorname{End} E$. Viceversa, $\nabla + A$ è una connessione per ogni $A$ di questo tipo.
:::

::: proof
Per la parte 2, sottrai la seconda regola di $\nabla$ da quella di $\nabla'$. I termini $(Xf) s$ si cancellano, quindi $A(X, fs) = f A(X, s)$. Tutte e due sono lineari rispetto alle funzioni in $X$, quindi $A$ è un tensore. Il viceversa è lo stesso calcolo.

Per la parte 1, ricopri $M$ con aperti $U_\alpha$ sui quali $E$ ha un riferimento. Il riferimento dà una connessione banale $\nabla^\alpha$ su $E|_{U_\alpha}$, come nell'@ex:lcc-trivial. Sia $(\chi_\alpha)$ una partizione dell'unità subordinata al ricoprimento (@thm:pou-partition-exists), e poni $\nabla_X s = \sum_\alpha \chi_\alpha \nabla^\alpha_X s$. La regola del prodotto per $\nabla$ produce il termine $\sum_\alpha \chi_\alpha (Xf) s = (Xf) s$, perché $\sum_\alpha \chi_\alpha = 1$. Le altre regole valgono termine per termine.
:::

Quindi le connessioni su $E$ formano uno spazio affine privo di origine naturale. Le sue traslazioni sono le $1$-forme a valori in $\operatorname{End} E$.

## La matrice di una connessione

Siano $s_1, \dots, s_r$ un riferimento di $E$ su un insieme aperto $U$. Ogni $\nabla_X s_j$ è una combinazione degli $s_i$, con coefficienti lineari nelle funzioni su $X$. Esistono quindi delle $1$-forme $\omega^i_j$ su $U$ tali che
$$ \nabla_X s_j = \omega^i_j(X) \, s_i . $$ {#eq:lcc-connection-forms}
Le forme $\omega^i_j$ sono le **forme di connessione** di $\nabla$ nel riferimento, e $\omega = (\omega^i_j)$ è la loro matrice. L'indice superiore indica la riga, quindi la colonna $j$ contiene la derivata di $s_j$. Per una sezione $s = y^j s_j$ la regola del prodotto dà
$$ \nabla_X s = \big( X y^i + \omega^i_j(X) \, y^j \big) s_i , \qquad \text{in breve} \quad \nabla s = dy + \omega y $$ {#eq:lcc-local-formula}
per la colonna $y$ delle componenti. Sul fibrato tangente con il riferimento $\partial_1, \dots, \partial_n$ di una carta si scrive
$$ \nabla_{\partial_i} \partial_j = \Gamma^k_{ij} \, \partial_k , \qquad \omega^k_j = \Gamma^k_{ij} \, dx^i . $$ {#eq:lcc-gamma}
Le funzioni $\Gamma^k_{ij}$ sono i simboli di Christoffel di $\nabla$ nella carta. Il primo indice inferiore indica la direzione della derivata. Allora
$$ \nabla_X Y = \big( X Y^k + \Gamma^k_{ij} X^i Y^j \big) \partial_k . $$ {#eq:lcc-nabla-chart}

::: proposition prop:lcc-connection-matrix (Cambio di riferimento)
Siano $s'_j = a^i_j s_i$ un secondo riferimento su $U$, con una matrice invertibile $a$ di funzioni. Allora la matrice di $\nabla$ nel nuovo riferimento è
$$ \omega' = a^{-1} \, da + a^{-1} \omega \, a . $$ {#eq:lcc-change-of-frame}
:::

::: proof
Per la regola del prodotto $\nabla s'_j = da^i_j \, s_i + a^k_j \, \omega^i_k \, s_i = (da + \omega a)^i_j \, s_i$. Il vecchio riferimento è $s_i = (a^{-1})^l_i \, s'_l$. Quindi $\nabla s'_j = \big( a^{-1}(da + \omega a) \big)^l_j \, s'_l$, e la matrice tra parentesi è $\omega'$.
:::

Il termine $a^{-1} \, da$ è la correzione con derivate seconde dell'@eq:lcc-second-derivatives, dove $a$ è una matrice jacobiana.

::: example ex:lcc-polar (Coordinate polari nel piano)
Su $\mathbb{R}^2 \setminus \{0\}$ la connessione banale ha $\omega = 0$ nel riferimento $\partial_x, \partial_y$. I versori $e_1 = \partial_r$ e $e_2 = \frac{1}{r} \partial_\theta$ hanno componenti
$$ a = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix} , \qquad \omega' = a^{-1} \, da = \begin{pmatrix} 0 & -d\theta \\ d\theta & 0 \end{pmatrix} . $$
Quindi $\nabla e_1 = d\theta \, e_2$ e $\nabla e_2 = -d\theta \, e_1$.
:::

::: example ex:lcc-sphere-frame (La sfera)
Sulla sfera unitaria privata dei poli prendi $e_1 = \partial_\varphi$, che punta a sud, e $e_2 = \frac{1}{\sin\varphi} \partial_\theta$, che punta a est. La Sezione 2.1 ha calcolato la connessione per proiezione: lungo un parallelo $\nabla_{\partial_\theta} e_2 = -\cos\varphi \, e_1$. Allo stesso modo $\partial_\theta e_1 = \cos\varphi \, e_2$ in $\mathbb{R}^3$. Lungo un meridiano $e_2$ è costante, e la derivata di $e_1$ è normale alla sfera. Quindi
$$ \omega = \begin{pmatrix} 0 & -\cos\varphi \, d\theta \\ \cos\varphi \, d\theta & 0 \end{pmatrix} . $$ {#eq:lcc-sphere-forms}
:::

::: pitfall pit:lcc-not-tensor
i simboli di Christoffel non sono le componenti di un tensore. Per ogni punto $p$ esiste perfino un riferimento con $\omega_p = 0$: prendi $a$ con $a(p) = I$ e $da_p = -\omega_p$ nell'@eq:lcc-change-of-frame.
:::

::: check chk:lcc-connections
1. Sia $\nabla$ una connessione su $TM$ per una varietà riemanniana $M$. È $\nabla'_X Y = \nabla_X Y + \langle X, Y \rangle Z$ con un campo vettoriale fissato $Z$ una connessione? E $\nabla'_X Y = 2 \nabla_X Y$?
2. Un fibrato in rette ha una sezione mai nulla $s$ su $U$ con $\nabla s = \omega s$. Qual è la forma di connessione nel riferimento $e^h s$?
3. Calcola i simboli di Christoffel della connessione banale del piano nelle coordinate $(r, \theta)$ dell'@ex:lcc-polar.
:::
