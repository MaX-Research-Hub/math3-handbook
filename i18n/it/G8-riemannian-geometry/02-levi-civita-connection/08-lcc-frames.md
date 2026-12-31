---
title: Riferimenti, gruppi e operatori
source: content/G8-riemannian-geometry/02-levi-civita-connection/08-lcc-frames.md
source_hash: "bdfec358"
translator: agent
reviewed_by: ""
---

In un riferimento ortonormale la matrice della connessione è antisimmetrica, quindi ha meno componenti del numero dei simboli di Christoffel.

## La prima equazione di Cartan

Siano $e_1, \dots, e_n$ un riferimento ortonormale su un insieme aperto $U$, e siano $\theta^1, \dots, \theta^n$ il riferimento duale di $1$-forme, quindi $\theta^i(e_j) = 1$ per $i = j$ e $0$ altrimenti.

::: theorem thm:lcc-cartan-first (Prima equazione di struttura)
Le forme della connessione di Levi-Civita nel riferimento $(e_i)$ sono le uniche $1$-forme $\omega^i_j$ su $U$ tali che
$$ d\theta^i = -\omega^i_j \wedge \theta^j , \qquad \omega^i_j = -\omega^j_i . $$ {#eq:lcc-cartan-first}
:::

::: proof
Le matrici $\omega$ di $1$-forme su $U$ corrispondono alle connessioni su $TU$ per l'@eq:lcc-connection-forms. La connessione è metrica esattamente quando $\omega$ è antisimmetrica, per la @prop:lcc-metric. Per la torsione, l'@eq:lcc-local-formula dà $\theta^i(\nabla_X Y) = X(\theta^i(Y)) + \omega^i_j(X) \, \theta^j(Y)$. Quindi
$$ \theta^i(T(X, Y)) = X(\theta^i(Y)) - Y(\theta^i(X)) - \theta^i([X, Y]) + (\omega^i_j \wedge \theta^j)(X, Y) = (d\theta^i + \omega^i_j \wedge \theta^j)(X, Y) $$
per l'@eq:dfm-invariant-formula. Quindi l'@eq:lcc-cartan-first dice che la connessione è metrica e non ha torsione. Per il @thm:lcc-levi-civita esiste esattamente una connessione di questo tipo.
:::

::: example ex:lcc-warped-frame (Metriche rotazionali con un riferimento)
Per $g = dr^2 + f(r)^2 d\theta^2$ prendi $\theta^1 = dr$ e $\theta^2 = f \, d\theta$. Allora $d\theta^1 = 0$ e $d\theta^2 = f' \, dr \wedge d\theta$. Indovina le forme antisimmetriche che soddisfano l'equazione. La scelta $\omega^2_1 = f' \, d\theta = -\omega^1_2$ funziona: $-\omega^2_1 \wedge \theta^1 = -f' \, d\theta \wedge dr = d\theta^2$, e $-\omega^1_2 \wedge \theta^2 = f' f \, d\theta \wedge d\theta = 0$. La curvatura è $\Omega^2_1 = d\omega^2_1 = f'' \, dr \wedge d\theta = \frac{f''}{f} \, \theta^1 \wedge \theta^2$. Per $f = \sin r$ il fattore è $-1$, come nell'@eq:lcc-sphere-curvature. Per $f = \sinh r$ è $+1$, e per $f = r$ è $0$.
:::

## Gruppi di Lie

::: proposition prop:lcc-biinvariant (Metriche biinvarianti)
Sia $G$ un gruppo di Lie con una metrica biinvariante. Per campi invarianti a sinistra $\nabla_X Y = \frac{1}{2} [X, Y]$.
:::

::: proof
Per campi invarianti a sinistra $X$, $Y$, $Z$ la funzione $\langle Y, Z \rangle$ è costante, quindi i primi tre termini dell'@eq:lcc-koszul si annullano. La coniugazione per $\exp(tZ)$ è un'isometria che fissa l'identità. La sua derivata $\operatorname{Ad}(\exp tZ)$ conserva il prodotto scalare dell'algebra di Lie. La derivata in $t = 0$ è $\langle [Z, X], Y \rangle + \langle X, [Z, Y] \rangle = 0$. Quindi $\langle [Z, X], Y \rangle = \langle [Y, Z], X \rangle$, e gli ultimi due termini dell'@eq:lcc-koszul si cancellano.
:::

Per campi invarianti a sinistra l'@eq:lcc-curvature e l'identità di Jacobi danno allora $R(X, Y) Z = -\frac{1}{4} [[X, Y], Z]$ (@exr:lcc-lie-group).

## L'hessiana

Sia $f$ una funzione liscia su una varietà riemanniana. Il gradiente soddisfa $\langle \operatorname{grad} f, Y \rangle = Yf$ (@def:tlie-gradient).

::: definition def:lcc-hessian (Hessiana)
L'**hessiana su una varietà riemanniana** di una funzione $f$ è la forma bilineare
$$ \operatorname{Hess} f(X, Y) = \langle \nabla_X \operatorname{grad} f, Y \rangle = X(Yf) - (\nabla_X Y) f . $$ {#eq:lcc-hessian}
:::

Le due espressioni coincidono perché $\nabla$ è metrica. La seconda mostra che la forma è simmetrica: la differenza tra $(X, Y)$ e $(Y, X)$ è $[X, Y] f - (\nabla_X Y - \nabla_Y X) f = -T(X, Y) f = 0$. In una carta
$$ \operatorname{Hess} f(\partial_i, \partial_j) = \partial_i \partial_j f - \Gamma^k_{ij} \, \partial_k f . $$ {#eq:lcc-hessian-chart}
In un punto critico di $f$ il secondo termine è $0$, e l'hessiana non dipende dalla metrica. La @fig:lcc-hessian mostra quattro punti critici.

::: figure fig:lcc-hessian {fig=g8-lcc-hessian width=1.0}
La funzione altezza su un toro posto in verticale, con raggi della circonferenza $2$ e $1$. (a) I quattro punti critici, alle altezze $3$, $1$, $-1$ e $-3$. (b) L'altezza vicino a ogni punto critico, come grafico di metà dell'hessiana. I suoi autovalori sono $-1$ e $-\frac{1}{3}$ in cima, $-1$ e $1$ nei due punti di sella, e $1$ e $\frac{1}{3}$ in fondo.
:::

## Divergenza

::: proposition prop:lcc-divergence (Divergenza)
Sia $X$ un campo vettoriale su una varietà riemanniana $M$.

1. Se $M$ è orientabile, allora $\operatorname{div} X$ della @def:stk-divergence è la traccia dell'applicazione lineare $v \mapsto \nabla_v X$. In ogni carta, posto $G = \det(g_{ij})$,
$$ \operatorname{tr} \nabla X = \frac{1}{\sqrt{G}} \, \partial_i \big( \sqrt{G} \, X^i \big) . $$ {#eq:lcc-divergence}
2. poni $\operatorname{div} X = \operatorname{tr} \nabla X$ come definizione su ogni $M$. Se $X$ ha supporto compatto, allora $\int_M \operatorname{div} X \, dV_g = 0$ per la densità $dV_g$ della Sezione 1.8, anche se $M$ non è orientabile.
:::

::: proof
Per la parte 1, l'@eq:lcc-nabla-chart dà $\operatorname{tr} \nabla X = \partial_i X^i + \Gamma^i_{ij} X^j$. Nell'@eq:lcc-christoffel con $k = i$ due termini si cancellano, e $\Gamma^i_{ij} = \frac{1}{2} g^{il} \, \partial_j g_{il} = \frac{1}{2} \, \partial_j \log G$, per la derivata di un determinante. Questa è l'@eq:lcc-divergence. In una carta orientata $dV_g = \sqrt{G} \, dx^1 \wedge \dots \wedge dx^n$. Per il @thm:dfm-cartan $\mathcal{L}_X dV_g = d(i_X dV_g) = \partial_i(\sqrt{G} \, X^i) \, dx^1 \wedge \dots \wedge dx^n$, che è la stessa funzione moltiplicata per $dV_g$.

Per la parte 2, copri il supporto di $X$ con un numero finito di domini di carta, e prendi le funzioni $\chi_\alpha$ di una partizione dell'unità con $\sum_\alpha \chi_\alpha = 1$ sul supporto (@thm:pou-partition-exists). Allora $\operatorname{div} X = \sum_\alpha \operatorname{div}(\chi_\alpha X)$, e ogni campo $\chi_\alpha X$ ha supporto compatto in una carta. Lì la densità è $\sqrt{G} \, dx^1 \cdots dx^n$. Quindi l'integrale di $\operatorname{div}(\chi_\alpha X)$ è l'integrale di $\partial_i(\sqrt{G} \, \chi_\alpha X^i)$ su $\mathbb{R}^n$. È $0$, come vedi integrando prima il termine $i$-esimo rispetto a $x^i$.
:::

Quindi $\Delta f = \operatorname{div} \operatorname{grad} f$ è la traccia dell'hessiana, e $\int_M \Delta f \, dV_g = 0$ su ogni $M$ compatta.

## Campi di Killing

::: proposition prop:lcc-killing (L'equazione di Killing)
Un campo vettoriale $X$ è un campo di Killing esattamente quando $\nabla X$ è antisimmetrico, cioè,
$$ \langle \nabla_Y X, Z \rangle + \langle Y, \nabla_Z X \rangle = 0 \qquad \text{per ogni } Y, Z . $$ {#eq:lcc-killing}
:::

::: proof
La regola del prodotto dà $(\mathcal{L}_X g)(Y, Z) = X \langle Y, Z \rangle - \langle [X, Y], Z \rangle - \langle Y, [X, Z] \rangle$. Usa la regola metrica per il primo termine, e $\nabla_X Y - [X, Y] = \nabla_Y X$. Il risultato è il primo membro dell'@eq:lcc-killing. Un campo di Killing è un campo con $\mathcal{L}_X g = 0$ (@def:tlie-killing).
:::

Un campo di Killing ha divergenza $0$, poiché la traccia di un'applicazione antisimmetrica è $0$.

::: check chk:lcc-frames
1. Trova $\omega^2_1$ per il semipiano con $\theta^1 = dx/y$ e $\theta^2 = dy/y$.
2. Calcola l'hessiana di $f = r^2/2$ per la metrica $dr^2 + r^2 d\theta^2$ usando l'@eq:lcc-hessian-chart.
3. Perché una varietà riemanniana compatta non ha una funzione con $\Delta f = 1$?
:::
