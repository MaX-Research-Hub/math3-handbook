---
title: La sfera e la palla
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/04-psv-sphere.md
source_hash: "00532b19"
translator: agent
reviewed_by: ""
---

## Polinomi armonici sulla sfera

Sia $S$ la sfera unitaria in $\mathbb{R}^3$ e $r = |x|$. Nel piano le funzioni $r^m \cos m\theta$ e $r^m \sin m\theta$ sono polinomi armonici omogenei. Cerchiamo le funzioni analoghe nello spazio. Sia $\mathcal{P}_l$ lo spazio dei polinomi omogenei di grado $l$ in $x_1, x_2, x_3$, con incluso lo $0$, e sia $\mathcal{H}_l$ il sottospazio di quelli armonici.

::: definition def:psv-spherical-harmonic (Armonica sferica)
Un'**armonica sferica** di grado $l$ è la restrizione a $S$ di un polinomio $p \in \mathcal{H}_l$.
:::

::: lean def:psv-spherical-harmonic
:::

Poiché $p(x) = r^l p(x/r)$, il polinomio e la sua restrizione si determinano a vicenda. Per $l = 2$ ce ne sono cinque indipendenti (@ex:plp-degree-two).

::: proposition prop:psv-dimension (Dimensione, autovalore, ortogonalità) {lean="none: Mathlib has no spaces of spherical harmonics with their dimension and the eigenvalue of the Laplacian on the sphere"}
Sia $l \ge 0$ un intero e sia $\mathcal{P}_{-1} = \mathcal{P}_{-2} = 0$.

1. Ogni $p \in \mathcal{P}_l$ si scrive in un unico modo come $p = q + r^2 s$ con $q \in \mathcal{H}_l$ e $s \in \mathcal{P}_{l-2}$. La dimensione di $\mathcal{H}_l$ è $2l + 1$.
2. Sia $p \in \mathcal{H}_l$. La funzione $Y(x) = p(x/r)$, che è costante sui raggi, soddisfa $-\Delta Y = l(l+1) \, Y$ su $S$.
3. Le armoniche sferiche di gradi diversi sono ortogonali in $L^2(S)$.
:::

La dimostrazione è l'oggetto dell'@exr:psv-dimension.

::: theorem thm:psv-spherical-harmonics (Completezza sulla sfera) {lean="none: Mathlib has no completeness of spherical harmonics in L2 of the sphere"}
1. Per ogni $g$ continua su $S$ e ogni $\varepsilon > 0$ esiste una somma finita $Y$ di armoniche sferiche con $|g - Y| < \varepsilon$ su $S$.
2. Scegli una base ortonormale delle armoniche sferiche di ogni grado $l = 0, 1, 2, \dots$. Tutte queste funzioni insieme formano un sistema ortonormale completo di $L^2(S)$.
:::

::: proof
*Parte 1.* Per il @cor:sw-several-variables, che viene dal teorema di Stone-Weierstrass, esiste un polinomio $p$ con $|g - p| < \varepsilon$ su $S$. Spezza $p$ in parti omogenee. La parte 1 della @prop:psv-dimension, usata ripetutamente, scrive una parte di grado $l$ come $q_l + r^2 q_{l-2} + r^4 q_{l-4} + \cdots$ con $q_i \in \mathcal{H}_i$. Su $S$ vale $r = 1$, quindi la parte diventa $q_l + q_{l-2} + \cdots$, una somma di armoniche sferiche.

*Parte 2.* Il sistema è ortonormale per la parte 3 della @prop:psv-dimension. Per la parte 1 è completo se le funzioni continue sono dense in $L^2(S)$. Sia $f \in L^2(S)$ e $F(x) = f(x/r)$ sul guscio $1 < r < 2$. Allora $F$ è a quadrato integrabile. Per il @thm:lsp-dense esiste una funzione continua $h$ tale che
$$ \varepsilon > \int_{1 < r < 2} |F - h|^2 \, dx = \int_1^2 r^2 \int_S |f(\omega) - h(r\omega)|^2 \, dS(\omega) \, dr . $$
Quindi per qualche $r \in (1, 2)$ l'integrale interno è minore di $\varepsilon$, e $h(r\omega)$ è una funzione continua vicina a $f$.
:::

## L'equazione di Legendre dalla palla

Quali armoniche sferiche dipendono solo dall'altezza? Sia $c = x_3/r$ il coseno dell'angolo con l'asse. Vale $\Delta r = \frac2r$, $|\nabla c|^2 = \frac{1 - c^2}{r^2}$, $\Delta c = -\frac{2c}{r^2}$ e $\nabla r \cdot \nabla c = 0$. Quindi per una funzione di $r$ e $c$
$$ \Delta u = u_{rr} + \frac2r u_r + \frac{1}{r^2} \big( (1 - c^2) u_c \big)_c . $$ {#eq:psv-axial}
Il prodotto $u = r^l P(c)$ è armonico se e solo se $\big( (1 - c^2) P' \big)' + l(l+1) P = 0$. Questa è l'equazione di Legendre (@eq:frob-legendre) con $\lambda = l(l+1)$. La sua soluzione polinomiale con valore $1$ in $c = 1$ è il polinomio di Legendre $P_l$ (@def:frob-legendre-poly).

::: lemma lem:psv-legendre (Sviluppo del potenziale) {lean="none: Mathlib has no Legendre polynomials as coefficients of the generating function of the potential"}
Sia $y \in S$, $0 < r = |x| < 1$ e $c = \frac{x \cdot y}{r}$. Allora $|P_l(c)| \le 1$ per ogni $l$, e
$$ \frac{1}{|x - y|} = \sum_{l=0}^\infty r^l P_l(c) , \qquad \frac{1 - r^2}{|x - y|^3} = \sum_{l=0}^\infty (2l + 1) \, r^l P_l(c) . $$ {#eq:psv-generating}
Per $y$ fissato, la funzione $r^l P_l(c)$ di $x$ è un polinomio in $\mathcal{H}_l$.
:::

::: proof
Vale $|x - y|^{-1} = \big( 1 - (2 x \cdot y - r^2) \big)^{-1/2}$. Per $|x| < \sqrt2 - 1$ la serie binomiale converge assolutamente, anche dopo aver eseguito tutte le moltiplicazioni. Raccogli i termini di stesso grado in $x$. La parte di grado $l$ è un polinomio $p_l(x) = r^l Q_l(c)$ con un polinomio $Q_l$, poiché contiene solo prodotti $(2x \cdot y)^i r^{2j}$ con $i + 2j = l$. La funzione $|x - y|^{-1}$ è armonica per $x \ne y$. Una serie di potenze è derivabile termine a termine, e $\Delta p_l$ è omogeneo di grado $l - 2$. Quindi $\Delta p_l = 0$ per ogni $l$. Per l'@eq:psv-axial, con $y$ come asse, $Q_l$ risolve l'equazione di Legendre. Per $x = ry$ la serie è $\frac{1}{1 - r} = \sum r^l$, quindi $Q_l(1) = 1$ e $Q_l = P_l$.

Per la maggiorazione poni $c = \cos\varphi$. Allora $|x - y|^2 = (1 - r e^{i\varphi})(1 - r e^{-i\varphi})$. La serie $(1 - z)^{-1/2} = \sum \alpha_j z^j$ ha coefficienti positivi e converge per $|z| < 1$. Moltiplica le due serie:
$$ \frac{1}{|x - y|} = \sum_{l=0}^\infty r^l \sum_{j + k = l} \alpha_j \alpha_k \cos (j - k)\varphi \qquad (r < 1) . $$
Quindi la somma interna è $P_l(\cos\varphi)$. Il suo valore assoluto è massimo per $\varphi = 0$, dove vale $P_l(1) = 1$. Questo dimostra la maggiorazione, e la prima serie per ogni $r < 1$. Per la seconda applica $1 + 2r \frac{\partial}{\partial r}$ a entrambi i membri. Con $w = 1 - 2rc + r^2$ il primo membro diventa $w^{-1/2} + 2r(c - r) w^{-3/2} = (1 - r^2) w^{-3/2}$.
:::

L'insieme completo delle $2l + 1$ armoniche è $r^{l-m} P_l^{(m)}(c)$ moltiplicato per la parte reale o per quella immaginaria di $(x_1 + i x_2)^m$, per $0 \le m \le l$. Per verificare che queste siano armoniche, deriva $m$ volte l'equazione di Legendre. La @fig:psv-harmonics le mostra per $l \le 3$.

::: figure fig:psv-harmonics {fig=n9-psv-harmonics width=0.85}
Le armoniche sferiche $P_l^{(m)}(x_3) \, \mathrm{Re} \, (x_1 + i x_2)^m$ per $l = 0, 1, 2, 3$ (righe) e $m = 0, \dots, l$ (colonne). Le parti scure sono positive, quelle chiare negative. L'insieme nodale è formato da $l - m$ paralleli e da $m$ circonferenze massime per i poli.
:::

## La serie di Laplace

::: proposition prop:psv-laplace-series (Serie di Laplace) {lean="none: needs the completeness of spherical harmonics on the sphere, which Mathlib does not have"}
Sia $g$ limitata e misurabile su $S$, e sia $u$ il suo integrale di Poisson (@eq:pgn-poisson-general) sulla palla unitaria. Allora
$$ u(r\omega) = \sum_{l=0}^\infty r^l Y_l(\omega) , \qquad Y_l(\omega) = \frac{2l+1}{4\pi} \int_S P_l(\omega \cdot y) \, g(y) \, dS(y) \qquad (\omega \in S, \ r < 1) , $$ {#eq:psv-laplace-series}
e la convergenza è uniforme per $r \le \rho$, per ogni $\rho < 1$. Qui $Y_l$ è la proiezione ortogonale di $g$ sulle armoniche sferiche di grado $l$. Se $g(y) = G(y_3)$ dipende solo dall'altezza, allora $Y_l(\omega) = a_l P_l(\omega_3)$ con $a_l = \frac{2l+1}{2} \int_{-1}^1 G P_l \, dt$.
:::

::: proof
Il nucleo è $\frac{1}{4\pi}$ volte la seconda serie nell'@eq:psv-generating. I suoi termini sono al più $(2l+1) \rho^l$, quindi si può integrare termine a termine, e la convergenza è uniforme. Per il lemma, $r^l Y_l(\omega)$ è un integrale di polinomi in $\mathcal{H}_l$ i cui coefficienti sono continui in $y$. Quindi appartiene a $\mathcal{H}_l$, e $Y_l$ è un'armonica sferica di grado $l$.

Ora sia $g$ un'armonica sferica di grado $k$ che viene da un $p \in \mathcal{H}_k$. Per il @thm:pgn-dirichlet-ball il suo integrale di Poisson è $p$, quindi $r^k g(\omega) = \sum_l r^l Y_l(\omega)$ per ogni $r < 1$. Quindi $Y_k = g$ e $Y_l = 0$ per $l \ne k$. Per una $g$ generale e un'armonica $Z$ di grado $l$, il nucleo $P_l(\omega \cdot y)$ è simmetrico, quindi $\int_S Y_l Z \, dS = \int_S g Z \, dS$. Quindi $g - Y_l$ è ortogonale a tutte le armoniche di grado $l$.

Se $g$ dipende solo dall'altezza, lo stesso vale per $Y_l$, poiché il nucleo non cambia quando $\omega$ e $y$ ruotano attorno all'asse. Sia $p \in \mathcal{H}_l$ il polinomio $r^l Y_l$. Allora $Y_l = Q(c)$ con $Q(c) = p(\sqrt{1 - c^2}, 0, c)$. Una rotazione di mezzo giro non cambia $p$, quindi compaiono solo potenze pari della radice, e $Q$ è un polinomio. Per l'@eq:psv-axial è un multiplo $a_l P_l$. La zona di $S$ tra le altezze $t$ e $t + dt$ ha area $2\pi \, dt$. Quindi la proiezione dà $\int_{-1}^1 G P_l \, dt = a_l \int_{-1}^1 P_l^2 \, dt = \frac{2 a_l}{2l+1}$ per l'@eq:frob-legendre-norm.
:::

::: example ex:psv-hemisphere (L'emisfero superiore come serie)
Sia $g = 1$ sull'emisfero superiore di $S$ e $0$ su quello inferiore. Allora $a_l = \frac{2l+1}{2} \int_0^1 P_l \, dt$ e
$$ u = \frac12 + \frac34 \, r P_1(c) - \frac{7}{16} \, r^3 P_3(c) + \frac{11}{32} \, r^5 P_5(c) - \frac{75}{256} \, r^7 P_7(c) + \cdots . $$ {#eq:psv-hemisphere}
Sull'asse all'altezza $\frac12$ tutti i $P_l$ valgono $1$. Le somme parziali sono $0.5$, $0.875$, $0.8203$, $0.8311$, $0.8288$, e il valore esatto dell'@ex:pgn-hemisphere è $0.8292$. Sulla sfera stessa non compare il fattore $r^l$, e la @fig:psv-laplace-series mostra che lì le somme continuano a oscillare. Convergono a $g$ in $L^2(S)$, ma non uniformemente, poiché $g$ presenta un salto.
:::

::: figure fig:psv-laplace-series {fig=n9-psv-laplace-series width=0.9}
Somme parziali dell'@eq:psv-hemisphere fino ai gradi $l = 1$, $3$ e $15$ in funzione dell'angolo $\varphi$ con l'asse, $0 \le \varphi \le \pi$. (a) Sulla sfera, $r = 1$, con i dati $g$. (b) Per $r = \frac12$, dove le somme per $l = 3$ e $l = 15$ quasi coincidono.
:::

::: check chk:psv-sphere
1. Quante armoniche sferiche indipendenti hanno grado al più $3$?
2. Scrivi $x_3^2$ su $S$ come somma di armoniche sferiche.
3. La temperatura sulla sfera unitaria è $x_1 x_2$. Trovala in un punto $x$ della palla.
4. Perché nell'@eq:psv-hemisphere non compare nessun $P_l$ con $l \ge 2$ pari?
:::
