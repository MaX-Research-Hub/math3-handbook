---
title: Il lasso
source: content/C5-data-analysis/04-ridge-lasso/03-rgl-lasso.md
source_hash: "944d519c"
translator: agent
reviewed_by: ""
---

La regressione ridge non pone mai un coefficiente a 0, perché ogni fattore di riduzione è positivo. Per eliminare variabili, il [[lasso|lasso]] del Capitolo 4 sostituisce la lunghezza al quadrato di $b$ con la sua norma 1. Questa sezione stabilisce quando un vettore risolve il lasso e mostra perché la norma 1 produce degli zeri.

## Il problema

Sia $\lambda > 0$. In questo capitolo il lasso minimizza
$$ F(b) = \frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1 . $$ {#eq:rgl-lasso}
Questa è l'@eq:prox-lasso con la matrice $X/\sqrt{n}$ e il vettore $y/\sqrt{n}$. Il fattore $1/n$ rende la scala di $\lambda$ indipendente dal numero di righe. Quindi il peso del lasso e il peso della regressione ridge nell'@eq:rgl-ridge vivono su scale diverse.

La funzione $F$ è convessa e continua, e $F(b) \ge \lambda \lVert b \rVert_1$. Quindi l'insieme in cui $F(b) \le F(0)$ è chiuso e limitato, e $F$ ammette un punto di minimo. Se $X$ ha rango $p$, la parte quadratica è strettamente convessa e il punto di minimo è unico. I vini hanno rango 11. D'ora in poi $\hat\beta_\lambda$ indica un punto di minimo dell'@eq:rgl-lasso, e $\hat\beta$ senza $\lambda$ è ancora i minimi quadrati.

## Condizioni di ottimalità

::: theorem thm:rgl-lasso-kkt (Condizioni di ottimalità del lasso)
Un vettore $\hat b$ minimizza l'@eq:rgl-lasso se e solo se, posto il residuo $r = y - X \hat b$, per ogni $j$
$$ \frac{1}{n} x_j^{\mathsf T} r = \lambda \operatorname{sign}(\hat b_j) \ \text{ se } \hat b_j \ne 0 , \qquad \Big\lvert \frac{1}{n} x_j^{\mathsf T} r \Big\rvert \le \lambda \ \text{ se } \hat b_j = 0 . $$ {#eq:rgl-kkt}
:::

::: proof
La funzione $F$ è convessa, quindi per la @prop:cvxf-optimality-subgradient il punto $\hat b$ la minimizza se e solo se $0 \in \partial F(\hat b)$. La parte quadratica è differenziabile con gradiente $-X^{\mathsf T}(y - Xb)/n$, e il suo sottodifferenziale è questo gradiente. Per le regole 1 e 2 della @prop:cvxf-subdifferential-rules,
$$ \partial F(\hat b) = -\frac{1}{n} X^{\mathsf T} r + \lambda \, \partial \lVert \cdot \rVert_1 (\hat b) . $$
Per l'@eq:cvxf-l1-subdifferential, $\partial \lVert \cdot \rVert_1(\hat b)$ è l'insieme dei vettori $g$ con $g_j = \operatorname{sign}(\hat b_j)$ dove $\hat b_j \ne 0$ e $g_j \in [-1, 1]$ dove $\hat b_j = 0$. Quindi $0 \in \partial F(\hat b)$ significa $X^{\mathsf T} r / n = \lambda g$ per un $g$ di questo tipo. Elemento per elemento, questa è l'@eq:rgl-kkt.
:::

::: lean thm:rgl-lasso-kkt
:::

Il numero $x_j^{\mathsf T} r / n$ è la covarianza della colonna $j$ con il residuo. In una soluzione, ogni colonna del modello ha covarianza $\pm\lambda$ con il residuo, con il segno del rispettivo coefficiente. Nessuna colonna esterna al modello ha una covarianza in valore assoluto maggiore. I minimi quadrati rendono tutte queste covarianze nulle. Il lasso ferma ogni coefficiente nel punto in cui il miglioramento dell'adattamento non ripaga più il prezzo $\lambda$ per unità di norma 1.

## Angoli della palla

Come per la regressione ridge, la penalizzazione può essere sostituita da una palla. Sia $t = \lVert \hat\beta_\lambda \rVert_1$. Allora $\hat\beta_\lambda$ minimizza $\lVert y - Xb \rVert^2$ sulla palla $\lVert b \rVert_1 \le t$, per l'argomento della parte 1 della @prop:rgl-ridge-prior. La palla della norma 1 ha angoli sugli assi, e la @fig:rgl-balls mostra cosa comporta.

::: figure fig:rgl-balls {fig=c5-rgl-balls width=0.9}
Gli insiemi di livello di una funzione quadratica $\lVert y - Xb \rVert^2$ in due variabili, ellissi attorno al punto dei minimi quadrati $(1.6, 0.4)$, e la più piccola che tocca una palla di raggio 1. Nel primo riquadro: la palla della norma 2, toccata in circa $(0.92, 0.39)$. Nel secondo riquadro: la palla della norma 1, toccata nell'angolo $(1, 0)$.
:::

Le ellissi crescono dal punto dei minimi quadrati finché toccano la palla. Una palla rotonda viene toccata in un punto dove in generale nessuna coordinata è 0. La palla della norma 1 viene toccata in un angolo per un'intera gamma di posizioni delle ellissi, e in un angolo una coordinata è 0. In $p$ dimensioni la palla della norma 1 ha angoli, spigoli e facce su cui molte coordinate si annullano, quindi molti coefficienti del lasso sono 0.

## Colonne ortonormali

I tre stimatori sono facili da confrontare quando le colonne sono ortogonali. Allora ogni coefficiente è una funzione di un coefficiente dei minimi quadrati.

::: theorem thm:rgl-orthonormal (Colonne ortonormali)
Sia $X^{\mathsf T} X = n I$, e sia $z = X^{\mathsf T} y / n$ i coefficienti dei minimi quadrati. Per ogni $j$:

1. il lasso @eq:rgl-lasso ha l'unica soluzione $\hat\beta_{\lambda, j} = S_\lambda(z_j)$, soglia morbida a $\lambda$ (@def:prox-soft-thresholding);
2. la regressione ridge @eq:rgl-ridge con il peso $\lambda$ dà $n z_j / (n + \lambda)$;
3. il punto di minimo di $\frac{1}{2n} \lVert y - Xb \rVert^2$ più $\frac{\lambda^2}{2}$ volte il numero di elementi non nulli di $b$ ha l'elemento $z_j$ se $\lvert z_j \rvert > \lambda$ e 0 se $\lvert z_j \rvert < \lambda$, soglia rigida.
:::

::: proof
Sviluppa il quadrato con $X^{\mathsf T} X = n I$ e $X^{\mathsf T} y = n z$:
$$ \frac{1}{2n} \lVert y - Xb \rVert^2 = \frac{1}{2n} \lVert y \rVert^2 - z^{\mathsf T} b + \frac12 \lVert b \rVert^2 = \frac12 \lVert b - z \rVert^2 + \frac{1}{2n} \lVert y \rVert^2 - \frac12 \lVert z \rVert^2 . $$ {#eq:rgl-orthonormal}
Gli ultimi due termini non dipendono da $b$. Quindi ognuno dei tre problemi è una somma di problemi in una variabile.

1. Il lasso minimizza $\frac12 (b_j - z_j)^2 + \lambda \lvert b_j \rvert$ per ogni $j$. Il suo unico punto di minimo è $\operatorname{prox}_{\lambda \lvert \cdot \rvert}(z_j) = S_\lambda(z_j)$, per la @prop:prox-soft-thresholding.
2. Moltiplica l'@eq:rgl-orthonormal per $2n$: la regressione ridge minimizza $n (b_j - z_j)^2 + \lambda b_j^2$ per ogni $j$. La derivata $2n(b_j - z_j) + 2\lambda b_j$ si annulla in $b_j = n z_j / (n + \lambda)$.
3. Per ogni $j$ la scelta $b_j \ne 0$ costa almeno $\frac{\lambda^2}{2}$, con costo minimo in $b_j = z_j$. La scelta $b_j = 0$ costa $\frac12 z_j^2$. Il primo è minore esattamente quando $\lvert z_j \rvert > \lambda$.
:::

::: lean thm:rgl-orthonormal
:::

La @fig:rgl-soft disegna le tre funzioni con $\lambda = 1$ per il lasso e la soglia rigida e $\lambda = n$ per la regressione ridge. La soglia morbida è continua, ma sposta ogni coefficiente grande verso 0 di $\lambda$, una distorsione che non si annulla. La soglia rigida mantiene i coefficienti grandi così come sono, ma salta a $\pm\lambda$, quindi una piccola variazione nei dati può aggiungere o eliminare una variabile. La regressione ridge non dà mai 0. La penalizzazione della parte 3 conta le variabili, e per una $X$ generale il suo punto di minimo è il sottoinsieme migliore di una dimensione scelta dal peso, una ricerca su $2^p$ sottoinsiemi. Il lasso è il suo parente convesso.

::: figure fig:rgl-soft {fig=c5-rgl-soft width=0.6}
Il coefficiente di tre stimatori in funzione del coefficiente dei minimi quadrati $z$, per colonne ortonormali: soglia morbida $S_1(z)$ del lasso (tratto pieno), soglia rigida a 1 (linea tratteggiata) e regressione ridge $z/2$ con $\lambda = n$ (tratteggiato corto). La linea chiara è $z$ stesso.
:::

::: check chk:rgl-lasso
1. Applica la soglia morbida a 1 ai coefficienti dei minimi quadrati $(3, -0.5, 1)$.
2. In una soluzione del lasso con $\lambda = 0.1$, una colonna ha $x_j^{\mathsf T} r / n = 0.07$. Qual è il suo coefficiente?
3. Perché l'@eq:rgl-lasso senza il fattore $1/n$ è un problema quando confrontiamo adattamenti con un numero diverso di righe a parità di $\lambda$?
:::
