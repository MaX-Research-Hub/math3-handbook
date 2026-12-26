---
title: Analisi delle matrici
source: content/A2-advanced-linear-algebra/13-matrix-analysis/index.md
source_hash: "dd338890"
translator: agent
reviewed_by: ""
---

I capitoli precedenti ponevano domande precise: esiste un autovettore, qual è la forma di Jordan. Questo capitolo chiede quanto siano grandi gli oggetti e quanto si muovano. Quanto può una matrice dilatare un vettore? Quanto rapidamente crescono o decrescono le sue potenze? Se gli elementi di $A$ cambiano un po', quanto può spostarsi la soluzione di $Ax = b$ o un autovalore di $A$? Spesso si può rispondere a queste domande senza calcolare gli autovalori. La @fig:man-opening mostra l'esempio principale: sei dischi, costruiti dagli elementi di una matrice, che contengono i suoi sei autovalori.

::: figure fig:man-opening {fig=a2-man-opening width=0.95}
I dischi di Gershgorin di una matrice complessa $6 \times 6$. Il disco $D_i$ ha centro $a_{ii}$ e raggio pari alla somma dei valori assoluti degli altri elementi della riga $i$. I sei autovalori (punti) appartengono all'unione dei dischi. L'unione è formata da quattro componenti, che contengono 2, 2, 1 e 1 autovalori, uno per ogni disco della componente.
:::

Gli strumenti sono le norme. Una norma di matrici misura la dilatazione di una matrice, e il raggio spettrale, il valore assoluto massimo di un autovalore, controlla le potenze $A^k$ per $k$ grande. Con essi limitiamo l'errore di un sistema lineare tramite il numero di condizionamento, localizziamo gli autovalori in dischi e confrontiamo gli autovalori di matrici hermitiane mediante il principio min-max. Le ultime due sezioni dimostrano il teorema di Perron e Frobenius sulle matrici non negative, che A1 usò per le catene di Markov senza dimostrazione, e determinano la velocità con cui una catena raggiunge il suo stato stazionario.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare le norme $\lVert A \rVert_1$, $\lVert A \rVert_2$ e $\lVert A \rVert_\infty$ di una matrice e usarle per limitare il raggio spettrale;
- stabilire da $\rho(A)$ se $A^k \to 0$ e invertire $I - A$ mediante una serie;
- limitare l'errore di una soluzione calcolata di $Ax = b$ tramite il numero di condizionamento e il residuo;
- localizzare gli autovalori con i dischi di Gershgorin e limitare il loro spostamento per una perturbazione;
- usare il principio min-max per confrontare gli autovalori di matrici hermitiane;
- trovare la radice e l'autovettore di Perron di una matrice non negativa irriducibile e la velocità di convergenza di una catena di Markov.

## Prerequisiti

Da N1 servono successioni, limiti e serie, con la serie geometrica e il criterio del confronto. Da A1 servono la [[spectral-norm|norma spettrale]] e la [[frobenius-norm|norma di Frobenius]] con le loro formule in termini di valori singolari (@def:spectral-norm, @def:frobenius-norm, @thm:norm-sigma), il [[condition-number|numero di condizionamento]] (@def:condition-number), il [[rayleigh-quotient|quoziente di Rayleigh]] (@thm:rayleigh) e le [[markov-chain|catene di Markov]] con il teorema di Perron (@def:stochastic-matrix, @def:regular-chain, @thm:perron-positive).

Dal Capitolo 6 servono la forma di Jordan e le potenze di un blocco di Jordan (@prop:jor-power). Dai Capitoli 8 e 9 servono la trasposta coniugata $A^*$, le matrici hermitiane e i loro autovalori reali (@def:cip-self-adjoint, @thm:cip-self-adjoint-real), la forma di Schur (@thm:spec-schur) e il teorema spettrale (@thm:spec-complex).
