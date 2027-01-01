---
title: Tre laplaciani
source: content/C5-data-analysis/09-spectral-clustering/03-spc-laplacians.md
source_hash: "e3aaf32c"
translator: agent
reviewed_by: ""
---

A1 ha definito il laplaciano $D - A$ di un grafo senza pesi (@def:graph-laplacian). Con i pesi si pone $W$ al posto di $A$. Due sue forme normalizzate danno il metodo della @sec:spc-algorithm e la stima della @sec:spc-cheeger.

::: definition def:spc-normalized-laplacian (Laplaciani normalizzati)
Sia $W$ un grafo di similarità con tutti i gradi positivi. Il suo laplaciano è $L = D - W$. Il suo **laplaciano normalizzato** e il suo **laplaciano della passeggiata aleatoria** sono
$$ L_{\mathrm{sym}} = D^{-1/2} L D^{-1/2} = I - D^{-1/2} W D^{-1/2}, \qquad L_{\mathrm{rw}} = D^{-1} L = I - D^{-1} W . $$
:::

::: lean def:spc-normalized-laplacian
:::

$L$ e $L_{\mathrm{sym}}$ sono simmetriche. $L_{\mathrm{rw}}$ non lo è, in generale. La matrice $P = D^{-1} W$ ha elementi non negativi, e ogni sua riga ha somma 1, quindi la sua trasposta $P^{\mathsf T}$ è stocastica nel senso della @def:stochastic-matrix. $P$ sposta un viandante casuale da $i$ a $j$ con probabilità $w_{ij} / d_i$, e $L_{\mathrm{rw}} = I - P$. Quando tutti i gradi valgono $d$, come in un grafo $d$-regolare, $L_{\mathrm{sym}} = L_{\mathrm{rw}} = L / d$.

::: proposition prop:spc-quadratic-forms (Forme quadratiche)
Per ogni $f \in \mathbb{R}^n$,
$$ f^{\mathsf T} L f = \frac12 \sum_{i, j = 1}^n w_{ij} (f_i - f_j)^2, \qquad f^{\mathsf T} L_{\mathrm{sym}} f = \frac12 \sum_{i, j = 1}^n w_{ij} \Big( \frac{f_i}{\sqrt{d_i}} - \frac{f_j}{\sqrt{d_j}} \Big)^2 . $$
:::

::: proof
Scrivi $f^{\mathsf T} L f = \sum_i d_i f_i^2 - \sum_{i, j} w_{ij} f_i f_j$. Poiché $d_i = \sum_j w_{ij}$ e $W$ è simmetrica, $\sum_i d_i f_i^2 = \sum_{i, j} w_{ij} f_i^2 = \sum_{i, j} w_{ij} f_j^2$. Quindi
$$ f^{\mathsf T} L f = \frac12 \sum_{i, j} w_{ij} \big( f_i^2 - 2 f_i f_j + f_j^2 \big) = \frac12 \sum_{i, j} w_{ij} (f_i - f_j)^2 . $$
Per la seconda forma, $f^{\mathsf T} L_{\mathrm{sym}} f = g^{\mathsf T} L g$ con $g = D^{-1/2} f$, e la prima forma si applica a $g$.
:::

::: lean prop:spc-quadratic-forms
:::

Ogni coppia compare due volte nella somma doppia, quindi la prima forma è anche $\sum_{i < j} w_{ij} (f_i - f_j)^2$. Per un grafo senza pesi questa è la forma della @prop:laplacian-form. La forma è piccola quando $f$ assume valori vicini alle due estremità di ogni arco pesante.

## Gli spettri

::: theorem thm:spc-laplacians (Proprietà dei tre laplaciani)
Sia $W$ un grafo di similarità con tutti i gradi positivi.

1. $L$ e $L_{\mathrm{sym}}$ sono semidefinite positive.
2. Per $\lambda \in \mathbb{R}$ e $u \ne 0$, queste sono equivalenti: $L_{\mathrm{rw}} u = \lambda u$; $L_{\mathrm{sym}} (D^{1/2} u) = \lambda D^{1/2} u$; $L u = \lambda D u$. Quindi $L_{\mathrm{rw}}$ ha gli autovalori di $L_{\mathrm{sym}}$, tutti reali e non negativi.
3. $L \mathbf{1} = 0$, $L_{\mathrm{rw}} \mathbf{1} = 0$ e $L_{\mathrm{sym}} D^{1/2} \mathbf{1} = 0$.
4. Siano $A_1, \dots, A_k$ le componenti connesse del grafo. Allora 0 è un autovalore di ciascuna delle tre matrici con molteplicità $k$. Il nucleo di $L$ e di $L_{\mathrm{rw}}$ è generato dai vettori indicatori $\mathbf{1}_{A_1}, \dots, \mathbf{1}_{A_k}$, e quello di $L_{\mathrm{sym}}$ da $D^{1/2} \mathbf{1}_{A_1}, \dots, D^{1/2} \mathbf{1}_{A_k}$.
:::

::: proof
La parte 1 segue dalla @prop:spc-quadratic-forms, poiché entrambe le forme sono somme di termini non negativi.

Per la parte 2, moltiplica $L_{\mathrm{rw}} u = \lambda u$ per la matrice invertibile $D$ per ottenere $L u = \lambda D u$. Poni $u = D^{-1/2} v$ e moltiplica per $D^{-1/2}$ per ottenere $D^{-1/2} L D^{-1/2} v = \lambda v$. Ogni passaggio è invertibile. Quindi $L_{\mathrm{rw}} = D^{-1/2} L_{\mathrm{sym}} D^{1/2}$ è simile a $L_{\mathrm{sym}}$, e ha gli stessi autovalori, che sono reali e non negativi per la parte 1.

Per la parte 3, la riga $i$ di $L \mathbf{1}$ è $d_i - \sum_j w_{ij} = 0$. Quindi $L_{\mathrm{rw}} \mathbf{1} = D^{-1} L \mathbf{1} = 0$, e la parte 2 con $u = \mathbf{1}$ dà la terza affermazione.

Per la parte 4, sia $L f = 0$. Allora $0 = f^{\mathsf T} L f = \frac12 \sum_{i, j} w_{ij} (f_i - f_j)^2$, quindi $f_i = f_j$ ogni volta che $w_{ij} > 0$. Lungo un cammino il valore non cambia, quindi $f$ è costante su ogni componente, e $f$ è una combinazione dei $\mathbf{1}_{A_m}$. Viceversa, ogni $\mathbf{1}_{A_m}$ ha $(f_i - f_j)^2 = 0$ su ogni arco, e una matrice semidefinita positiva con $f^{\mathsf T} L f = 0$ ha $L f = 0$. I $k$ vettori indicatori hanno supporti disgiunti, quindi sono indipendenti. Poiché $L$ è simmetrica, la molteplicità di 0 è la dimensione $k$ del suo nucleo. La parte 2 trasporta questo nucleo in $L_{\mathrm{rw}}$ con gli stessi vettori, e in $L_{\mathrm{sym}}$ con $D^{1/2}$. La matrice $L_{\mathrm{rw}}$ è simile alla simmetrica $L_{\mathrm{sym}}$, quindi è diagonalizzabile, e la sua molteplicità di 0 è anch'essa $k$.
:::

::: lean thm:spc-laplacians
:::

La parte 4 è il @thm:laplacian-components con i pesi. È il fatto alla base dell'intero capitolo: il nucleo conosce i gruppi quando nessun arco li unisce.

Numeriamo gli autovalori dal più piccolo, $0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_n$. Il numero $\lambda_j$ si riferisce sempre a una matrice specificata. Per la parte 2, $D^{1/2} \mathbf{1}$ è un autovettore di $L_{\mathrm{sym}}$ relativo a $\lambda_1 = 0$. Il principio di minimax (@thm:man-courant-fischer) dà $\lambda_2(L_{\mathrm{sym}})$ come il valore minimo di $v^{\mathsf T} L_{\mathrm{sym}} v / v^{\mathsf T} v$ al variare di $v \ne 0$ ortogonale a $D^{1/2} \mathbf{1}$. Poni $v = D^{1/2} g$. Allora
$$ \lambda_2(L_{\mathrm{sym}}) = \min \Big\{ R(g) : g \ne 0, \ g^{\mathsf T} D \mathbf{1} = 0 \Big\}, \qquad R(g) = \frac{g^{\mathsf T} L g}{g^{\mathsf T} D g} = \frac{\sum_{i < j} w_{ij} (g_i - g_j)^2}{\sum_i d_i g_i^2} . $$ {#eq:spc-lambda2}

Il vincolo $g^{\mathsf T} D \mathbf{1} = \sum_i d_i g_i = 0$ dice che $g$ ha media 0 quando ogni vertice conta con il proprio grado. Il minimo è raggiunto negli autovettori di $L_{\mathrm{rw}}$ relativi a $\lambda_2$. Chiamiamo $R(g)$ il quoziente di Rayleigh di $g$ per il grafo.

::: proposition prop:spc-spectrum-range (L'intervallo degli spettri)
Gli autovalori di $L_{\mathrm{sym}}$ e di $L_{\mathrm{rw}}$ stanno in $[0, 2]$. Gli autovalori di $L$ stanno in $[0, 2 d_{\max}]$, dove $d_{\max}$ è il grado massimo.
:::

::: proof
Per numeri reali $(a - b)^2 \le (a - b)^2 + (a + b)^2 = 2a^2 + 2b^2$. Applica ciò a ogni termine della prima forma della @prop:spc-quadratic-forms:
$$ g^{\mathsf T} L g \le \frac12 \sum_{i, j} w_{ij} (2 g_i^2 + 2 g_j^2) = 2 \sum_i d_i g_i^2 = 2 g^{\mathsf T} D g . $$
Quindi $R(g) \le 2$ per ogni $g \ne 0$. Il più grande autovalore della simmetrica $L_{\mathrm{sym}}$ è il valore massimo di $v^{\mathsf T} L_{\mathrm{sym}} v / v^{\mathsf T} v = R(D^{-1/2} v)$ (@thm:rayleigh), quindi è al più 2. La minorazione è la parte 1 del @thm:spc-laplacians, e $L_{\mathrm{rw}}$ ha gli stessi autovalori. Per $L$, $g^{\mathsf T} L g \le 2 g^{\mathsf T} D g \le 2 d_{\max} g^{\mathsf T} g$.
:::

::: lean prop:spc-spectrum-range
:::

Il valore 2 è raggiunto esattamente quando una componente del grafo è bipartita (@exr:spc-bipartite). Per il club di karate, gli autovalori di $L_{\mathrm{sym}}$ iniziano con $0$, $0.1323$ e $0.2870$, e il più grande è $1.7146$. Il più grande autovalore $18.1367$ di $L$ è ben al di sotto di $2 \cdot 17 = 34$. Gli autovalori di $L$ e $L_{\mathrm{sym}}$ differiscono, poiché i gradi del club variano da 1 a 17.

## Lo spettro conta i gruppi

Quando nessun arco unisce i gruppi, il numero di autovalori nulli è il numero di gruppi. Quando pochi archi deboli li uniscono, la @sec:spc-perturbation mostra che gli autovalori si spostano un po'. Quindi uno spettro con $k$ autovalori piccoli e poi un salto suggerisce $k$ gruppi. La @fig:spc-spectrum mostra ciò su 150 punti simulati in tre gruppi.

::: figure fig:spc-spectrum {fig=c5-spc-spectrum width=0.95}
I sei autovalori più piccoli di $L_{\mathrm{sym}}$ per il grafo gaussiano su 150 punti simulati, 50 attorno a ciascuno di $(0, 0)$, $(4, 0)$ e $(2, 3.4)$ con deviazione standard 0.7 (seme 20261902), per quattro valori di $\sigma$. Per $\sigma = 0.7$ gli autovalori sono $0$, $0.0025$, $0.0099$ e poi $0.4600$. Per $\sigma = 2$ il terzo è $0.3972$ e il quarto $0.9049$, quindi il salto è minore.
:::

Un $\sigma$ piccolo dà archi deboli tra i gruppi, e il salto dopo $\lambda_3$ è netto. Un $\sigma$ grande unisce i gruppi più fortemente, e $\lambda_2$ e $\lambda_3$ aumentano. Scegliere come $k$ il posto del salto più grande $\lambda_{k + 1} - \lambda_k$ è la regola dell'salto spettrale. Funziona per gruppi ben distanziati, come qui, e fallisce per le cifre, i cui autovalori crescono senza un salto netto a 10 (@sec:spc-algorithm).

::: check chk:spc-laplacians
1. Dimostra che $L_{\mathrm{rw}} = D^{-1/2} L_{\mathrm{sym}} D^{1/2}$.
2. Un grafo ha tre componenti. Qual è la dimensione del nucleo di $L_{\mathrm{sym}}$, e quale sua base dà il @thm:spc-laplacians?
3. Perché $\lambda_2(L_{\mathrm{sym}}) > 0$ per un grafo connesso?
:::
