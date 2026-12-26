---
title: Una forma ricavata dalle tracce
source: content/A9-lie-algebras/04-killing-form/01-kill-opening.md
source_hash: "063af171"
translator: agent
reviewed_by: ""
---

## La forma su $\mathfrak{sl}_2$

In $\mathfrak{sl}_2$ su un campo $k$ usiamo la base $e = E_{12}$, $h = E_{11} - E_{22}$, $f = E_{21}$ con $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$. In questa base, in questo ordine, la colonna $j$ di $\operatorname{ad} x$ contiene la parentesi di $x$ con il $j$-esimo vettore della base:
$$ \operatorname{ad} e = \begin{bmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad \operatorname{ad} h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad \operatorname{ad} f = \begin{bmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$
Poniamo $\kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$. La traccia è lineare e $\operatorname{tr}(ab) = \operatorname{tr}(ba)$, quindi $\kappa$ è una forma bilineare simmetrica. Troviamo
$$ \operatorname{ad} e \operatorname{ad} f = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 0 \end{bmatrix}, \qquad (\operatorname{ad} h)^2 = \begin{bmatrix} 4 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 4 \end{bmatrix} . $$
Quindi $\kappa(e, f) = 4$ e $\kappa(h, h) = 8$. I prodotti $(\operatorname{ad} e)^2$, $(\operatorname{ad} f)^2$, $\operatorname{ad} e \operatorname{ad} h$ e $\operatorname{ad} h \operatorname{ad} f$ hanno diagonale nulla, quindi gli altri valori sono $0$. La matrice di $\kappa$ è quella della @fig:kill-opening, con determinante $-4 \cdot 8 \cdot 4 = -128$.

Le matrici $2 \times 2$ stesse danno una seconda forma, $\operatorname{tr}(xy)$. Si ha $\operatorname{tr}(ef) = 1$ e $\operatorname{tr}(h^2) = 2$, e gli altri valori sulla base sono $0$. Quindi $\kappa(x, y) = 4\operatorname{tr}(xy)$ su tutto $\mathfrak{sl}_2$.

## La stessa forma su algebre risolubili

::: example ex:kill-b2 (La forma su $\mathfrak{b}_2$)
Prendiamo $\mathfrak{b}_2$ con la base $E_{11}$, $E_{22}$, $E_{12}$ su un campo $k$. Per $x = x_{11}E_{11} + x_{22}E_{22} + x_{12}E_{12}$,
$$ [x, E_{11}] = -x_{12}E_{12}, \qquad [x, E_{22}] = x_{12}E_{12}, \qquad [x, E_{12}] = (x_{11} - x_{22})E_{12} . $$
Quindi l'immagine di $\operatorname{ad} x$ sta sulla retta di $E_{12}$, e $\operatorname{ad} x \operatorname{ad} y$ moltiplica $E_{12}$ per $(x_{11} - x_{22})(y_{11} - y_{22})$. Questo numero è la traccia:
$$ \kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22}) . $$
La matrice di $\kappa$ ha rango $1$. Il suo radicale (@def:form-nondegenerate) è il piano $x_{11} = x_{22}$, generato da $I$ ed $E_{12}$ (@fig:kill-b2).
:::

::: figure fig:kill-b2 {fig=a9-kill-b2 width=0.8}
A sinistra: la matrice di $\kappa$ su $\mathfrak{b}_2$ nella base $E_{11}$, $E_{22}$, $E_{12}$, con quattro elementi non nulli. A destra: il piano delle coordinate $x_{11}$ e $x_{22}$. Sulla retta $x_{11} = x_{22}$, il radicale, $\kappa(x, x) = (x_{11} - x_{22})^2$ è $0$. Su ciascuna delle due rette sottili sui lati è $1$.
:::

Nell'algebra di Heisenberg $\mathfrak{n}_3$, con $x = E_{12}$, $y = E_{23}$, $z = E_{13}$ e l'unica parentesi $[x, y] = z$, ogni applicazione $\operatorname{ad} u$ manda l'algebra sulla retta di $z$ e manda $z$ in $0$. Quindi $\operatorname{ad} u \operatorname{ad} v = 0$ per ogni $u$ e $v$, e $\kappa = 0$.

| Algebra su $\mathbb{C}$ | dimensione | rango di $\kappa$ | risolubile | semisemplice |
| --- | --- | --- | --- | --- |
| $\mathfrak{n}_3$ | $3$ | $0$ | sì | no |
| $\mathfrak{b}_2$ | $3$ | $1$ | sì | no |
| $\mathfrak{sl}_2$ | $3$ | $3$ | no | sì |

La forma ha il rango massimo sull'algebra semisemplice. Questo porta alla domanda del capitolo: $\kappa$ rileva se un'algebra è semisemplice? La Sezione 4.5 risponde sì in caratteristica $0$.

::: check chk:kill-opening
1. Verifica che $(\operatorname{ad} e)^2$ abbia traccia $0$ su $\mathfrak{sl}_2$, e indica il suo unico elemento non nullo.
2. Calcola $\kappa(x, x)$ per $x = e + f$ e per $x = e - f$ in $\mathfrak{sl}_2$.
3. L'algebra con base $x$, $y$ e la parentesi $[x, y] = y$ ha dimensione $2$. Trova la matrice di $\kappa$.
:::
