---
title: Riduci e risolvi
source: content/C5-data-analysis/10-random-projections/06-jll-sketch.md
source_hash: "f5a3aee0"
translator: agent
reviewed_by: ""
---

Un problema ai minimi quadrati con molte più righe che colonne può essere sostituito da uno più piccolo: moltiplica la matrice e la risposta per una matrice aleatoria con poche righe. Un'immersione di sottospazio garantisce una risposta quasi ottimale.

## Il metodo e la sua garanzia

::: definition def:jll-sketch (Riduci e risolvi)
Sia $X$ una matrice $n \times p$ di rango $p$, sia $y \in \mathbb{R}^n$ e sia $\hat b$ il punto di minimo di $\lVert Xb - y \rVert$ (@thm:normal-equations). Sia $S$ una matrice aleatoria $m \times n$ con $p \le m \le n$. Il metodo **riduci e risolvi** (in inglese sketch-and-solve) restituisce un punto di minimo $\tilde b$ di
$$ \lVert S(Xb - y) \rVert = \lVert (SX) b - Sy \rVert , $$
un problema ai minimi quadrati con $m$ righe. La matrice $SX$ e il vettore $Sy$ formano lo **sketch** (lo schizzo) del problema.
:::

::: lean def:jll-sketch
:::

::: theorem thm:jll-sketch (Sarlós)
Sia $S$ un'immersione di sottospazio di precisione $\varepsilon$ per lo spazio delle colonne di $[X \ y]$. Allora $SX$ ha rango $p$, quindi $\tilde b$ è unico, e
$$ \lVert X \tilde b - y \rVert^2 \le \frac{1 + \varepsilon}{1 - \varepsilon} \, \lVert X \hat b - y \rVert^2 . $$ {#eq:jll-sketch}
:::

::: proof
Sia $V$ lo spazio delle colonne di $[X \ y]$. Per ogni $b$, il residuo $Xb - y = [X \ y] \begin{bmatrix} b \\ -1 \end{bmatrix}$ appartiene a $V$, così come $Xc$ per ogni $c$. Se $SXc = 0$, allora $(1 - \varepsilon) \lVert Xc \rVert^2 \le \lVert SXc \rVert^2 = 0$ per l'@eq:jll-embedding, quindi $Xc = 0$ e $c = 0$, poiché $X$ ha rango $p$. Quindi $SX$ ha rango $p$. Ora
$$ (1 - \varepsilon) \lVert X \tilde b - y \rVert^2 \le \lVert S(X \tilde b - y) \rVert^2 \le \lVert S(X \hat b - y) \rVert^2 \le (1 + \varepsilon) \lVert X \hat b - y \rVert^2 . $$
Il primo e l'ultimo passaggio sono l'@eq:jll-embedding, e il passaggio centrale vale perché $\tilde b$ minimizza il residuo dello sketch.
:::

::: lean thm:jll-sketch
:::

T. Sarlós ha dimostrato stime di questo tipo [@sarlos2006]. Per il @thm:jll-subspace con $d = p + 1$, uno sketch gaussiano con
$$ m \ge \frac{24}{\varepsilon^2} \Big( (p + 1) \ln 9 + \ln \frac{2}{\delta} \Big) $$
righe fornisce l'@eq:jll-sketch con probabilità almeno $1 - \delta$, qualunque sia $n$. In termini di norme, il residuo di $\tilde b$ è al più $\sqrt{(1 + \varepsilon)/(1 - \varepsilon)}$ volte quello minimo.

::: algorithm alg:jll-sketch-ls (Minimi quadrati con uno sketch)
1. estrai una matrice $S$ di tipo $m \times n$ di segni indipendenti
2. calcola $SX$ e $Sy$
3. $\tilde b \leftarrow$ la soluzione ai minimi quadrati di $(SX) b \approx Sy$, con la fattorizzazione QR (@thm:least-squares-qr)
4. restituisci $\tilde b$
:::

La funzione `SketchRatios` in `examples/C5/sketch/ls.go` estrae una matrice di segni, usa le sue prime $m$ righe per ogni $m$ di una lista e restituisce i rapporti tra le norme dei residui. Omette il fattore $1/\sqrt{m}$, che non modifica $\tilde b$.

## Due problemi

Il primo problema è simulato, con $n = 5000$ righe e $p = 10$ colonne di numeri normali standard indipendenti. La risposta di ogni riga è la somma dei suoi elementi più un rumore normale standard (seme 13). Il secondo problema è quello dei vini della @sec:jll-subspace, con $[\mathbf{1} \ X]$ di $p = 12$ colonne e il residuo minimo $\lVert X \hat b - y \rVert = 25.815$. La @fig:jll-sketch mostra 20 sketch di segni per ciascuno.

::: figure fig:jll-sketch {fig=c5-jll-sketch width=1}
Minimi quadrati su sketch con matrici di segni. Ogni punto è il rapporto $\lVert X \tilde b - y \rVert / \lVert X \hat b - y \rVert$ per uno dei 20 sketch, con $m$ in scala logaritmica. La linea unisce i valori centrali, l'undicesimo dei 20 rapporti. Nel primo riquadro: il problema simulato (sketch con seme 14). Nel secondo riquadro: i vini (sketch con seme 16).
:::

Con $m = 100$ il rapporto mediano è 1.052 per il problema simulato e 1.059 per i vini, e tutti i 20 rapporti simulati sono al più 1.088. I rapporti sono molto più vicini a 1 di quanto promette il teorema, poiché il teorema richiede che lo sketch conservi ogni vettore di $V$.

## Costo e un precondizionatore

Uno sketch denso di segni richiede $mnp$ addizioni, più delle $2np^2$ operazioni di una fattorizzazione QR quando $m > 2p$. Quindi il metodo conviene con uno sketch veloce o sparso [@ailon2009], oppure quando le righe arrivano una dopo l'altra in un flusso.

Sia $S$ un'immersione di sottospazio di precisione $\varepsilon$ per lo spazio delle colonne di $X$, e sia $SX = QR$. Allora $\lVert c \rVert^2 = \lVert SXR^{-1}c \rVert^2$ è uguale, entro i fattori $1 \pm \varepsilon$, a $\lVert XR^{-1}c \rVert^2$. Quindi $R^{\mathsf T} R$ è un precondizionatore per $X^{\mathsf T} X$ (@def:itm-preconditioner), e $XR^{-1}$ ha un numero di condizionamento (@def:condition-number) al più $\sqrt{(1 + \varepsilon)/(1 - \varepsilon)}$. Il metodo del gradiente coniugato raggiunge così la soluzione $\hat b$ in un numero di passi che dipende solo da $\varepsilon$ e dall'accuratezza richiesta.

::: check chk:jll-sketch
1. Perché ogni residuo $Xb - y$ appartiene allo spazio delle colonne di $[X \ y]$?
2. Perché il fattore $1/\sqrt{m}$ di uno sketch non cambia $\tilde b$?
3. Per $\varepsilon = 0.5$, quale stima dà l'@eq:jll-sketch per il rapporto tra le norme dei residui?
:::
