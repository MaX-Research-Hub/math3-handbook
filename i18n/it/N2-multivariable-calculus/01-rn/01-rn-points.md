---
title: Punti e vettori
source: content/N2-multivariable-calculus/01-rn/01-rn-points.md
source_hash: "cd45f9e0"
translator: agent
reviewed_by: ""
---

Come in A1, $\mathbb{R}^n$ è l'insieme degli elenchi $\mathbf{x} = (x_1, x_2, \dots, x_n)$ di $n$ numeri reali, e $x_i$ è la coordinata $i$-esima di $\mathbf{x}$. Per $n = 1$ si ha la retta di N1, per $n = 2$ il piano e per $n = 3$ lo spazio. Scriviamo in grassetto gli elementi di $\mathbb{R}^n$ e in tondo i singoli numeri, come fa A1.

Un elemento di $\mathbb{R}^n$ ammette due letture. Come punto è un luogo: il luogo del drone, oppure uno stato di una macchina dato da $n$ misure. Come vettore è uno spostamento: la freccia dall'origine a quel luogo, o da un luogo all'altro. L'algebra è la stessa in entrambi i casi. Sommiamo due elenchi coordinata per coordinata e moltiplichiamo un elenco per un numero coordinata per coordinata (@def:sum-and-multiple):
$$ \mathbf{x} + \mathbf{y} = (x_1 + y_1, \dots, x_n + y_n) , \qquad c\mathbf{x} = (c x_1, \dots, c x_n) . $$
La differenza $\mathbf{y} - \mathbf{x}$ è il vettore che conduce dal punto $\mathbf{x}$ al punto $\mathbf{y}$, poiché $\mathbf{x} + (\mathbf{y} - \mathbf{x}) = \mathbf{y}$. Il punto medio di $\mathbf{x}$ e $\mathbf{y}$ è $\tfrac12(\mathbf{x} + \mathbf{y})$, e i punti $\mathbf{x} + t(\mathbf{y} - \mathbf{x})$ per $0 \le t \le 1$ formano il segmento da $\mathbf{x}$ a $\mathbf{y}$.

I vettori $\mathbf{e}_1 = (1, 0, \dots, 0)$, $\mathbf{e}_2 = (0, 1, 0, \dots, 0)$, fino a $\mathbf{e}_n = (0, \dots, 0, 1)$ formano la base standard di $\mathbb{R}^n$. Ogni $\mathbf{x}$ è la combinazione
$$ \mathbf{x} = x_1\mathbf{e}_1 + x_2\mathbf{e}_2 + \dots + x_n\mathbf{e}_n , $$ {#eq:rn-standard-basis}
con le coordinate come pesi. La @fig:rn-vectors-r3 lo mostra per un punto di $\mathbb{R}^3$: tre passi lungo gli assi conducono al punto. In $\mathbb{R}^2$ e $\mathbb{R}^3$ scriviamo spesso $(x, y)$ e $(x, y, z)$ al posto di $(x_1, x_2)$ e $(x_1, x_2, x_3)$.

::: figure fig:rn-vectors-r3 {fig=n2-vectors-r3 width=0.75}
Il punto $\mathbf{p} = (2, 3, 2)$ di $\mathbb{R}^3$, raggiunto dall'origine con i passi $2\mathbf{e}_1$, $3\mathbf{e}_2$ e $2\mathbf{e}_3$ lungo gli spigoli di una scatola. La freccia da $\mathbf{p}$ al punto $\mathbf{q} = (1, 1, 3)$ è il vettore $\mathbf{q} - \mathbf{p} = (-1, -2, 1)$.
:::

## Funzioni di più variabili

Gli oggetti di questo volume sono funzioni il cui ingresso è un punto di un sottoinsieme $D$ di $\mathbb{R}^n$. Se l'uscita è un numero, scriviamo $f \colon D \to \mathbb{R}$ e chiamiamo $f$ una [funzione scalare]{.idx}. Se l'uscita è un punto di $\mathbb{R}^m$, scriviamo $\mathbf{f} \colon D \to \mathbb{R}^m$, e le coordinate di $\mathbf{f}(\mathbf{x})$ danno $m$ funzioni scalari, le [componenti]{.idx} di $\mathbf{f}$:
$$ \mathbf{f}(\mathbf{x}) = \big(f_1(\mathbf{x}), \dots, f_m(\mathbf{x})\big) . $$

::: example ex:rn-functions (Funzioni di più variabili)
1. $f(x, y) = x^2 + y^2$ è una funzione scalare su $\mathbb{R}^2$. Dà il quadrato della distanza di $(x, y)$ dall'origine.
2. $f(x, y, z) = xyz$ è il volume di una scatola con spigoli $x$, $y$ e $z$, per $x$, $y$ e $z$ positivi.
3. $\mathbf{f}(x, y) = (x + y, x - y, xy)$ manda $\mathbb{R}^2$ in $\mathbb{R}^3$, con componenti $x + y$, $x - y$ e $xy$.
4. Le funzioni coordinate $\pi_i(\mathbf{x}) = x_i$ mandano $\mathbb{R}^n$ in $\mathbb{R}$. Ognuna è lineare, e $\pi_i(\mathbf{x}) = \mathbf{e}_i \cdot \mathbf{x}$.
5. Un'applicazione $\mathbf{x} \mapsto A\mathbf{x}$ con una matrice $A$ di tipo $m \times n$ manda $\mathbb{R}^n$ in $\mathbb{R}^m$. Le sue componenti sono i prodotti scalari delle righe di $A$ con $\mathbf{x}$.
:::

Una funzione scalare di due variabili ha un grafico $\{(x, y, f(x, y))\}$ in $\mathbb{R}^3$, che è una superficie sopra il dominio. Per tre o più variabili il grafico sta in $\mathbb{R}^4$ o in dimensioni superiori, e non possiamo più disegnarlo. Disegniamo allora gli [insiemi di livello]{.idx} $\{\mathbf{x} : f(\mathbf{x}) = c\}$ al posto del grafico, come una carta topografica disegna le curve di livello al posto delle montagne. Il Capitolo 2 disegna entrambi.

Una funzione di un punto non è la stessa cosa di un elenco di funzioni di una variabile ciascuna. La funzione $f(x, y) = xy$ non è una somma $g(x) + h(y)$, e il suo valore in $(x, y)$ dipende da entrambe le coordinate insieme. Gran parte di questo volume riguarda ciò che cambia quando le variabili si muovono insieme: nel Capitolo 2 un limite lungo ogni retta per un punto può esistere mentre il limite nel punto non esiste.

::: check chk:rn-points
1. Trova il vettore da $(1, 0, 2, -1)$ a $(3, 1, 0, 1)$ in $\mathbb{R}^4$, e il punto medio dei due punti.
2. Scrivi $(4, -1, 2)$ come combinazione di $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$.
3. Scrivi le componenti di $\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$, e calcola $\mathbf{f}(1, 2)$.
:::
