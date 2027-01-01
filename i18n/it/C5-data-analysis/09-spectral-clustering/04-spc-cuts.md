---
title: Tagli e loro rilassamenti
source: content/C5-data-analysis/09-spectral-clustering/04-spc-cuts.md
source_hash: "bed634db"
translator: agent
reviewed_by: ""
---

Una buona suddivisione di un grafo in due gruppi taglia un peso piccolo. Il taglio minimo è facile da trovare con un flusso massimo, ma spesso isola un singolo vertice. Questa sezione bilancia il taglio rispetto alle dimensioni dei gruppi e mostra che gli autovettori della @sec:spc-laplacians risolvono una forma rilassata del problema bilanciato.

## Tagli bilanciati

La @fig:spc-cuts mostra un piccolo grafo senza pesi. Due grafi completi su cinque vertici sono uniti da due archi, e a uno di essi è attaccata una foglia. Il taglio minimo, di peso 1, isola la foglia. La suddivisione che vediamo taglia 2 archi.

::: definition def:spc-ratio-cut (Taglio rapportato)
Per una partizione di $V$ in insiemi non vuoti $A_1, \dots, A_k$, il **taglio rapportato** è
$$ \operatorname{RatioCut}(A_1, \dots, A_k) = \sum_{j = 1}^k \frac{w(A_j, \bar A_j)}{\lvert A_j \rvert} . $$
:::

::: lean def:spc-ratio-cut
:::

::: definition def:spc-normalized-cut (Taglio normalizzato)
Per una partizione di $V$ in insiemi $A_1, \dots, A_k$ di volume positivo, il **taglio normalizzato** è
$$ \operatorname{Ncut}(A_1, \dots, A_k) = \sum_{j = 1}^k \frac{w(A_j, \bar A_j)}{\operatorname{vol} A_j} . $$
:::

::: lean def:spc-normalized-cut
:::

Per due gruppi entrambi sono il taglio moltiplicato per una penalità: $\operatorname{RatioCut}(A, \bar A) = w(A, \bar A) (1 / \lvert A \rvert + 1 / \lvert \bar A \rvert)$, e analogamente con i volumi per $\operatorname{Ncut}$. A somma fissa $\lvert A \rvert + \lvert \bar A \rvert = n$ la penalità è minima quando le due dimensioni sono uguali, quindi i gruppi piccoli pagano di più. Il taglio rapportato misura la dimensione di un gruppo con il numero dei suoi vertici, il taglio normalizzato con i suoi archi.

::: figure fig:spc-cuts {fig=c5-spc-cuts width=0.95}
Due grafi completi su cinque vertici, uniti da due archi, con una foglia a sinistra. Nel primo riquadro: il taglio minimo, di peso 1, isola la foglia, con taglio rapportato 1.1 e taglio normalizzato $46/45 = 1.0222$. Nel secondo riquadro: i due gruppi, con un taglio di peso 2, taglio rapportato $11/15 = 0.7333$ e taglio normalizzato $23/132 = 0.1742$. Entrambi i tagli bilanciati preferiscono la seconda suddivisione.
:::

Trovare il taglio normalizzato minimo è un problema NP-duro, anche sui grafi a griglia [@shimalik2000], e anche il taglio rapportato minimo è NP-duro [@vonluxburg2007]. Rilassiamo invece il problema: scriviamo il taglio come una forma quadratica in un vettore che assume due valori, e poi lasciamo che il vettore assuma valori qualsiasi.

## I rilassamenti per due gruppi

::: theorem thm:spc-ratio-cut-relaxation (Rilassamento del taglio rapportato)
Sia $A \subset V$ con $A \ne \emptyset$ e $\bar A \ne \emptyset$, e sia
$$ f_i = \sqrt{\lvert \bar A \rvert / \lvert A \rvert} \ \text{ per } i \in A, \qquad f_i = - \sqrt{\lvert A \rvert / \lvert \bar A \rvert} \ \text{ per } i \in \bar A . $$
Allora $f^{\mathsf T} \mathbf{1} = 0$, $\lVert f \rVert^2 = n$ e $f^{\mathsf T} L f = n \operatorname{RatioCut}(A, \bar A)$. Quindi $\operatorname{RatioCut}(A, \bar A) \ge \lambda_2(L)$ per ogni $A$ di questo tipo.
:::

::: proof
Scrivi $a = \lvert A \rvert$ e $b = \lvert \bar A \rvert$, quindi $a + b = n$. Allora $f^{\mathsf T} \mathbf{1} = a \sqrt{b / a} - b \sqrt{a / b} = \sqrt{ab} - \sqrt{ab} = 0$ e $\lVert f \rVert^2 = a (b / a) + b (a / b) = n$. Nella @prop:spc-quadratic-forms gli archi interni ad $A$ o ad $\bar A$ danno 0. Ogni arco tra i due dà
$$ \Big( \sqrt{b / a} + \sqrt{a / b} \Big)^2 = \frac{b}{a} + 2 + \frac{a}{b} = \frac{n}{a} + \frac{n}{b} . $$
Quindi $f^{\mathsf T} L f = w(A, \bar A) \, n \, (1/a + 1/b) = n \operatorname{RatioCut}(A, \bar A)$. Il vettore $\mathbf{1}$ è un autovettore di $L$ relativo a $\lambda_1 = 0$, e $f$ gli è ortogonale. Il principio di minimax (@thm:man-courant-fischer) dà $\lambda_2(L) \le f^{\mathsf T} L f / f^{\mathsf T} f = \operatorname{RatioCut}(A, \bar A)$.
:::

::: lean thm:spc-ratio-cut-relaxation
:::

::: theorem thm:spc-ncut-relaxation (Rilassamento del taglio normalizzato)
Sia $A \subset V$ con $\operatorname{vol} A > 0$ e $\operatorname{vol} \bar A > 0$, e sia
$$ f_i = \sqrt{\operatorname{vol} \bar A / \operatorname{vol} A} \ \text{ per } i \in A, \qquad f_i = - \sqrt{\operatorname{vol} A / \operatorname{vol} \bar A} \ \text{ per } i \in \bar A . $$
Allora $f^{\mathsf T} D \mathbf{1} = 0$, $f^{\mathsf T} D f = \operatorname{vol} V$ e $f^{\mathsf T} L f = \operatorname{vol} V \operatorname{Ncut}(A, \bar A)$. Quindi $\operatorname{Ncut}(A, \bar A) \ge \lambda_2(L_{\mathrm{sym}})$ per ogni $A$ di questo tipo.
:::

::: proof
La dimostrazione del @thm:spc-ratio-cut-relaxation vale con $a = \operatorname{vol} A$, $b = \operatorname{vol} \bar A$ e $a + b = \operatorname{vol} V$. Ogni somma sui vertici di un insieme ora conta il vertice $i$ con il peso $d_i$, quindi $f^{\mathsf T} D \mathbf{1} = a \sqrt{b / a} - b \sqrt{a / b} = 0$ e $f^{\mathsf T} D f = a (b / a) + b (a / b) = \operatorname{vol} V$. Gli archi tra i due insiemi danno $f^{\mathsf T} L f = w(A, \bar A) \operatorname{vol} V (1 / a + 1 / b)$. Quindi $R(f) = \operatorname{Ncut}(A, \bar A)$, e l'@eq:spc-lambda2 dà la disuguaglianza.
:::

::: lean thm:spc-ncut-relaxation
:::

I due teoremi trasformano un problema discreto in un quoziente di forme quadratiche. Il taglio rapportato minimo è il minimo di $f^{\mathsf T} L f / f^{\mathsf T} f$ sui vettori $f \perp \mathbf{1}$ della forma speciale a due valori. Togliamo la richiesta sulla forma: il valore minimo su tutti i $f \perp \mathbf{1}$ è $\lambda_2(L)$, raggiunto da un vettore di Fiedler. Allo stesso modo il taglio normalizzato minimo si rilassa nell'@eq:spc-lambda2, la cui soluzione è un autovettore $u$ di $L_{\mathrm{rw}}$, cioè una soluzione di $L u = \lambda D u$. Questo è il metodo di Shi e Malik [@shimalik2000].

La disuguaglianza $\mu_2 \le 2 h(G)$ di D3 (@thm:gmx-cheeger) è lo stesso rilassamento. Per un grafo senza pesi e un insieme $X$ con $s = \lvert X \rvert \le n/2$, $\operatorname{RatioCut}(X, \bar X) = w(X, \bar X) (1/s + 1/(n - s)) \le 2 w(X, \bar X) / s$, quindi il @thm:spc-ratio-cut-relaxation dà $\mu_2 = \lambda_2(L) \le 2 h(G)$.

Il vettore rilassato non assume due valori, e dobbiamo arrotondarlo a una suddivisione. Il segno delle componenti è l'arrotondamento più semplice, e la @sec:spc-cheeger ne fornisce uno con una garanzia. Il rilassamento può essere poco preciso: le minorazioni valgono, ma la suddivisione migliore può avere un valore molto più grande di $\lambda_2$.

## Di nuovo il club di karate

La tabella confronta due suddivisioni del club: il segno del vettore di Fiedler di $L$ nella @sec:spc-opening, e la suddivisione scelta dai membri. Nelle dimensioni e nei volumi elenchiamo prima il lato del membro 1.

| suddivisione | taglio | dimensioni | volumi | RatioCut | Ncut |
| --- | --- | --- | --- | --- | --- |
| segno del vettore di Fiedler | 10 | 15, 19 | 66, 90 | 1.1930 | 0.2626 |
| i club | 11 | 17, 17 | 81, 75 | 1.2941 | 0.2825 |

Le minorazioni dei teoremi sono $\lambda_2(L) = 0.4685$ e $\lambda_2(L_{\mathrm{sym}}) = 0.1323$, ben al di sotto di entrambi. I membri non hanno scelto il taglio minimo: la loro suddivisione taglia un legame in più della suddivisione per segno. La suddivisione per segno sbaglia sui membri 3 e 9, mentre l'insieme di scansione della @sec:spc-cheeger sbaglia solo sul membro 9; entrambi hanno molti legami con entrambi i gruppi.

## Più di due gruppi

Per una partizione $A_1, \dots, A_k$ sia $H$ la matrice $n \times k$ con $h_{ij} = 1 / \sqrt{\lvert A_j \rvert}$ per $i \in A_j$ e $h_{ij} = 0$ altrimenti. Le sue colonne sono ortonormali, e l'argomento del @thm:spc-ratio-cut-relaxation dà $\operatorname{RatioCut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$. Sia $H$ una matrice qualsiasi con $H^{\mathsf T} H = I_k$. Il valore minimo della traccia è allora $\lambda_1 + \dots + \lambda_k$ di $L$, raggiunto quando le colonne di $H$ sono autovettori relativi a questi autovalori (@eq:eym-trace-max per $-L$, e l'@exr:spc-kway-ratio).

Con $h_{ij} = 1 / \sqrt{\operatorname{vol} A_j}$ invece, $H^{\mathsf T} D H = I_k$ e $\operatorname{Ncut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$. Poni $T = D^{1/2} H$. Allora $T^{\mathsf T} T = I_k$ e la traccia è $\operatorname{tr}(T^{\mathsf T} L_{\mathrm{sym}} T)$. Il problema rilassato chiede i $k$ autovettori di $L_{\mathrm{sym}}$ relativi ai suoi $k$ autovalori più piccoli (@exr:spc-kway-ncut). La $H$ o la $T$ rilassata non è una matrice di vettori indicatori, e la @sec:spc-algorithm la arrotonda con il k-means sulle sue righe.

::: check chk:spc-cuts
1. Calcola il taglio rapportato e il taglio normalizzato della suddivisione di un cammino su quattro vertici in due metà.
2. Perché il taglio minimo, senza penalità, isola così spesso un singolo vertice?
3. Quale autovettore risolve il problema del taglio normalizzato rilassato per due gruppi, e quale equazione soddisfa?
:::
