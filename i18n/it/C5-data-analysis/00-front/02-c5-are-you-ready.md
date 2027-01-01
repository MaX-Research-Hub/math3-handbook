---
title: Sei pronto?
source: content/C5-data-analysis/00-front/02-c5-are-you-ready.md
source_hash: "37eee9c9"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da P2 Statistica, C3 Algebra lineare numerica, C4 Ottimizzazione e D3 Teoria dei grafi. Ha 15 domande. Svolgile con una matita e senza computer, oppure fallo con un amico e confrontate le risposte. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:c5-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se ne hai risolte 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande 1, 2 e 8 sono necessarie per il Capitolo 2, e le domande 3 e 4 per il Capitolo 3. Le domande 9, 10 e 12 sono necessarie per il Capitolo 4, la domanda 5 per i Capitoli 5 e 8, e le domande 6 e 7 per il Capitolo 6. Le domande 13 e 14 sono necessarie per il Capitolo 9, la domanda 15 per il Capitolo 10 e la domanda 11 per i Capitoli 2 e 11.

## Algebra lineare e minimi quadrati

1. Adatta la retta $y = a + bx$ ai tre punti $(0, 1)$, $(1, 2)$ e $(2, 4)$ con i minimi quadrati. Scrivi la matrice del disegno $X$, le equazioni normali $X^{\mathsf T}X\beta = X^{\mathsf T}y$ e la loro soluzione.
2. La matrice del disegno $X$ ha le due colonne $(1, 1, 1)$ e $(-1, 0, 1)$. Calcola la matrice cappello $H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}$. Verifica che $H^2 = H$ e trova la traccia di $H$.
3. Trova una decomposizione ai valori singolari $A = U\Sigma V^{\mathsf T}$ di $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$.
4. Un campione di due variabili ha la matrice di covarianza $S = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. Trova gli autovalori e gli autovettori unitari di $S$. Quale frazione della varianza totale spetta al primo autovettore?

## Statistica

5. I numeri $2$, $4$ e $9$ costituiscono un campione da una distribuzione normale di media $\mu$ e varianza $\sigma^2$. Scrivi la log-verosimiglianza e trova gli stimatori di massima verosimiglianza di $\mu$ e di $\sigma^2$.
6. Siano le $n$ variabili $X_1$ fino a $X_n$ indipendenti, di media $\mu$ e varianza $\sigma^2$. Trova la distorsione dello stimatore $\hat\sigma^2 = \frac{1}{n}\sum_{i=1}^n (X_i - \overline{X})^2$ di $\sigma^2$.
7. Spiega a parole come il bootstrap stima l'errore standard della media di un campione di dimensione $n$. A cosa tende la stima quando il numero di ricampionamenti è grande?

## Algebra lineare numerica

8. Una matrice invertibile $A$ di ordine 3 ha valori singolari $20$, $2$ e $0.02$. Trova il suo numero di condizionamento $\kappa_2(A)$. Se il termine noto $b$ di $Ax = b$ varia di una quantità relativa $10^{-6}$, quanto può essere grande la variazione relativa di $x$? Quanto vale $\kappa_2(A^{\mathsf T}A)$?
9. Sia $A = \begin{bmatrix} 2 & 0 \\ 0 & 0.1 \end{bmatrix}$ e $b = (2, 1)$. Trova il vettore $x_\lambda$ che minimizza $\lVert Ax - b \rVert^2 + \lambda^2 \lVert x \rVert^2$ per $\lambda = 0.1$, usando i fattori di filtro della SVD. Confrontalo con la soluzione $A^{-1}b$.

## Ottimizzazione

10. Minimizza $x_1^2 + x_2^2$ con il vincolo $x_1 + x_2 \ge 1$. Scrivi le condizioni KKT e risolvile per trovare il punto e il moltiplicatore.
11. Scrivi il duale del programma lineare: minimizza $2x_1 + 3x_2$ con il vincolo $x_1 + x_2 \ge 1$, $x_1 + 3x_2 \ge 2$ e $x \ge 0$. Risolvi entrambi i programmi e verifica che i loro valori coincidano.
12. Trova il sottodifferenziale di $f(x) = |x|$ in $x = 0$. Usalo per minimizzare $\tfrac12 (x - 3)^2 + |x|$ e $\tfrac12 (x - \tfrac12)^2 + |x|$ sulla retta reale.

## Grafi e probabilità

13. Scrivi il laplaciano $L = D - A$ del triangolo $K_3$ e trova i suoi autovalori.
14. Trova gli autovalori del laplaciano del cammino con vertici 1, 2 e 3 e archi $\{1, 2\}$ e $\{2, 3\}$. Qual è il secondo più piccolo e cosa fa un autovettore corrispondente sui tre vertici?
15. Una moneta equilibrata viene lanciata 100 volte. Usa la disuguaglianza di Hoeffding per limitare la probabilità che il numero di teste sia al più 30 o almeno 70.
