---
title: 'Operatori limitati e spazi duali'
source: content/N7-functional-analysis/03-bounded-operators/index.md
source_hash: "bf91bcfc"
translator: agent
reviewed_by: ""
---

Prendi $f(x) = x$ su $[0, 1]$ e applica i tre operatori di questo libro che agiscono su funzioni. L'operatore di Volterra dà $Vf = x^2/2$, l'operatore di moltiplicazione dà $Mf = x^2$ e l'operatore della corda dà $Kf = (x - x^3)/6$. La @fig:bop-opening mostra le quattro funzioni. In $L^2[0, 1]$ la funzione $f$ ha norma $1/\sqrt3$, e le tre immagini hanno norme $1/(2\sqrt5)$, $1/\sqrt5$ e $\sqrt{2/945} \approx 0.0460$.

::: figure fig:bop-opening {fig=n7-bop-opening width=0.7}
La funzione $f(x) = x$ su $[0, 1]$ e le sue immagini $Vf = x^2/2$, $Mf = x^2$ e $Kf = (x - x^3)/6$. Ogni operatore rende $f$ più piccola nella norma di $L^2[0, 1]$, e $K$ più di tutti.
:::

Quindi $V$ dilata questa $f$ del fattore $0.387$, $M$ del fattore $0.775$ e $K$ del fattore $0.0797$. La norma operatore è il più grande di questi fattori al variare di $f \ne 0$. Questo capitolo la determina: è $2/\pi \approx 0.637$ per $V$, $1$ per $M$ e $1/\pi^2 \approx 0.101$ per $K$. Nessuna funzione raggiunge la norma di $M$. La funzione $\cos(\pi x/2)$ raggiunge la norma di $V$, e $\sin(\pi x)$ raggiunge la norma di $K$.

Il capitolo si divide in due metà. La prima metà studia lo spazio $B(X, Y)$ degli operatori limitati, la sua norma e gli operatori che hanno inversi limitati. La seconda metà studia i funzionali lineari limitati, il caso $Y = \mathbb{R}$. Questi funzionali formano lo spazio duale $X^*$, che determiniamo per $\ell^p$, $c_0$ e $C[0, 1]$. Alla fine confrontiamo due spazi tramite le applicazioni che conservano la norma.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare la norma di una matrice, di un operatore di shift e di un operatore di moltiplicazione, e maggiorare la norma di un operatore integrale con il criterio di Schur;
- dimostrare la disuguaglianza di Hilbert e determinare la norma $2/\pi$ dell'operatore di Volterra;
- invertire $I - \lambda V$ con la serie di Neumann e risolvere un'equazione integrale di Volterra;
- identificare i duali di $\ell^1$, $\ell^p$ e $c_0$, e calcolare la norma di un funzionale su $C[0, 1]$ dalla sua misura;
- stabilire se l'immagine di un operatore è chiusa, e dimostrare che un operatore limitato inferiormente ha immagine chiusa;
- costruire un isomorfismo isometrico di $\ell^2$ su $L^2[0, 1]$.

## Prerequisiti

Da N3 ti servono le applicazioni lineari limitate e la norma operatore (@def:nsp-bounded-operator, @def:nsp-operator-norm, @thm:nsp-bounded-continuous), la serie di Neumann (@prop:cmap-neumann) e il teorema di rappresentazione di Riesz su $C[a, b]$ (@thm:bv-riesz). Da N6 ti servono la disuguaglianza di Hölder (@thm:lsp-holder), il teorema di Tonelli (@thm:fub-tonelli), il duale di $C_0(X)$ (@thm:rmk-dual) e il teorema fondamentale del calcolo per l'integrale di Lebesgue (@thm:ldiff-ftc). Da A2 ti servono gli spazi duali (@def:dual-space) e gli operatori unitari (@def:cip-unitary). Dal Capitolo 1 ti servono $\ell^p$ e $c_0$, e dal Capitolo 2 le basi ortonormali di uno spazio di Hilbert.

Tutti gli spazi di questo capitolo hanno scalari reali, come nel Capitolo 1. $L^2[0, 1]$ è lo spazio $L^2$ rispetto alla misura di Lebesgue su $[0, 1]$, e $\lVert f \rVert$ è la sua norma quando non ne è indicata un'altra.
