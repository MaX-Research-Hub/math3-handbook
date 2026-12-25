---
title: Le funzioni iperboliche
source: content/N1-calculus/16-elementary-functions/08-elem-hyperbolic.md
source_hash: "b09ece76"
translator: agent
reviewed_by: ""
---

Le serie del seno e del coseno sono la parte dispari e la parte pari della serie di exp, con i segni cambiati a uno sì e uno no. Se si lasciano i segni come sono, si ottengono altre due funzioni.

::: definition def:sinh (Seno iperbolico)
Il **seno iperbolico** è la funzione $\sinh : \mathbb{R} \to \mathbb{R}$ definita da
$$ \sinh x = \frac{e^x - e^{-x}}{2} = \sum_{k=0}^\infty \frac{x^{2k+1}}{(2k+1)!} = x + \frac{x^3}{6} + \frac{x^5}{120} + \cdots . $$ {#eq:elem-sinh}
:::

::: definition def:cosh (Coseno iperbolico)
Il **coseno iperbolico** è la funzione $\cosh : \mathbb{R} \to \mathbb{R}$ definita da
$$ \cosh x = \frac{e^x + e^{-x}}{2} = \sum_{k=0}^\infty \frac{x^{2k}}{(2k)!} = 1 + \frac{x^2}{2} + \frac{x^4}{24} + \cdots . $$ {#eq:elem-cosh}
:::

Le serie seguono dall'@eq:elem-exp-series: in $e^x + e^{-x}$ le potenze dispari si cancellano e quelle pari raddoppiano, e in $e^x - e^{-x}$ avviene il contrario. Quindi $\cosh$ è pari e $\sinh$ è dispari, $\cosh 0 = 1$ e $\sinh 0 = 0$. Inoltre $\cosh x + \sinh x = e^x$.

::: proposition prop:elem-hyperbolic
Per ogni $x$ e $y$ reali:

1. $\sinh' = \cosh$ e $\cosh' = \sinh$.
2. $\cosh^2 x - \sinh^2 x = 1$.
3. $\sinh(x + y) = \sinh x \cosh y + \cosh x \sinh y$ e $\cosh(x + y) = \cosh x \cosh y + \sinh x \sinh y$.
4. $\cosh x \ge 1$, e $\sinh$ è una bigezione strettamente crescente di $\mathbb{R}$ su $\mathbb{R}$.
:::

::: proof
Il punto 1 segue da $\exp' = \exp$ e dalla regola della catena: $(e^{-x})' = -e^{-x}$. Per il punto 2, $(\cosh x - \sinh x)(\cosh x + \sinh x) = e^{-x} e^x = 1$. Per il punto 3, si sviluppa il membro di destra con le definizioni; per la prima formula,
$$ \tfrac14 \big[(e^x - e^{-x})(e^y + e^{-y}) + (e^x + e^{-x})(e^y - e^{-y})\big] = \tfrac14 \big[2 e^{x+y} - 2 e^{-x-y}\big] = \sinh(x + y) , $$
e la seconda è lo stesso calcolo. Per il punto 4, $\cosh x = 1 + x^2/2 + \dots \ge 1$ poiché tutti i termini sono almeno 0, quindi $\sinh' = \cosh > 0$. Inoltre $\sinh x \ge x$ per $x \ge 0$, e $\sinh$ è dispari, quindi $\sinh x \to \pm\infty$ per $x \to \pm\infty$, e il @thm:intermediate-value dà ogni valore reale.
:::

::: lean prop:elem-hyperbolic
:::

Confronta il punto 2 con la @prop:sin-sq-add-cos-sq. Il punto $(\cos t, \sin t)$ appartiene alla circonferenza $x^2 + y^2 = 1$; il punto $(\cosh t, \sinh t)$ appartiene all'iperbole $x^2 - y^2 = 1$, sul suo ramo destro poiché $\cosh t \ge 1$. Questa è l'origine del nome; la @fig:elem-sinh-cosh mostra entrambi i grafici. Quando $t$ varia in $\mathbb{R}$, il punto percorre una volta l'intero ramo destro, per il punto 4 della proposizione.

::: figure fig:elem-sinh-cosh {fig=n1-sinh-cosh width=1}
(a) Il coseno iperbolico (la forma a U) e il seno iperbolico su $[-2.2, 2.2]$. Per $x$ grande entrambi sono vicini a $e^x/2$ (tratteggiato), poiché differiscono da esso di $\pm e^{-x}/2$. (b) Il punto $(\cosh t, \sinh t)$ percorre il ramo destro dell'iperbole $x^2 - y^2 = 1$; il punto per $t = 1$ è $(1.5431, 1.1752)$. Gli asintoti $y = \pm x$ sono tratteggiati.
:::

Alcuni valori: $\cosh 1 = 1.5430806$, $\sinh 1 = 1.1752012$, $\cosh 2 = 3.7621957$. Una catena appesa prende la forma del grafico di $\cosh$, riscalato; le funzioni iperboliche tornano nel Capitolo 17, come soluzioni di $y'' = y$, accanto alle soluzioni $\sin$ e $\cos$ di $y'' = -y$.

L'inversa di $\sinh$ ha una formula esplicita. Per risolvere $\sinh x = y$, poni $u = e^x > 0$. Allora $u - 1/u = 2y$, quindi $u^2 - 2yu - 1 = 0$, e la radice positiva è $u = y + \sqrt{y^2 + 1}$. Quindi
$$ \operatorname{arsinh} y = \ln\big(y + \sqrt{y^2 + 1}\big) , $$ {#eq:elem-arsinh}
per esempio $\operatorname{arsinh} 1 = \ln(1 + \sqrt 2) = 0.8813736$. L'inversa del seno non ha una formula analoga in termini di $\exp$ e $\ln$ sulla retta reale.

::: check chk:elem-hyperbolic
1. Dimostra che $\tanh x = \sinh x / \cosh x$ soddisfa $\tanh' = 1 - \tanh^2$, e trova i suoi limiti per $\pm\infty$.
2. Calcola esattamente $\cosh(\ln 2)$ e $\sinh(\ln 2)$.
3. Trova la derivata di $\operatorname{arsinh} y$ dall'@eq:elem-arsinh, e confrontala con il @thm:inverse-derivative.
:::
