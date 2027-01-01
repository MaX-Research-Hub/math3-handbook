---
title: Sei pronto?
source: content/C1-numerical-analysis/00-front/02-c1-are-you-ready.md
source_hash: "62514d90"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro usa da N1 *Analisi*, N2 *Analisi in più variabili*, A1 *Algebra lineare* e A2 *Algebra lineare avanzata*. Contiene 15 domande. Svolgile con una matita e una calcolatrice, senza programmi. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:c1-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se ne rispondi giuste 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande 1 e 2 sono necessarie dal Capitolo 1 in poi. Le domande 3 e 4 sono necessarie per il Capitolo 2, la domanda 5 per il Capitolo 6, la domanda 6 per i Capitoli 3 e 4. Le domande 7 e 8 sono necessarie per i Capitoli da 10 a 12. Le domande 9 e 10 sono necessarie per i Capitoli 2, 7 e 8, le domande da 11 a 13 per i Capitoli da 7 a 9, la domanda 14 per i Capitoli 8 e 9, la domanda 15 per il Capitolo 5.

## Una variabile

1. Scrivi il polinomio di Taylor di grado 3 di $e^x$ con centro in $0$ e la forma di Lagrange del resto. Usa il resto per limitare $\lvert e^x - (1 + x + x^2/2 + x^3/6) \rvert$ per $0 \le x \le 1/2$.
2. Usa il teorema del valor medio per dimostrare che $\lvert \sin a - \sin b \rvert \le \lvert a - b \rvert$ per ogni $a$ e $b$ reali.
3. Sia $g(x) = \cos x$. Dimostra che $g$ trasforma l'intervallo $[0, 1]$ in se stesso e che $\lvert g'(x) \rvert \le \sin 1 < 1$ in esso. Che cosa dice allora il teorema delle contrazioni di N1 sulla successione $x_{n+1} = \cos x_n$ con $x_0 = 1$?
4. Esegui due passi del metodo di Newton per $x^2 - 2 = 0$ partendo da $x_0 = 1$. Scrivi $x_2$ come frazione e confrontalo con $\sqrt{2} \approx 1.414214$.
5. Usa la regola dei trapezi con due sottointervalli per approssimare $\int_0^1 x^2 \, dx$. Confronta l'errore con il limite $(b - a) h^2 M_2 / 12$, dove $M_2$ limita $\lvert f'' \rvert$.
6. Trova $\max_{0 \le x \le 1} \lvert x - x^2 \rvert$. Poi dimostra che $x^n \to 0$ uniformemente su $[0, 1/2]$ ma non su $[0, 1)$.
7. Calcola le prime due iterate di Picard $y_1$ e $y_2$ per $y' = y$, $y(0) = 1$, partendo da $y_0(t) = 1$. Poi dimostra che $f(t, y) = \sin y$ soddisfa una condizione di Lipschitz in $y$ con costante 1.
8. Esegui due passi del metodo di Eulero con $h = 0.25$ per $y' = -2y$, $y(0) = 1$. Confronta il risultato con il valore esatto $y(0.5) = e^{-1}$.

## Più variabili e matrici

9. Sia $A$ la matrice con righe $(1, 2)$ e $(-3, 4)$. Trova $\lVert A \rVert_1$ e $\lVert A \rVert_\infty$, le norme di $A$ come applicazione di $\mathbb{R}^2$ con la norma 1 e con la norma del massimo.
10. Sia $F(x, y) = (x^2 + y^2 - 4,\ xy - 1)$. Scrivi la matrice jacobiana di $F$ e calcolala insieme al suo determinante in $(2, 1)$.
11. Trova la fattorizzazione LU della matrice con righe $(2, 1, 1)$, $(4, 3, 3)$ e $(8, 7, 9)$, senza scambio di righe.
12. Trova il fattore di Cholesky $L$ della matrice con righe $(4, 2)$ e $(2, 5)$, tale che $A = LL^{\mathsf{T}}$.
13. Le matrici simmetriche $B$ con righe $(2, 1)$, $(1, 2)$ e $C$ con righe $(1, 0.999)$, $(0.999, 1)$ sono definite positive. Trova i loro numeri di condizionamento $\kappa_2$. Per quale di esse una piccola variazione di $\mathbf{b}$ può causare una grande variazione relativa della soluzione di $B\mathbf{x} = \mathbf{b}$ o $C\mathbf{x} = \mathbf{b}$?
14. Usa il teorema di Gershgorin per dimostrare che ogni autovalore della matrice con righe $(4, 1, 0)$, $(1, 4, 1)$ e $(0, 1, 4)$ appartiene all'intervallo $[2, 6]$. Perché questo dimostra che la matrice è invertibile e definita positiva? Trova il raggio spettrale della matrice con righe $(0, 1/2)$ e $(1/2, 0)$ e dì che cosa accade alle sue potenze.
15. Calcola la trasformata discreta di Fourier di A2 del vettore $x = (1, 2, 1, 0)$ di lunghezza 4 e verifica che $\lVert X \rVert = \lVert x \rVert$.
