---
title: La derivata logaritmica
source: content/N5-complex-analysis/07-argument-principle/01-argp-log-derivative.md
source_hash: "5a3f95c2"
translator: agent
reviewed_by: ""
---

Su un disco dove $f$ non ha zeri, $f = e^{g}$ per una funzione olomorfa $g$, e $g' = f'/f$. Il rapporto $f'/f$ si comporta quindi come la derivata di un logaritmo di $f$, anche dove su tutto il dominio un logaritmo di $f$ non esiste. Trasforma i prodotti in somme, e i suoi poli indicano gli zeri e i poli di $f$.

## Definizione e regole

::: definition def:argp-log-derivative (Derivata logaritmica)
Sia $f$ meromorfa su un insieme aperto $U$ (@def:laur-meromorphic) e non identicamente $0$ su nessuna componente di $U$. La **derivata logaritmica** di $f$ è la funzione meromorfa $f'/f$ su $U$.
:::

::: lean def:argp-log-derivative
:::

Il quoziente $f'/f$ è olomorfo in ogni punto in cui $f$ è olomorfa e diversa da $0$. Gli altri punti singolari sono fra gli zeri e i poli di $f$. Formano un insieme privo di punti di accumulazione in $U$, per la @prop:cif-zeros-isolated su ogni componente e per la definizione di funzione meromorfa.

Le regole seguono dalle regole per le derivate. Se $f$ e $g$ sono meromorfe e diverse da $0$,
$$ \frac{(fg)'}{fg} = \frac{f'}{f} + \frac{g'}{g} , \qquad \frac{(f/g)'}{f/g} = \frac{f'}{f} - \frac{g'}{g} , \qquad \frac{(f^n)'}{f^n} = n \, \frac{f'}{f} \quad (n \in \mathbb{Z}) . $$ {#eq:argp-log-rules}
Se $f = e^{g}$, allora $f'/f = g'$. Per un polinomio $p(z) = c (z - z_1) \cdots (z - z_n)$, con gli zeri ripetuti secondo il loro ordine, la prima regola dà
$$ \frac{p'(z)}{p(z)} = \sum_{j = 1}^{n} \frac{1}{z - z_j} . $$ {#eq:argp-polynomial-log}
La costante $c$ non ha alcun effetto. Per una funzione razionale, gli zeri del denominatore aggiungono i termini $-1/(z - b)$.

## Residui della derivata logaritmica

::: proposition prop:argp-log-derivative-residues (Residui di $f'/f$)
Sia $f$ meromorfa su $U$ e non identicamente nulla vicino a $a \in U$.

1. Se $f$ ha uno zero di ordine $m$ in $a$, allora $f'/f$ ha un polo semplice in $a$ con residuo $m$.
2. Se $f$ ha un polo di ordine $m$ in $a$, allora $f'/f$ ha un polo semplice in $a$ con residuo $-m$.
3. Se $f$ è olomorfa in $a$ con $f(a) \ne 0$, allora $f'/f$ è olomorfa in $a$.
:::

::: proof
In ogni caso $f(z) = (z - a)^k g(z)$ su un disco attorno ad $a$, con $k \in \mathbb{Z}$ e $g$ olomorfa e priva di zeri nel disco. Per uno zero di ordine $m$ è la @prop:cif-factor con $k = m$. Per un polo di ordine $m$ è il @thm:laur-pole-order con $k = -m$. Nel terzo caso $k = 0$ e $g = f$. Per l'@eq:argp-log-rules,
$$ \frac{f'(z)}{f(z)} = \frac{k}{z - a} + \frac{g'(z)}{g(z)} , $$
e $g'/g$ è olomorfa nel disco. Quindi $\operatorname{Res}(f'/f, a) = k$ (@def:res-residue).
:::

::: lean prop:argp-log-derivative-residues
:::

::: example ex:argp-log-derivative (Tre derivate logaritmiche)
Per $f(z) = \sin z$, la derivata logaritmica è $\cot z$. Ogni zero $k\pi$ di $\sin z$ è semplice, quindi $\cot z$ ha un polo semplice con residuo $1$ in ogni $k\pi$. Per $f(z) = z^2/(z - 1)^3$, le regole danno $f'/f = 2/z - 3/(z - 1)$, con residui $2$ e $-3$. Per $f(z) = e^{z^2}$ la derivata logaritmica è $2z$, che non ha poli, poiché $f$ non ha zeri.
:::

## La derivata logaritmica come variazione di un logaritmo

Sia $\gamma \colon [\alpha, \beta] \to U$ una curva liscia a tratti su cui $f$ è olomorfa e non ha zeri. Allora $f \circ \gamma$ è una curva liscia a tratti che evita lo $0$, e $(f \circ \gamma)'(t) = f'(\gamma(t)) \gamma'(t)$ per la regola della catena. Quindi
$$ \int_\gamma \frac{f'(z)}{f(z)} \, dz = \int_\alpha^\beta \frac{(f \circ \gamma)'(t)}{f(\gamma(t))} \, dt = \int_{f \circ \gamma} \frac{dw}{w} . $$ {#eq:argp-substitution}
L'integrale di $f'/f$ lungo $\gamma$ è l'integrale di $dw/w$ lungo la curva immagine. Nella dimostrazione del @thm:cint-index-integer, l'integrale $h(t)$ di $dw/w$ lungo una curva è un logaritmo della curva che varia continuamente con $t$, a meno di una costante. Quindi
$$ \int_\gamma \frac{f'}{f} \, dz = \log |f(\gamma(\beta))| - \log |f(\gamma(\alpha))| + i \, \Delta_\gamma \arg f , $$ {#eq:argp-change}
dove $\Delta_\gamma \arg f$ è la variazione di una scelta continua dell'argomento di $f(\gamma(t))$.

Per una curva chiusa i primi due termini si cancellano, e l'integrale è $i$ volte la variazione dell'argomento. Questa variazione è un multiplo di $2\pi$, poiché $f$ ritorna al suo valore iniziale. La sezione seguente mostra che questo multiplo conta gli zeri meno i poli all'interno della curva.

## Somme di potenze delle radici di un polinomio

Per $|z| > \max_j |z_j|$, ogni termine dell'@eq:argp-polynomial-log è una serie geometrica:
$$ \frac{p'(z)}{p(z)} = \sum_{j = 1}^{n} \frac{1}{z} \cdot \frac{1}{1 - z_j/z} = \sum_{k = 0}^{\infty} \frac{s_k}{z^{k + 1}} , \qquad s_k = \sum_{j = 1}^{n} z_j^k . $$ {#eq:argp-power-series}
Quindi i coefficienti di Laurent di $p'/p$ in $\infty$ sono le somme di potenze $s_k$ delle radici. Il coefficiente $s_0 = n$ conta le radici. Per $p(z) = z^3 - 1$ si ottiene $p'/p = 3z^2/(z^3 - 1) = 3 z^{-1} (1 - z^{-3})^{-1} = 3 z^{-1} + 3 z^{-4} + \dots$, quindi $s_0 = 3$, $s_1 = s_2 = 0$ e $s_3 = 3$. Le radici sono le radici cubiche dell'unità, e ciascuna ha cubo $1$. La @sec:argp-counting calcola le stesse somme per gli zeri di una funzione che non è un polinomio.

::: check chk:argp-log-derivative
1. Trova la derivata logaritmica di $f(z) = (z - 2)^3 e^{z}/(z + 1)$, e i suoi residui.
2. Trova il residuo di $\tan z$ in $\pi/2$ scrivendo $\tan z = -(\cos z)'/\cos z$.
3. Sia $p(z) = z^2 - 2z + 5$. Trova $s_1$ e $s_2$ delle sue radici dall'@eq:argp-power-series, senza calcolare le radici.
:::
