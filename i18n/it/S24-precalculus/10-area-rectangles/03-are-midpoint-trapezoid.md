---
title: "Somme migliori: punti medi e trapezi"
source: content/S24-precalculus/10-area-rectangles/03-are-midpoint-trapezoid.md
source_hash: "e5b144ba"
translator: agent
reviewed_by: ""
---

Le somme sinistra e destra hanno errori dell'ordine di $\frac1n$. Per tre decimali corretti servono circa mille strisce. Con due piccole modifiche si fa molto meglio: prendere l'altezza di ogni rettangolo nel punto medio della sua striscia, oppure sostituire ogni rettangolo con un trapezio sotto una corda.

## Due nuove somme

Teniamo la notazione della @sec:are-rectangles: $n$ strisce di larghezza $\Delta x = \frac{b - a}{n}$ e punti $x_k = a + k\,\Delta x$. Il punto medio del $k$-esimo intervallo $[x_{k-1}, x_k]$ è $m_k = \frac{x_{k-1} + x_k}{2}$.

::: definition def:are-better-sums (Somme dei punti medi e dei trapezi)
La **somma dei punti medi** di $f$ su $[a, b]$ con $n$ strisce è
$$ M_n = \Delta x \big(f(m_1) + f(m_2) + \dots + f(m_n)\big) = \Delta x \sum_{k=1}^{n} f(m_k). $$
La **somma dei trapezi** sostituisce ogni striscia con il trapezio sotto la corda da $(x_{k-1}, f(x_{k-1}))$ a $(x_k, f(x_k))$:
$$ T_n = \sum_{k=1}^{n} \frac{f(x_{k-1}) + f(x_k)}{2}\,\Delta x. $$
:::

La @fig:are-midpoint mostra la somma dei punti medi, e la @fig:are-trapezoid la somma dei trapezi. Nella somma dei punti medi, il pezzo che sporge da una parte del punto medio compensa quasi esattamente il vuoto dall'altra parte. Nella somma dei trapezi, le corde seguono la curva molto più da vicino dei lati superiori piatti dei rettangoli.

::: figure fig:are-midpoint {fig=s24-are-midpoint width=0.42}
La somma dei punti medi di $x^2$ su $[0, 1]$ con quattro strisce. L'altezza di ogni rettangolo è l'altezza della curva nel punto indicato al centro della striscia. A sinistra di ogni punto il rettangolo sporge sopra la curva, e a destra lascia un vuoto.
:::

::: figure fig:are-trapezoid {fig=s24-are-trapezoid width=0.42}
La somma dei trapezi di $x^2$ su $[0, 1]$ con quattro strisce. Le corde uniscono i punti della curva in $0, \frac14, \frac12, \frac34, 1$, e la regione sotto le corde è suddivisa in quattro trapezi.
:::

L'area di un trapezio è la media dei due lati paralleli per la larghezza, e questo dà i termini di $T_n$. Ogni valore estremo $f(x_k)$ con $0 < k < n$ appartiene a due trapezi vicini, mentre $f(a)$ e $f(b)$ appartengono ciascuno a uno solo. Raggruppando i termini,
$$ T_n = \Delta x\left(\tfrac12 f(x_0) + f(x_1) + f(x_2) + \dots + f(x_{n-1}) + \tfrac12 f(x_n)\right) = \frac{L_n + R_n}{2}. $$
L'ultima forma dice che la somma dei trapezi è la media delle somme sinistra e destra. Quando si hanno già $L_n$ e $R_n$, $T_n$ si ottiene senza altro lavoro.

::: pitfall pit:are-trapezoid-ends (Gli estremi contano la metà)
Nella somma dei trapezi, i due valori agli estremi $f(a)$ e $f(b)$ hanno peso $\frac12$, e tutti gli altri hanno peso 1. Con peso 1 anche agli estremi, la somma sarebbe troppo grande di $\frac{f(a) + f(b)}{2}\,\Delta x$. Inoltre, $M_n$ non è la media di $L_n$ e $R_n$: usa i valori nei punti medi, che nessuna delle due usa.
:::

::: example ex:are-four-sums (Tutte e quattro le somme per la parabola)
Per $x^2$ su $[0, 1]$ con $n = 4$, i punti medi sono $\frac18, \frac38, \frac58, \frac78$, quindi
$$ M_4 = \frac14 \cdot \frac{1 + 9 + 25 + 49}{64} = \frac{84}{256} = \frac{21}{64} = 0.328\,125, \qquad T_4 = \frac{L_4 + R_4}{2} = \frac{22}{64} = 0.343\,75. $$
L'area è $\frac13 = 0.333\,33\ldots$. Gli errori sono $0.115$ per $L_4$, $0.135$ per $R_4$, $0.0104$ per $T_4$ e $0.0052$ per $M_4$. Le nuove somme usano quattro o cinque valori della funzione, quasi come le vecchie, e sono più di dieci volte più precise.
:::

## Errori esatti per la parabola

Per $x^2$ su $[0, 1]$ possiamo calcolare entrambe le nuove somme per ogni $n$, e vedere come gli errori diminuiscono.

::: proposition prop:are-parabola-errors (Gli errori della parabola)
Per $f(x) = x^2$ su $[0, 1]$ e per ogni $n$,
$$ T_n = \frac13 + \frac{1}{6n^2} \qquad \text{e} \qquad M_n = \frac13 - \frac{1}{12n^2}. $$
:::

::: proof
Dalla dimostrazione del @thm:are-powers con $b = 1$ si ha $L_n = \frac{(n - 1)(2n - 1)}{6n^2}$ e $R_n = \frac{(n + 1)(2n + 1)}{6n^2}$. Quindi
$$ T_n = \frac{L_n + R_n}{2} = \frac{(2n^2 - 3n + 1) + (2n^2 + 3n + 1)}{12n^2} = \frac{4n^2 + 2}{12n^2} = \frac13 + \frac{1}{6n^2}. $$
I punti medi sono $m_k = \frac{2k - 1}{2n}$, quindi $M_n = \frac{1}{n} \sum_{k=1}^{n} \frac{(2k - 1)^2}{4n^2}$. La somma dei primi $n$ quadrati dispari è la somma di tutti i quadrati fino a $(2n)^2$ meno i quadrati pari $4 \cdot 1^2, 4 \cdot 2^2, \dots, 4n^2$. Per il @thm:sqc-squares,
$$ \sum_{k=1}^{n} (2k - 1)^2 = \frac{2n(2n + 1)(4n + 1)}{6} - 4 \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{2n(2n + 1)(2n - 1)}{6} = \frac{4n^3 - n}{3}. $$
Quindi $M_n = \frac{4n^3 - n}{12n^3} = \frac13 - \frac{1}{12n^2}$.
:::

Gli errori delle nuove somme diminuiscono come $\frac{1}{n^2}$, non come $\frac1n$. Se raddoppi il numero di strisce, l'errore diventa un quarto. Se lo moltiplichi per dieci, l'errore diventa cento volte più piccolo. Per un errore inferiore a $0.001$, la somma dei trapezi richiede $\frac{1}{6n^2} < 0.001$, quindi $n \ge 13$, e la somma dei punti medi richiede $n \ge 10$. La somma sinistra richiedeva $n = 1000$.

Le formule dicono anche altro. L'errore della somma dei trapezi è il doppio di quello della somma dei punti medi, con segno opposto. Quindi la combinazione $\frac{2M_n + T_n}{3}$ ha errore $\frac{2}{3}\left(-\frac{1}{12n^2}\right) + \frac13 \cdot \frac{1}{6n^2} = 0$: dà esattamente $\frac13$, per ogni $n$. Questa combinazione si chiama *regola di Simpson*, e l'@exr:are-simpson mostra che è esatta per ogni polinomio di terzo grado.

## Rette e curve piegate

Perché le nuove somme sono così buone? Perché su un tratto rettilineo del grafico non sbagliano affatto.

::: proposition prop:are-lines (Nessun errore per una retta)
Sia $f(x) = px + q$, con $f \ge 0$ su $[a, b]$. Allora $M_n = T_n = A$ per ogni $n$.
:::

::: proof
Sotto una retta, ogni striscia è un trapezio, quindi la sua area è il termine $\frac{f(x_{k-1}) + f(x_k)}{2}\,\Delta x$ di $T_n$. Sommando si ottiene $T_n = A$. Per una retta, l'altezza nel punto medio è la media delle altezze agli estremi: $f(m_k) = p \cdot \frac{x_{k-1} + x_k}{2} + q = \frac{f(x_{k-1}) + f(x_k)}{2}$. Quindi ogni termine di $M_n$ è uguale al termine di $T_n$, e $M_n = T_n$.
:::

Un grafico liscio, su un tratto breve, sembra quasi una retta, quindi su ogni striscia le nuove somme commettono solo un piccolo errore. Le somme sinistra e destra commettono un errore anche per una retta. Su ogni striscia il loro errore è un triangolo con base $\Delta x$ e altezza $f(x_k) - f(x_{k-1})$, e queste altezze hanno somma $f(b) - f(a)$. Quindi l'errore totale è circa $\frac12\big(f(b) - f(a)\big)\Delta x$, che diminuisce come $\frac1n$. Gli errori di $M_n$ e $T_n$ vengono solo dalla curvatura del grafico, e contengono un fattore $\Delta x$ in più.

Anche la curvatura determina il segno. I grafici di $x^2$ e $\frac1x$ hanno la concavità verso l'alto, come una ciotola. Allora le corde stanno sopra il grafico, e $T_n$ è troppo grande. E $M_n$ è troppo piccolo: il rettangolo del punto medio ha la stessa area del trapezio sotto la retta tangente al grafico nel punto medio, e questa retta sta sotto la ciotola. Quindi per questi grafici $M_n \le A \le T_n$. Per un grafico con la concavità verso il basso, come $\sqrt x$, l'ordine si inverte.

::: example ex:are-ln-errors (Somme migliori per ln 2)
Per $\frac1x$ su $[1, 2]$ con $n = 4$, gli errori sono $0.066$ per la somma sinistra, $0.0039$ per la somma dei trapezi e $0.0019$ per la somma dei punti medi. Con $n = 8$ sono $0.032$, $0.000\,98$ e $0.000\,49$. L'errore della somma sinistra si dimezza, mentre gli altri due diventano un quarto. La somma $M_{10} = 0.692\,835$ dà $\ln 2$ con tre decimali, cosa che la somma sinistra non fa prima di $n = 500$.
:::

La @fig:are-errors mostra i tre errori per $n = 1, \dots, 12$. Quelli delle somme sinistre scendono lentamente verso l'asse, mentre gli altri due lo raggiungono in pochi passi.

::: figure fig:are-errors {fig=s24-are-errors width=0.8}
Gli errori delle somme sinistra, dei trapezi e dei punti medi per l'area $\ln 2$ sotto $\frac1x$ da 1 a 2, in funzione del numero $n$ di strisce. Gli errori della somma sinistra diminuiscono come $\frac{1}{4n}$, e gli altri due come $\frac{1}{16n^2}$ e $\frac{1}{32n^2}$.
:::

::: check chk:are-midpoint-trapezoid
1. Calcola $M_2$ e $T_2$ per $f(x) = x^3$ su $[0, 2]$, e confronta con l'area 4.
2. Una tabella dà $f(0) = 3$, $f(1) = 5$, $f(2) = 6$, $f(3) = 6$, $f(4) = 4$. Calcola $T_4$ su $[0, 4]$.
3. Usa la @prop:are-parabola-errors per trovare il più piccolo $n$ per cui $M_n$ per $x^2$ su $[0, 1]$ dista da $\frac13$ meno di $10^{-6}$.
4. Perché la somma dei punti medi di $f(x) = 2x + 1$ su $[0, 5]$ con una sola striscia è già l'area esatta? Calcolala.
:::
