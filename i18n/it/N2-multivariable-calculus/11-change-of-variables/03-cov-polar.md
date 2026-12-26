---
title: Coordinate polari
source: content/N2-multivariable-calculus/11-change-of-variables/03-cov-polar.md
source_hash: "3ac67c06"
translator: agent
reviewed_by: ""
---

Dischi, corone circolari, settori e altre regioni con bordi curvi diventano rettangoli in coordinate polari. Il teorema di cambio di variabili trasforma gli integrali su queste regioni in integrali iterati in $r$ e $\theta$, con il fattore aggiuntivo $r$.

## Integrali in coordinate polari

::: theorem thm:polar-integral (Integrali in coordinate polari)
Sia $\alpha < \beta \le \alpha + 2\pi$, siano $g, h \colon [\alpha, \beta] \to \mathbb{R}$ continue con $0 \le g \le h$, e sia
$$ E = \{ (r\cos\theta, \, r\sin\theta) : \alpha \le \theta \le \beta, \ g(\theta) \le r \le h(\theta) \} . $$
Allora per ogni funzione $f$ continua su $E$,
$$ \iint_E f \, dA = \int_\alpha^\beta \Big( \int_{g(\theta)}^{h(\theta)} f(r\cos\theta, \, r\sin\theta) \, r \, dr \Big) d\theta . $$ {#eq:cov-polar}
:::

::: proof
Sia $D = \{ (r, \theta) : \alpha \le \theta \le \beta, \ g(\theta) \le r \le h(\theta) \}$, una regione del secondo tipo del Capitolo 10 con $\theta$ nel ruolo di $y$. È compatta e di Jordan misurabile, e l'applicazione polare $\mathbf{P}$, definita dalla stessa formula su tutto $\mathbb{R}^2$, la manda su $E$. Un punto dell'interno di $D$ ha $\alpha < \theta < \beta$ e $r > g(\theta) \ge 0$. In tali punti il determinante jacobiano $r$ non è nullo, e $\mathbf{P}$ è iniettiva lì. Supponiamo che $\mathbf{P}(r, \theta) = \mathbf{P}(r', \theta')$ con $r, r' > 0$. Allora $r = r'$ è la distanza dall'origine. Inoltre $\theta - \theta'$ è un multiplo di $2\pi$ di valore assoluto minore di $2\pi$, quindi $\theta = \theta'$. Per il @cor:cov-boundary e il teorema di Fubini su $D$ (@thm:fubini-region),
$$ \iint_E f \, dA = \iint_D f(r\cos\theta, \, r\sin\theta) \, r \, dr \, d\theta = \int_\alpha^\beta \int_{g(\theta)}^{h(\theta)} f(r\cos\theta, \, r\sin\theta) \, r \, dr \, d\theta . $$
:::

::: lean thm:polar-integral
:::

In breve: $dA = r \, dr \, d\theta$. La @fig:cov-polar-area-element all'inizio di questo capitolo mostra da dove proviene il fattore. Le linee $r = \text{cost}$ e $\theta = \text{cost}$ dividono il piano in piccoli rettangoli polari. Uno di essi ha i lati $\Delta r$ in direzione radiale e $r \, \Delta\theta$ lungo la circonferenza, quindi la sua area è circa $r \, \Delta r \, \Delta\theta$. L'area esatta è $\frac12 \big( (r + \Delta r)^2 - r^2 \big) \Delta\theta = (r + \frac12 \Delta r) \, \Delta r \, \Delta\theta$.

::: example ex:cov-disc (Dischi e corone)
Per il disco $D_R$ di raggio $R$ centrato nell'origine, prendiamo $g = 0$, $h = R$ e $[\alpha, \beta] = [0, 2\pi]$. La sua area è
$$ \iint_{D_R} dA = \int_0^{2\pi} \int_0^R r \, dr \, d\theta = 2\pi \cdot \frac{R^2}{2} = \pi R^2 . $$
La funzione $e^{-x^2 - y^2} = e^{-r^2}$ dipende solo da $r$, e $r e^{-r^2}$ ha primitiva $-\frac12 e^{-r^2}$, quindi
$$ \iint_{D_R} e^{-x^2 - y^2} \, dA = 2\pi \int_0^R r e^{-r^2} \, dr = \pi \big( 1 - e^{-R^2} \big) . $$ {#eq:cov-gauss-disc}
In coordinate cartesiane l'integrale interno $\int e^{-y^2} \, dy$ non ha una formula in termini di funzioni elementari. In coordinate polari il fattore $r$ rende l'integrale facile.
:::

::: example ex:cov-cardioid (Una cardioide)
La cardioide $r \le 1 + \cos\theta$, $-\pi \le \theta \le \pi$, ha area
$$ \int_{-\pi}^{\pi} \int_0^{1 + \cos\theta} r \, dr \, d\theta = \frac12 \int_{-\pi}^{\pi} (1 + 2\cos\theta + \cos^2\theta) \, d\theta = \frac12 (2\pi + 0 + \pi) = \frac{3\pi}{2} . $$
:::

::: example ex:cov-paraboloid (Sotto un paraboloide)
Il solido compreso tra il piano $z = 0$ e il paraboloide $z = 4 - x^2 - y^2$ sta sopra il disco $D_2$. Il suo volume è
$$ \iint_{D_2} (4 - x^2 - y^2) \, dA = \int_0^{2\pi} \int_0^2 (4 - r^2) \, r \, dr \, d\theta = 2\pi \Big( 8 - 4 \Big) = 8\pi . $$
:::

::: pitfall pit:cov-forgot-r
L'errore più comune è dimenticare il fattore $r$. Senza di esso, l'«area» del disco $D_R$ sarebbe $\int_0^{2\pi} \int_0^R dr \, d\theta = 2\pi R$, che è una lunghezza. Le unità danno un test rapido: un'area deve crescere come $R^2$.
:::

## L'integrale gaussiano di nuovo

N1 ha dimostrato che $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ per derivazione sotto il segno di integrale (@thm:gaussian-integral), e l'@ex:mult-gaussian ha mostrato che ciò dà $\pi$ per l'integrale di $e^{-x^2 - y^2}$ sul piano. Le coordinate polari invertono questo ragionamento e forniscono una dimostrazione che non richiede alcun trucco.

::: proposition prop:gaussian-integral-polar (L'integrale gaussiano in coordinate polari)
$$ \int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi} . $$
:::

::: proof
Sia $I(a) = \int_{-a}^a e^{-x^2} \, dx$. Per l'@ex:mult-product l'integrale di $e^{-x^2 - y^2} = e^{-x^2} e^{-y^2}$ sul quadrato $Q_a = [-a, a]^2$ è $I(a)^2$. Il disco $D_a$ è contenuto in $Q_a$ e $Q_a$ è contenuto in $D_{a\sqrt2}$. L'integrando è positivo, quindi dall'@eq:cov-gauss-disc segue
$$ \pi \big( 1 - e^{-a^2} \big) \le I(a)^2 \le \pi \big( 1 - e^{-2a^2} \big) . $$
Il primo e il terzo membro tendono a $\pi$ per $a \to \infty$. Dunque $I(a)^2 \to \pi$ e poiché $I(a) > 0$, si ha $I(a) \to \sqrt\pi$. L'integrale di $e^{-x^2}$ su $[0, \infty)$ esiste come integrale improprio perché l'integrando è positivo e gli integrali su $[0, a]$ sono limitati da $\sqrt\pi / 2$. Quindi l'integrale improprio è il limite di $I(a)$, cioè $\sqrt\pi$.
:::

::: lean prop:gaussian-integral-polar
:::

La @fig:cov-gaussian-polar mostra la superficie a campana $z = e^{-x^2 - y^2}$. È una superficie di rotazione, quindi è naturale dividere il solido sotto di essa in anelli sottili attorno all'asse $z$. L'anello al raggio $r$ ha area circa $2\pi r \, \Delta r$ e altezza $e^{-r^2}$, e il fattore $r$ è esattamente ciò che rende facile integrare $r e^{-r^2}$.

::: figure fig:cov-gaussian-polar {fig=n2-gaussian-polar width=0.6}
La superficie a campana $z = e^{-x^2 - y^2}$ sopra il quadrato $[-2, 2]^2$, con le circonferenze $r = 0.5, 1, 1.5$ disegnate sopra. Il volume sotto l'intera superficie è $\pi$. Il volume sopra il disco di raggio $R$ è $\pi(1 - e^{-R^2})$, quindi il disco di raggio 2 contiene già il 98 per cento di esso.
:::

## Singolarità integrabili

Il Capitolo 10 ha promesso di stabilire quando la funzione $(x^2 + y^2)^{-p/2} = r^{-p}$ ha un integrale finito vicino all'origine. La funzione è continua su ogni corona $\varepsilon \le r \le 1$, e per l'@eq:cov-polar
$$ \iint_{\varepsilon \le r \le 1} \frac{dA}{r^p} = 2\pi \int_\varepsilon^1 r^{1 - p} \, dr = \begin{cases} \dfrac{2\pi}{2 - p} \big( 1 - \varepsilon^{2 - p} \big), & p \ne 2, \\[2mm] 2\pi \ln(1/\varepsilon), & p = 2 . \end{cases} $$
Per $\varepsilon \to 0$ il limite è $2\pi/(2 - p)$ quando $p < 2$, e infinito quando $p \ge 2$. Quindi $r^{-1}$ è integrabile vicino all'origine del piano, ma $r^{-2}$ non lo è. In una variabile la soglia è $p = 1$: il fattore $r$ dell'elemento d'area sposta la soglia di uno. In tre variabili il fattore è $\rho^2$, e la @sec:cov-spherical mostra che la soglia è $p = 3$.

::: check chk:cov-polar
1. Calcola $\iint_{D_2} (x^2 + y^2) \, dA$.
2. Trova l'area di un petalo della rosa $r = \cos 2\theta$, $-\pi/4 \le \theta \le \pi/4$.
3. Calcola $\iint y \, dA$ sulla metà superiore del disco unitario in coordinate polari, e confronta con l'@ex:mult-half-disc.
:::
