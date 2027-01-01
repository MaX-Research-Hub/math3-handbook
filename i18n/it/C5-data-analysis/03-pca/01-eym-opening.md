---
title: Cifre in due numeri
source: content/C5-data-analysis/03-pca/01-eym-opening.md
source_hash: "f57ab2e6"
translator: agent
reviewed_by: ""
---

I dati di questo capitolo provengono dalle cifre ottiche di E. Alpaydin e C. Kaynak [@alpaydin1998]. Ognuna delle 1797 righe è un'immagine di 8 per 8 pixel di una cifra scritta a mano, con un livello di grigio da 0 a 16 in ogni pixel. Ciascuna delle dieci cifre ha tra 174 e 183 immagini. Quindi la matrice dei dati è $X \in \mathbb{R}^{1797 \times 64}$, e un'etichetta da 0 a 9 accompagna ogni riga. Tre pixel sul bordo sono 0 in ogni immagine.

La domanda è questa: possiamo rappresentare le 1797 immagini come punti nel piano in modo che le dieci cifre si separino? Un punto nel piano ha due coordinate, quindi dobbiamo sostituire 64 numeri con 2. I due numeri dovrebbero conservare il più possibile la dispersione delle immagini.

## Componenti principali, richiamo

A1 Capitolo 14 ha risposto alla domanda per i dati in generale. Ricordiamo i suoi risultati nella notazione di questo volume. La matrice dei dati $X$ è $n \times p$, con righe $x_1^{\mathsf T}, \dots, x_n^{\mathsf T}$ e media $\bar x$. I dati centrati $X_c$ hanno righe $(x_i - \bar x)^{\mathsf T}$, e la covarianza campionaria è $S = X_c^{\mathsf T} X_c / (n - 1)$. A1 indica con $N \times d$ la dimensione e con $\mathbf{w}_j$ le direzioni; qui sono $n \times p$ e $v_j$.

Siano di $S$ gli autovalori $\lambda_1 \ge \dots \ge \lambda_p \ge 0$ e autovettori ortonormali $v_1, \dots, v_p$. La varianza dei dati lungo un vettore unitario $v$ è $v^{\mathsf T} S v$. Per il @thm:pca-variance essa è massima in $v = v_1$, con valore $\lambda_1$. Tra gli vettori unitari perpendicolari a $v_1, \dots, v_{k-1}$, è massima in $v_k$, con valore $\lambda_k$. Il vettore $v_k$ è la [[principal-direction|direzione principale]] numero $k$, e il punteggio della riga $i$ su di essa è $z_{ik} = (x_i - \bar x)^{\mathsf T} v_k$ (@def:principal-score).

Altri due risultati di A1 completano il quadro. Per il @thm:pca-svd le direzioni sono i vettori singolari destri di $X_c$, e $\lambda_k = \sigma_k^2 / (n - 1)$ con i valori singolari $\sigma_k$ di $X_c$. Per il @thm:best-subspace lo spazio generato da $v_1, \dots, v_k$ è il sottospazio di dimensione $k$ più vicino alle righe centrate nel senso della somma dei quadrati delle distanze, che vale allora $(n - 1)(\lambda_{k+1} + \dots + \lambda_p)$.

## Le cifre nel piano

Per le cifre la varianza totale è $\operatorname{tr} S = 1202.15$, quindi la varianza media di un pixel è $18.78$. I sei autovalori più grandi sono 179.01, 163.72, 141.79, 101.10, 69.51 e 59.11. La prima componente contiene la quota $179.01 / 1202.15 = 14.89$ per cento della varianza, e la seconda il 13.62 per cento. I tre pixel che sono sempre 0 producono tre colonne nulle di $X_c$. Infatti $X_c$ ha rango 61, quindi $\lambda_{62} = \lambda_{63} = \lambda_{64} = 0$.

La @fig:eym-opening rappresenta ogni immagine secondo i suoi punteggi $(z_{i1}, z_{i2})$. I due punteggi contengono il 28.51 per cento della varianza, eppure la maggior parte delle cifre forma le proprie nuvole. Gli zeri si trovano in basso, con i punteggi medi $(2.0, -21.1)$, e i quattro a destra, con $(22.3, 0.6)$. Gli uni e i sette condividono la parte superiore, e i tre si trovano a sinistra. I cinque e gli otto cadono al centro e si sovrappongono ai vicini.

Un semplice test misura quanto bene le nuvole si separano. Per ogni cifra, calcola la media dei punteggi delle sue immagini. Poi conta come corretta un'immagine che si trova più vicina alla media della propria cifra. Sui due punteggi della @fig:eym-opening, il 61.77 per cento delle immagini è corretto. Sui primi 13 punteggi la quota è 89.26 per cento, e su tutte le 64 coordinate è 90.48 per cento.

Quindi due numeri non separano tutte le cifre, ma 13 numeri lo fanno quasi quanto 64. Le cifre sono vicine a un sottospazio di dimensione bassa, e il resto del capitolo rende precisa questa idea. La @sec:eym-choose spiega da dove viene il numero 13. La @sec:eym-milestone dimostra che nessun sottospazio di dimensione 13 fa meglio in qualunque senso ragionevole.

::: check chk:eym-opening
1. In ogni immagine tre pixel valgono 0. Perché $S$ ha almeno tre autovalori nulli e quali sono gli autovettori corrispondenti?
2. Ogni livello di grigio viene moltiplicato per 2. Che cosa succede agli autovalori di $S$, alle direzioni principali e alle quote di varianza?
3. Due direzioni ortogonali possono contenere più del 28.51 per cento della varianza delle cifre? Quale risultato di A1 risponde a questa domanda?
:::
