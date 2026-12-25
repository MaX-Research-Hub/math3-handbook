---
title: "Aree esatte dalle somme"
source: content/S24-precalculus/10-area-rectangles/02-are-sums.md
source_hash: "32ea1c4f"
translator: agent
reviewed_by: ""
---

La tabella della @sec:are-rectangles suggerisce che l'area sotto $x^2$ da 0 a 1 sia $\frac13$. Una tabella non può dimostrarlo, come avverte il Capitolo 8. Ma per $x^2$ le somme $L_n$ e $R_n$ hanno una formula, grazie alla somma dei quadrati di S20, e poi i limiti del Capitolo 8 concludono il lavoro.

## L'area sotto una potenza

Le somme dei primi $n$ numeri interi, dei loro quadrati e dei loro cubi sono, per la @prop:gau-first-n, il @thm:sqc-squares e il @thm:sqc-cubes,
$$ \sum_{k=1}^{n} k = \frac{n(n + 1)}{2}, \qquad \sum_{k=1}^{n} k^2 = \frac{n(n + 1)(2n + 1)}{6}, \qquad \sum_{k=1}^{n} k^3 = \left(\frac{n(n + 1)}{2}\right)^2. $$

::: theorem thm:are-powers (Le aree sotto x, x al quadrato e x al cubo)
Sia $b > 0$. Le aree sotto $x$, $x^2$ e $x^3$ da 0 a $b$ sono
$$ \frac{b^2}{2}, \qquad \frac{b^3}{3} \qquad \text{e} \qquad \frac{b^4}{4}. $$
:::

::: proof
Dimostriamo il caso di mezzo. Sia $A$ l'area sotto $x^2$ da 0 a $b$. Con $n$ strisce, $\Delta x = \frac{b}{n}$ e $x_k = \frac{kb}{n}$. La somma destra è
$$ R_n = \frac{b}{n} \sum_{k=1}^{n} \frac{k^2 b^2}{n^2} = \frac{b^3}{n^3} \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{b^3}{6}\left(1 + \frac1n\right)\left(2 + \frac1n\right). $$
La somma sinistra ha i termini per $k = 0, \dots, n - 1$. Il suo primo termine è $f(0)\,\Delta x = 0$, quindi è la somma destra priva del suo ultimo termine $\frac{b}{n} \cdot b^2$:
$$ L_n = R_n - \frac{b^3}{n} = \frac{b^3}{6}\left(1 - \frac1n\right)\left(2 - \frac1n\right). $$
L'ultimo passo è un breve calcolo: entrambi i membri sono uguali a $\frac{b^3}{6}\left(2 - \frac3n + \frac{1}{n^2}\right)$. Poiché $\frac1n \to 0$, le regole del @thm:sql-rules danno
$$ L_n \to \frac{b^3}{6} \cdot 1 \cdot 2 = \frac{b^3}{3} \qquad \text{e} \qquad R_n \to \frac{b^3}{3}. $$
Per la @prop:are-between, $L_n \le A \le R_n$ per ogni $n$. La successione costante $A, A, A, \dots$ è compresa tra due successioni con limite $\frac{b^3}{3}$, quindi per il @thm:sql-squeeze il suo limite, che è $A$, è uguale a $\frac{b^3}{3}$.

Per $x^3$ gli stessi passi danno $R_n = \frac{b^4}{n^4} \cdot \frac{n^2(n + 1)^2}{4} = \frac{b^4}{4}\left(1 + \frac1n\right)^2 \to \frac{b^4}{4}$, e $L_n = R_n - \frac{b^4}{n} \to \frac{b^4}{4}$. Per $x$ la regione è un triangolo con base $b$ e altezza $b$, e le somme danno la stessa risposta $\frac{b^2}{2}$ (@exr:are-line).
:::

Quindi l'area colorata della @fig:are-opening è esattamente $\frac13$: la parabola occupa un terzo del quadrato unitario, e la regione sopra di essa due terzi. Lo schema del teorema è evidente: l'area sotto $x^m$ da 0 a $b$ è $\frac{b^{m+1}}{m + 1}$ per $m = 1, 2, 3$. Vale per ogni $m$ intero positivo, e l'@exr:are-fourth lo dimostra per $m = 4$.

Le aree sugli altri intervalli si trovano con la regola per cui le aree dei pezzi si sommano. La regione sotto $x^2$ da 0 a 2 è formata dalla regione da 0 a 1 e dalla regione da 1 a 2. Quindi l'area da 1 a 2 è $\frac83 - \frac13 = \frac73$. Allo stesso modo, per $0 \le a < b$,
$$ \text{l'area sotto } x^2 \text{ da } a \text{ a } b \text{ è } \frac{b^3 - a^3}{3}. $$
La parabola è simmetrica rispetto all'asse $y$, quindi l'area sotto $x^2$ da $-1$ a $0$ è uguale all'area da 0 a 1, che è $\frac13$. Quindi la formula $\frac{b^3 - a^3}{3}$ vale per ogni $a < b$, anche quando $a$ è negativo (@exr:are-negative).

## Il segmento parabolico di Archimede

Una retta che taglia una parabola in due punti ne stacca un *segmento parabolico*: la regione compresa tra la corda e l'arco della parabola. Archimede ne trovò l'area con un lungo ragionamento a triangoli. Con la formula per l'area sotto $x^2$ la otteniamo in poche righe.

::: proposition prop:are-archimedes (Il teorema di Archimede)
Sia $a < b$, e consideriamo il segmento parabolico staccato da $y = x^2$ con la corda da $(a, a^2)$ a $(b, b^2)$. Il segmento parabolico ha area $\frac{(b - a)^3}{6}$. Il triangolo i cui vertici sono gli estremi della corda e il punto della parabola in $m = \frac{a + b}{2}$ ha area $\frac{(b - a)^3}{8}$. Quindi il segmento è $\frac43$ del triangolo.
:::

::: proof
La regione sotto la corda da $a$ a $b$ è un trapezio con lati paralleli $a^2$ e $b^2$ e ampiezza $b - a$. Il segmento è questo trapezio meno la regione sotto la parabola. Quindi la sua area è
$$ \frac{(b - a)(a^2 + b^2)}{2} - \frac{b^3 - a^3}{3} = (b - a)\left(\frac{a^2 + b^2}{2} - \frac{a^2 + ab + b^2}{3}\right) = (b - a) \cdot \frac{a^2 - 2ab + b^2}{6} = \frac{(b - a)^3}{6}, $$
dove abbiamo usato $b^3 - a^3 = (b - a)(a^2 + ab + b^2)$. Per il triangolo, la retta verticale $x = m$ incontra la corda all'altezza $\frac{a^2 + b^2}{2}$, la media delle due altezze agli estremi, e incontra la parabola all'altezza $m^2 = \frac{(a + b)^2}{4}$. Il segmento verticale tra loro ha lunghezza
$$ \frac{a^2 + b^2}{2} - \frac{(a + b)^2}{4} = \frac{2a^2 + 2b^2 - a^2 - 2ab - b^2}{4} = \frac{(b - a)^2}{4}. $$
Divide il triangolo in due triangoli con questo lato in comune. Le loro altezze, misurate in orizzontale, sono $m - a$ e $b - m$, che sommate danno $b - a$. Quindi il triangolo ha area $\frac12 \cdot \frac{(b - a)^2}{4} \cdot (b - a) = \frac{(b - a)^3}{8}$. Infine $\frac{(b - a)^3}{6} = \frac43 \cdot \frac{(b - a)^3}{8}$.
:::

La @fig:are-parabola mostra il caso $a = -1$ e $b = 2$. Il trapezio sotto la corda ha area $\frac{3(1 + 4)}{2} = \frac{15}{2}$, la regione sotto la parabola ha area $\frac{8 - (-1)}{3} = 3$, e il segmento ha area $\frac{15}{2} - 3 = \frac92 = \frac{3^3}{6}$. L'area del segmento dipende dall'ampiezza $b - a$ e da nient'altro. Una corda di ampiezza 3 stacca sempre un'area di $\frac92$, dovunque si trovi sulla parabola.

::: figure fig:are-parabola {fig=s24-are-parabola width=0.45}
Il segmento parabolico staccato da $y = x^2$ con la corda da $(-1, 1)$ a $(2, 4)$. Il triangolo tratteggiato ha il suo terzo vertice sulla parabola in $x = \frac12$. Il segmento ha area $\frac92$, il triangolo $\frac{27}{8}$, e $\frac92 = \frac43 \cdot \frac{27}{8}$.
:::

## L'area sotto 1/x

Le somme di potenze hanno dato formule esatte. Per $f(x) = \frac1x$ su $[1, 2]$ non esiste una formula così per $\sum \frac{1}{1 + k/n}$, ma le somme determinano comunque l'area. La funzione decresce, quindi per la @prop:are-between, $R_n \le A \le L_n$, e con lo stesso ragionamento della @prop:are-gap lo scarto è $\frac{(1 - \frac12) \cdot 1}{n} = \frac{1}{2n}$. La @fig:are-one-over-x mostra le somme per $n = 5$.

::: figure fig:are-one-over-x {fig=s24-are-one-over-x width=0.5}
La regione sotto $y = \frac1x$ da 1 a 2 con cinque strisce. I rettangoli colorati formano la somma destra $R_5 = 0.6456$, e quelli solo contornati la somma sinistra $L_5 = 0.7456$.
:::

Un foglio di calcolo dà di più:

| $n$ | $R_n$ | $L_n$ |
|---:|---:|---:|
| 5 | 0.645\,635 | 0.745\,635 |
| 10 | 0.668\,771 | 0.718\,771 |
| 100 | 0.690\,653 | 0.695\,653 |
| 1000 | 0.692\,897 | 0.693\,397 |

Quindi l'area è compresa tra $0.6928$ e $0.6934$. La calcolatrice dà $\ln 2 = 0.693\,147\ldots$, il logaritmo naturale di S18. Non è un caso.

::: proposition prop:are-stretch (Dilatare la regione sotto 1/x)
Sia $c > 0$ e $t > 1$. L'area sotto $\frac1x$ da $c$ a $ct$ è uguale all'area sotto $\frac1x$ da 1 a $t$.
:::

::: proof
Prendiamo le somme destre di entrambe le regioni con $n$ strisce. Per la regione da 1 a $t$, l'ampiezza è $\Delta x = \frac{t - 1}{n}$ e i punti sono $x_k = 1 + k\,\Delta x$. Per la regione da $c$ a $ct$, l'ampiezza è $c\,\Delta x$ e i punti sono $c x_k$. Il $k$-esimo rettangolo della seconda somma ha area
$$ \frac{1}{c x_k} \cdot c\,\Delta x = \frac{1}{x_k}\,\Delta x, $$
la stessa del $k$-esimo rettangolo della prima somma. Quindi le due somme destre sono uguali per ogni $n$, e lo sono anche le due somme sinistre. Entrambe le aree sono comprese tra gli stessi due numeri, il cui scarto $\frac{(1 - 1/t)(t - 1)}{n}$ tende a 0. Quindi le due aree sono uguali.
:::

In un disegno la dilatazione è chiara: moltiplica tutte le larghezze per $c$ e tutte le altezze per $\frac1c$, e nessuna area cambia. Ora chiama $F(t)$ l'area sotto $\frac1x$ da 1 a $t$. La regione da 1 a $st$ è formata dalla regione da 1 a $s$ e dalla regione da $s$ a $st$, e per la @prop:are-stretch la seconda ha area $F(t)$. Quindi
$$ F(st) = F(s) + F(t). $$
È la proprietà del prodotto dei logaritmi (@thm:logl-product). Per esempio $F(4) = 2F(2) = 1.386$, e infatti $\ln 4 = 1.386\,29\ldots$. Nell'N1 dimostriamo che $F(t) = \ln t$ per ogni $t > 1$: l'area sotto $\frac1x$ da 1 a $e$ è esattamente 1. Qui lo accettiamo, sulla base delle tabelle, e lo usiamo nella @sec:are-area-function.

::: check chk:are-sums
1. Trova l'area sotto $x^2$ da 0 a 3, e da 2 a 3.
2. Trova l'area sotto $x^3$ da 1 a 2.
3. Trova l'area del segmento parabolico staccato da $y = x^2$ con la retta $y = 2x + 3$. (Prima trova dove la retta incontra la parabola.)
4. Usa la @prop:are-stretch per dimostrare che l'area sotto $\frac1x$ da 3 a 6 è uguale all'area da 1 a 2.
:::
