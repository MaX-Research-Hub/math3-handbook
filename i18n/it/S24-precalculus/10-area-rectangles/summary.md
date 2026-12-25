---
title: Riepilogo
source: content/S24-precalculus/10-area-rectangles/summary.md
source_hash: "81def888"
translator: agent
reviewed_by: ""
---

1. Per trovare l'area sotto $f \ge 0$ su $[a, b]$, si divide l'intervallo in $n$ strisce di larghezza $\Delta x = \frac{b - a}{n}$, con punti $x_k = a + k\,\Delta x$. La somma sinistra $L_n = \Delta x \sum_{k=0}^{n-1} f(x_k)$ e la somma destra $R_n = \Delta x \sum_{k=1}^{n} f(x_k)$ sommano le aree dei rettangoli.
2. Per una funzione $f$ crescente, $L_n \le A \le R_n$, e per una funzione $f$ decrescente l'ordine si inverte. La differenza è $|R_n - L_n| = \frac{|f(b) - f(a)|\,(b - a)}{n}$, quindi l'errore di una delle due somme diminuisce come $\frac1n$.
3. Con le somme di quadrati e di cubi e con il teorema del confronto, le aree sotto $x$, $x^2$ e $x^3$ da 0 a $b$ sono $\frac{b^2}{2}$, $\frac{b^3}{3}$ e $\frac{b^4}{4}$.
4. Il segmento parabolico staccato da $y = x^2$ con una corda da $x = a$ a $x = b$ ha area $\frac{(b - a)^3}{6}$, che è $\frac43$ dell'area del triangolo inscritto (Archimede).
5. L'area sotto $\frac1x$ da $c$ a $ct$ è uguale all'area da 1 a $t$. Quindi l'area da 1 a $t$ soddisfa la proprietà del prodotto dei logaritmi, ed è uguale a $\ln t$. Per esempio, l'area da 1 a 2 è $\ln 2 = 0.693$.
6. La somma dei punti medi $M_n$ prende le altezze nei punti medi delle strisce, mentre la somma dei trapezi $T_n = \frac{L_n + R_n}{2}$ usa le corde. Entrambe sono esatte per le rette, e i loro errori diminuiscono come $\frac{1}{n^2}$. Per un grafico concavo verso l'alto, $M_n \le A \le T_n$.
7. La distanza percorsa a velocità variabile è l'area sotto il grafico della velocità. Se la velocità ha un segno, la variazione di posizione è l'area con segno, mentre la distanza percorsa è l'area totale.
8. La funzione area $A(x)$ di $f$ a partire da $a$ è l'area con segno da $a$ a $x$. Per una funzione $f$ crescente, $f(x) \le \frac{A(x + h) - A(x)}{h} \le f(x + h)$, quindi la pendenza della funzione area è l'altezza della curva.
9. Per trovare un'area da $a$ a $b$, si cerca una funzione $G$ la cui pendenza sia $f$. Allora l'area è $G(b) - G(a)$. Questo legame tra pendenze e aree è il cuore dell'analisi.

## Simboli

$\Delta x = \frac{b - a}{n}$ è la larghezza di una striscia, e $x_k = a + k\,\Delta x$ sono i punti di divisione. $L_n$, $R_n$, $M_n$ e $T_n$ sono le somme sinistra, destra, dei punti medi e dei trapezi con $n$ strisce, e $m_k$ è il punto medio della $k$-esima striscia. $A(x)$ è la funzione area, e $H_n = 1 + \frac12 + \dots + \frac1n$ nell'@exr:are-harmonic.
