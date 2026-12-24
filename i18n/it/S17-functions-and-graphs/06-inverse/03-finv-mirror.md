---
title: "Il grafico dell'inversa"
source: content/S17-functions-and-graphs/06-inverse/03-finv-mirror.md
source_hash: "a9333dfb"
translator: agent
reviewed_by: ""
---

L'inversa scambia ingressi e uscite. Sul grafico, scambia le due coordinate di ogni punto. In questa sezione vediamo che questo scambio è una simmetria rispetto alla retta $y = x$, e lo usiamo per disegnare il grafico di $f^{-1}$ senza una formula.

## Scambiare le coordinate

::: proposition prop:finv-swap (I punti dell'inversa)
Sia $f$ iniettiva. Un punto $(a, b)$ appartiene al grafico di $f$ esattamente quando il punto $(b, a)$ appartiene al grafico di $f^{-1}$.
:::

::: proof
Il punto $(a, b)$ appartiene al grafico di $f$ esattamente quando $a$ è nel dominio di $f$ e $f(a) = b$. Per la @def:finv-inverse, ciò vale esattamente quando $b$ è nel dominio di $f^{-1}$ e $f^{-1}(b) = a$, cioè quando $(b, a)$ appartiene al grafico di $f^{-1}$.
:::

Ad esempio, $f(x) = 2x + 3$ ha $f(1) = 5$, quindi $(1, 5)$ sta sul suo grafico. Allora $(5, 1)$ sta sul grafico di $f^{-1}(x) = \frac{x - 3}{2}$, e infatti $\frac{5 - 3}{2} = 1$.

Il simmetrico di un punto $P$ rispetto a una retta $\ell$ è il punto $P'$ tale che $\ell$ è l'asse del segmento $PP'$. Se $P$ sta su $\ell$, allora $P' = P$. Il Capitolo 2 ha usato le simmetrie rispetto agli assi, dove $(a, b)$ va in $(a, -b)$ oppure $(-a, b)$. Ora ci serve la simmetria rispetto alla retta obliqua $y = x$.

::: theorem thm:finv-mirror (La simmetria rispetto alla retta y = x)
Il simmetrico del punto $(a, b)$ rispetto alla retta $y = x$ è il punto $(b, a)$. Quindi il grafico di $f^{-1}$ è il simmetrico del grafico di $f$ rispetto alla retta $y = x$.
:::

::: proof
Se $a = b$, il punto sta sulla retta, e $(b, a) = (a, b)$ è simmetrico di sé stesso. Sia $a \ne b$. Il punto medio del segmento da $(a, b)$ a $(b, a)$ è $\left(\frac{a + b}{2}, \frac{a + b}{2}\right)$, e sta sulla retta $y = x$. La pendenza del segmento è $\frac{a - b}{b - a} = -1$, e la pendenza della retta $y = x$ è 1. Il prodotto delle pendenze è $-1$, quindi il segmento è perpendicolare alla retta, per S14, Capitolo 5. Quindi la retta $y = x$ è l'asse del segmento, e $(b, a)$ è il simmetrico di $(a, b)$. La seconda frase del teorema segue dalla @prop:finv-swap.
:::

La @fig:finv-mirror mostra le rette $y = 2x + 3$ e $y = \frac{x - 3}{2}$. I punti $(1, 5)$ e $(5, 1)$ sono simmetrici, come pure $(-1, 1)$ e $(1, -1)$. Le due rette si incontrano in $(-3, -3)$, sull'asse di simmetria.

::: figure fig:finv-mirror {fig=s17-finv-mirror width=0.7}
I grafici di $f(x) = 2x + 3$ (tratto pieno) e $f^{-1}(x) = \frac{x - 3}{2}$ (tratteggiato) sono simmetrici rispetto alla retta $y = x$ (tratteggiata sottile). Il punto $(1, 5)$ va in $(5, 1)$, e il punto comune $(-3, -3)$ sta sull'asse di simmetria.
:::

Per disegnare il grafico di $f^{-1}$, segna alcuni punti $(a, b)$ del grafico di $f$, scambia le loro coordinate e unisci i nuovi punti nello stesso ordine. Una parte ripida del grafico di $f$ diventa una parte piatta del grafico di $f^{-1}$. Una retta con pendenza $m \ne 0$ diventa una retta con pendenza $\frac1m$: nella @fig:finv-mirror le pendenze sono 2 e $\frac12$.

::: example ex:finv-cube-graph (La radice cubica)
Il grafico di $y = \sqrt[3]{x}$ è il simmetrico del grafico di $y = x^3$, come nella @fig:finv-cube. I punti $(2, 8)$ e $\left(\frac12, \frac18\right)$ della cubica danno i punti $(8, 2)$ e $\left(\frac18, \frac12\right)$ della radice cubica. Vicino all'origine la cubica è piatta, quindi lì la radice cubica è ripida. I grafici si incontrano in $(-1, -1)$, $(0, 0)$ e $(1, 1)$, dove $x^3 = x$.
:::

::: figure fig:finv-cube {fig=s17-finv-cube width=0.6}
I grafici di $y = x^3$ (tratto pieno) e $y = \sqrt[3]{x}$ (tratteggiato), simmetrici rispetto alla retta $y = x$ (tratteggiata sottile). Si incontrano in $(-1, -1)$, $(0, 0)$ e $(1, 1)$.
:::

## Proprietà che la simmetria conserva

La simmetria trasmette alcune proprietà da $f$ a $f^{-1}$.

::: proposition prop:finv-increasing (L'inversa di una funzione crescente)
Se $f$ è crescente, allora $f^{-1}$ è crescente. Se $f$ è decrescente, allora $f^{-1}$ è decrescente.
:::

::: proof
Sia $f$ crescente, e siano $y_1 < y_2$ nel dominio di $f^{-1}$. Poniamo $x_1 = f^{-1}(y_1)$ e $x_2 = f^{-1}(y_2)$, quindi $f(x_1) = y_1$ e $f(x_2) = y_2$. Se $x_1 \ge x_2$, allora $f(x_1) \ge f(x_2)$: per $x_1 = x_2$ i valori sono uguali, e per $x_1 > x_2$ la funzione è crescente. Ne segue $y_1 \ge y_2$, che è falso. Quindi $x_1 < x_2$. La dimostrazione per le funzioni decrescenti è la stessa con le disuguaglianze tra i valori invertite.
:::

I grafici di $f$ e $f^{-1}$ nella @fig:finv-mirror e nella @fig:finv-cube si incontrano solo sulla retta $y = x$. Per le funzioni crescenti ciò è sempre vero.

::: proposition prop:finv-meet (Dove i grafici si incontrano)
Sia $f$ crescente. Allora $f(a) = f^{-1}(a)$ esattamente quando $f(a) = a$. Quindi i grafici di $f$ e $f^{-1}$ si incontrano solo in punti della retta $y = x$.
:::

::: proof
Se $f(a) = a$, allora $f^{-1}(a) = a$ per la @def:finv-inverse, quindi $f(a) = f^{-1}(a)$. Viceversa, sia $f(a) = f^{-1}(a) = b$. Allora $f(b) = a$. Se $a < b$, allora $f(a) < f(b)$ poiché $f$ è crescente, cioè $b < a$, il che è falso. Se $b < a$, allora $f(b) < f(a)$, cioè $a < b$, falso anche questo. Quindi $a = b$, e $f(a) = a$.
:::

Quindi per una $f$ crescente, l'equazione $f(x) = f^{-1}(x)$ equivale all'equazione più semplice $f(x) = x$. Le soluzioni sono i punti fissi del Capitolo 5.

::: pitfall pit:finv-meet-off (Con una funzione decrescente i grafici possono incontrarsi fuori dalla retta)
La @prop:finv-meet richiede una funzione crescente. Sia $f(x) = -x^3$. È decrescente, e $f^{-1}(x) = -\sqrt[3]{x}$. Qui $f(1) = -1$ e $f^{-1}(1) = -1$, quindi i grafici si incontrano in $(1, -1)$, che non sta sulla retta $y = x$. Allo stesso modo si incontrano in $(-1, 1)$, e anche in $(0, 0)$ sulla retta. La @fig:finv-meet mostra i tre punti comuni.
:::

::: figure fig:finv-meet {fig=s17-finv-meet width=0.6}
I grafici di $y = -x^3$ (tratto pieno) e $y = -\sqrt[3]{x}$ (tratteggiato) si incontrano in $(-1, 1)$, $(0, 0)$ e $(1, -1)$. Due di questi punti sono fuori dalla retta $y = x$ (tratteggiata sottile).
:::

::: check chk:finv-mirror
1. I punti $(0, 2)$, $(1, 3)$ e $(3, 11)$ appartengono al grafico di una funzione iniettiva $f$. Indica tre punti del grafico di $f^{-1}$.
2. Il grafico di $f$ è la retta per $(0, -2)$ con pendenza 4. Trova la pendenza e un punto del grafico di $f^{-1}$, e una formula per $f^{-1}$.
3. Sia $f(x) = x^3 + x - 8$. Senza una formula per $f^{-1}$, trova il punto in cui i grafici di $f$ e $f^{-1}$ si incontrano.
:::
