---
title: Stati stazionari
source: content/N9-partial-differential-equations/03-laplace-equation/01-plp-opening.md
source_hash: "1bd6ac89"
translator: agent
reviewed_by: ""
---

## Dall'equazione del calore all'equazione di Laplace

La temperatura $u$ di un corpo soddisfa l'equazione del calore $u_t = k \Delta u$. Quando non dipende più dal tempo, $u_t = 0$ e quindi
$$ \Delta u = \sum_{j=1}^n \frac{\partial^2 u}{\partial x_j^2} = 0 . $$ {#eq:plp-laplace}
Una funzione reale $u$ di classe $C^2$ su $U$ con $\Delta u = 0$ è una [[harmonic-function|funzione armonica]] su $U$. Con una sorgente di calore all'interno del corpo, l'equazione stazionaria è $-\Delta u = f$. La stessa equazione vale per il potenziale elettrico di cariche e per l'altezza di una membrana con piccola pendenza.

Una temperatura stazionaria può avere un punto caldo, cioè un punto interno più caldo di tutti i punti vicini? Il calore si allontanerebbe dal punto, che si raffredderebbe. Quindi lo stato non sarebbe stazionario. In questo capitolo trasformiamo il ragionamento in dimostrazioni.

In un massimo interno di $U$ ogni derivata seconda $u_{x_j x_j}$ è al più $0$. Se $\Delta u > 0$, non esiste un massimo locale (@prop:hder-no-interior-max). Per $\Delta u = 0$ questo ragionamento fallisce per poco: tutte le derivate seconde possono essere $0$ nel punto. La proprietà del valor medio della @sec:plp-mean-values colma la lacuna.

## Polinomi armonici

Ogni funzione affine è armonica. Nel piano la parte reale e la parte immaginaria di $(x + iy)^k$ sono armoniche. In $\mathbb{R}^3$ ce ne sono di più.

::: example ex:plp-degree-two (Polinomi armonici di grado $2$ nello spazio)
Sia $p = a x^2 + b y^2 + c z^2 + d xy + e yz + f zx$. Allora $\Delta p = 2(a + b + c)$. Quindi $p$ è armonico se e solo se $a + b + c = 0$. Lo spazio di questi polinomi ha dimensione $6 - 1 = 5$, e una base è
$$ x^2 - y^2 , \quad 2z^2 - x^2 - y^2 , \quad xy , \quad yz , \quad zx . $$
Per esempio, $x^2 + y^2 + z^2$ non è armonico: il suo laplaciano è $6$.
:::

Un polinomio $p$ è omogeneo di grado $k$ se $p(tx) = t^k p(x)$. I valori di un polinomio di questo tipo sulla sfera unitaria lo determinano. La @fig:plp-polynomials mostra dove tre polinomi armonici si annullano sulla sfera. Su ogni sfera assumono entrambi i segni, e la media sulla sfera è $0$. Questo è il primo caso della proprietà del valor medio.

::: figure fig:plp-polynomials {fig=n9-plp-polynomials width=0.95}
Gli insiemi degli zeri di tre polinomi armonici sulla sfera unitaria. (a) $x^2 - y^2$: due circonferenze massime per i poli. (b) $2z^2 - x^2 - y^2$: due paralleli. (c) $xyz$: tre circonferenze massime. Le linee sul retro della sfera sono tratteggiate.
:::

## Funzioni armoniche radiali

Quali funzioni armoniche dipendono solo dalla distanza dall'origine? Sia $u(x) = \varphi(r)$ con $r = |x|$ e $\varphi$ di classe $C^2$. Da $r^2 = \sum x_j^2$ ottieni $\partial r/\partial x_j = x_j/r$, e due applicazioni della regola della catena danno
$$ \Delta u = \varphi''(r) + \frac{n - 1}{r} \, \varphi'(r) , \qquad r > 0 . $$ {#eq:plp-radial-laplacian}

::: proposition prop:plp-radial (Funzioni armoniche radiali) {lean="none: Mathlib has no Laplacian of a radial function in R^n in terms of r"}
Sia $0 \le a < b \le \infty$ e sia $\varphi$ di classe $C^2$ su $(a, b)$. La funzione $u(x) = \varphi(|x|)$ è armonica nel guscio $a < |x| < b$ se e solo se esistono costanti $A$ e $B$ tali che
$$ \varphi(r) = A \log r + B \ \ (n = 2) , \qquad \varphi(r) = A r^{2 - n} + B \ \ (n \ge 3) . $$ {#eq:plp-radial}
:::

Per l'@eq:plp-radial-laplacian l'affermazione riguarda un'equazione ordinaria di ordine $1$ per $\varphi'$. La dimostrazione è l'oggetto dell'@exr:plp-radial. In $\mathbb{R}^3$ la funzione $1/|x|$ è il potenziale di una carica puntiforme. Una funzione radiale che è armonica anche vicino all'origine ha $A = 0$, poiché lì è limitata. Quindi è costante.

## Moti

Il laplaciano non dipende dalla scelta degli assi ortogonali. Ecco perché le sfere sono gli insiemi naturali per le medie.

::: proposition prop:plp-rotation (Invarianza per moti rigidi e dilatazioni)
Sia $R$ una matrice ortogonale $n \times n$, $b \in \mathbb{R}^n$, $\lambda > 0$, e sia $u$ di classe $C^2$ su $U$. Poni $v(x) = u(\lambda R x + b)$ sull'aperto degli $x$ tali che $\lambda R x + b \in U$. Allora
$$ \Delta v(x) = \lambda^2 (\Delta u)(\lambda R x + b) . $$ {#eq:plp-rotation}
In particolare, se $u$ è armonica, allora $v$ è armonica.
:::

::: proof
Sia $H$ la matrice delle derivate seconde di $u$ nel punto $\lambda R x + b$. Per la regola della catena (@thm:chain-rule-rn), usata due volte, la matrice delle derivate seconde di $v$ in $x$ è $\lambda^2 R^{\mathsf T} H R$. La sua traccia è $\Delta v(x)$. La traccia di $R^{\mathsf T} H R$ è la traccia di $H R R^{\mathsf T} = H$, cioè $(\Delta u)(\lambda R x + b)$.
:::

::: lean prop:plp-rotation
:::

Possiamo quindi portare un punto nell'origine e trasformare una direzione nel primo asse. Non tutti i cambi lineari di variabili vanno bene. Per $u = x^2 - y^2$ la funzione $u(2x, y) = 4x^2 - y^2$ ha laplaciano $6$.

::: check chk:plp-opening
1. Per quali valori di $c$ la funzione $x^2 + cxy - y^2 + z$ è armonica in $\mathbb{R}^3$?
2. Trova la funzione di $|x|$ che è armonica per $1 < |x| < 2$ in $\mathbb{R}^3$, vale $1$ per $|x| = 1$ e vale $0$ per $|x| = 2$. Qual è il suo valore per $|x| = \frac32$?
3. Sia $u$ armonica su $\mathbb{R}^n$. È armonica la funzione $x \mapsto u(-x)$? E la funzione $x \mapsto u(x)^2$?
:::
