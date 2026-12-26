---
title: Integrali impropri e integrale di Lebesgue
source: content/N2-multivariable-calculus/10-multiple-integrals/08-mult-improper.md
source_hash: "2aeeb753"
translator: agent
reviewed_by: ""
---

L'integrale di questo capitolo richiede una funzione limitata su un insieme limitato. Come in N1 (@def:improper-integral), possiamo andare oltre con i limiti. Lo facciamo solo per funzioni non negative, dove è sicuro, e solo brevemente.

## Integrali impropri

Sia $f \ge 0$ continua su $\mathbb{R}^2$. Gli integrali di $f$ sui quadrati $Q_a = [-a, a]^2$ crescono con $a$. Se restano limitati, hanno un limite per $a \to \infty$, e definiamo
$$ \iint_{\mathbb{R}^2} f \, dA = \lim_{a \to \infty} \iint_{Q_a} f \, dA . $$
I dischi danno lo stesso limite. Il disco $D_a$ di raggio $a$ centrato nell'origine è contenuto in $Q_a$, e $Q_a$ è contenuto in $D_{a\sqrt2}$. Poiché $f \ge 0$,
$$ \iint_{D_a} f \, dA \le \iint_{Q_a} f \, dA \le \iint_{D_{a\sqrt2}} f \, dA , $$
quindi gli integrali sui dischi e sui quadrati hanno lo stesso limite, oppure entrambi tendono a infinito. Lo stesso ragionamento funziona per due qualsiasi famiglie crescenti di regioni che riempiono il piano, ciascuna contenuta in una regione dell'altra famiglia.

::: example ex:mult-gaussian (La gaussiana sul piano)
Sia $f(x, y) = e^{-x^2 - y^2} = e^{-x^2} e^{-y^2}$. Sul quadrato $Q_a$, l'@ex:mult-product dà
$$ \iint_{Q_a} e^{-x^2 - y^2} \, dA = \Big( \int_{-a}^a e^{-x^2} \, dx \Big)^2 \to \big( \sqrt{\pi} \big)^2 = \pi , $$
per l'integrale gaussiano di N1 (@thm:gaussian-integral). Quindi $\iint_{\mathbb{R}^2} e^{-x^2 - y^2} \, dA = \pi$. Il Capitolo 11 calcola lo stesso integrale sui dischi $D_a$ in coordinate polari, dove è facile, e così fornisce una seconda dimostrazione che $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$.
:::

Limiti dello stesso tipo servono per una funzione non limitata in un punto. Per esempio, per $f(x, y) = (x^2 + y^2)^{-p/2}$ sul disco unitario privo dell'origine, si esclude un piccolo disco $D_\varepsilon$ e si fa tendere $\varepsilon \to 0$. Il Capitolo 11 mostra che il limite è finito esattamente quando $p < 2$.

::: pitfall pit:mult-improper-sign
Per funzioni di entrambi i segni, il limite può dipendere dalle regioni che usiamo, e gli integrali iterati possono differire, come ha mostrato il @pit:mult-fubini-unbounded. Il caso sicuro è una funzione il cui valore assoluto ha un integrale improprio finito. In tal caso l'integrale improprio della funzione stessa non dipende dalle regioni, e gli integrali iterati coincidono. Nel @pit:mult-fubini-unbounded il valore assoluto ha un integrale infinito vicino all'origine.
:::

## Che cosa cambia con l'integrale di Lebesgue

L'integrale di questo capitolo è l'integrale di Riemann in più variabili. È sufficiente per funzioni continue su regioni con un bordo sottile, e per questo volume. Ma ha limiti che contano in analisi e in probabilità, e l'integrale di Lebesgue li elimina. Il volume N6, *Misura*, lo costruisce. Ecco che cosa cambia.

::: remark rem:mult-lebesgue (L'integrale di Lebesgue)
Lebesgue misura insiemi con un numero numerabile di scatole invece di un numero finito. Ogni insieme di misura nulla (@rem:mult-measure-zero) è trascurabile, quindi la funzione che vale 1 nei punti razionali del quadrato ha integrale 0. Più insiemi hanno un volume, e più funzioni sono integrabili. La funzione sopra è un esempio: è limitata, ma non è continua in nessun punto del quadrato, quindi per il criterio dell'@rem:mult-measure-zero non ha integrale in senso di Riemann. I limiti si comportano bene: se $f_k \to f$ in ogni punto e $|f_k| \le g$ con $\int g$ finito, allora $\int f_k \to \int f$. Le funzioni non limitate e gli insiemi non limitati non richiedono limiti separati. Il teorema di Fubini vale per ogni funzione integrabile su $\mathbb{R}^{m+k}$, e il teorema di Tonelli consente qualsiasi ordine per funzioni non negative. Mathlib usa questo integrale. Lì, il teorema di Fubini è `MeasureTheory.integral_prod`, e il cambio d'ordine è `MeasureTheory.integral_integral_swap`. Per funzioni continue su scatole, entrambi gli integrali danno lo stesso numero, quindi ogni calcolo di questo capitolo resta valido.
:::

::: check chk:mult-improper
1. Usa $\iint_{\mathbb{R}^2} e^{-x^2 - y^2} \, dA = \pi$ per trovare $\iint_{\mathbb{R}^2} e^{-(x^2 + 4y^2)} \, dA$.
2. Dimostra che $\iint_{[1,\infty)^2} \frac{dA}{x^2 y^2}$ è finito e trova il suo valore.
:::
